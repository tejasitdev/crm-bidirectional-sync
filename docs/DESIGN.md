# Two-way sync of customers and contacts: Salesforce ↔ portal

Status: final for review. Assumptions and open questions come first (§1), as the brief asks. A one-page summary of the design follows them.

## 1. Assumptions and open questions

Each assumption has the question we would ask the client and what changes if the answer goes the other way.

### Load

**A1. Peak edit rate: 20 edits/s in total. 12/s come from Salesforce and 8/s from the portal.**
- Top-down estimate: 5,000,000 records × 2% touched per business day = 100,000 edits/day. 100,000 ÷ 36,000 s (a 10-hour day) ≈ 2.8/s average, and 5× that for peak ≈ 14/s.
- Bottom-up estimate: about 500 sales users plus 200 portal users, each saving about once a minute, gives 700 ÷ 60 ≈ 12/s.
- Rounded up to 20/s for margin. The 60/40 split between sides is a guess.
- *Question:* how many users are on each side, and how many edits per day?
- *If the answer is different:* only portal edits use the API budget. Once portal peak passes about 20/s, catch-up time grows sharply (see §10).

**A2. Quiet-hour rate: 0.5 edits/s (1,800/hour), of which 0.2/s comes from the portal.**
- *Question:* is there overnight batch activity?
- *If the answer is different:* little changes. The quiet rate only affects how cheap a quiet-hour outage is.

**A3. Bulk updates (Data Loader, mass edit) are outside the peak figure.**
- *Question:* do bulk updates fire one webhook per record?
- *If they do:* a 50,000-record update is a large spike. The store-first inbound path (§5) absorbs it. Our estimate is about 12.5 s to apply 50,000, which has to be measured.

### API limits

**A4. We run outbound calls at 80 requests/s, which leaves 20% of the 100/s cap as headroom. Retries count inside the 80.**
- *Question:* does Salesforce also enforce a daily allowance or a limit on calls in flight at once?
- *If it does:* a 172,800-call drain may use a large share of a daily allowance. A limit on calls in flight would lower our real ceiling below 80/s. At 80/s with a 0.3 s response time, about 24 calls are open at once.

**A5. One portal edit becomes one API call. We do not assume a batch endpoint.**
- *Question:* is there a multi-record call, like Salesforce's collections API (up to 200 records per request), and does it count as one request?
- *If there is:* the drain is about 200× faster. The 6-hour backlog then clears in seconds, not 40 minutes.

**A6. A slow-down signal arrives as HTTP 429 with a Retry-After header.**
- *Question:* what is the exact signal, and do rejected calls count against the cap?
- *If wrong:* the limiter keys on whatever signal Salesforce does send (for example a 503, or a limit header). If there is no signal at all, we rely on our own 80/s cap and treat repeated failures as the outage circuit in §10. If rejected calls count, a burst of rejections takes budget away from the drain, so the limiter backs off harder.

**A11. Salesforce also enforces a rolling 24-hour API allowance. We assume it is at least 500,000 calls, shared with no other integration. This is unconfirmed.**
- *Why it matters:* 80 requests/s sustained for a day would be 80 × 86,400 = 6,912,000 calls. A daily allowance would bind long before the per-second cap does.
- Our use per 24 hours:
  - Normal day: 100,000 edits × 40% from the portal = 40,000 calls, plus 10% retries ≈ **44,000 calls** (9% of the assumed allowance).
  - Worst day, with the portal at peak for the whole business day: 8 × 36,000 = **288,000 calls** (58%). An outage does not add to this, because the backlog is the same edits sent later.
  - Reconcile reads after an outage: about 130 calls if A7 holds as assumed, or 259,200 if the query returns IDs only. In the IDs-only case, a worst day plus reconcile is 547,200, which breaks 500,000.
  - A full 5,000,000-record re-read (no "changed since" query) does not fit in one day under any plausible allowance. It would have to be spread over several days.
- *Question:* what is the org's 24-hour allowance, is it rolling or calendar, and which other integrations draw from it?
- *If it is lower (for example 100,000):* the worst day breaks the allowance even without an outage. We would need the batch endpoint (A5), or we would hold the backlog at a lower rate and alert when 80% of the allowance is used.

### Outage recovery

**A7. Salesforce offers a "records changed since T" query that returns field values, 2,000 records per page.**
- *Question:* does this query exist? Does it return values or only IDs? Does it include who changed what?
- *If it returns IDs only:* every changed record costs one extra read. That is up to 259,200 calls, about 60 minutes.
- *If it does not exist at all:* we cannot tell which records changed. Recovery then means re-reading all 5,000,000 records: 5,000,000 ÷ 72 ≈ 69,400 s ≈ **19 hours**. Without that, missed Salesforce edits stay lost until someone edits the record again.

**A8. The query returns only the current state, not each intermediate edit.**
- *Question:* can we read Salesforce field history through the API?
- *If we can't:* the history of Salesforce edits made during the outage is incomplete. We would know the final value and who changed the record last, but not the edits in between. The brief counts dropped history as a lost change, so this needs the client's acceptance.

**A9. When the Salesforce API is down, its webhooks are down as well, and Salesforce does not replay them.**
- *Question:* does Salesforce retry webhooks? For how long, and does it replay them after an outage?
- *If wrong (it does replay):* nothing breaks. Replayed events are deduplicated (§8), or matched against what the reconcile already recorded (§10). The reconcile stays, because we still cannot know whether a replay is complete.

### Latency target during catch-up

**A10. The 30-second target applies to every edit made while Salesforce is reachable, including edits made during catch-up. Edits made during the outage fall under the catch-up target instead.**
- *Why:* the brief says 30 s applies "while both systems are up". During catch-up both systems are up.
- *Question for the client:* while we drain the post-outage backlog, must new edits still reach Salesforce within 30 s? Or may they wait behind the backlog, which is up to about 40 minutes at our assumed rate?
- *If new edits may wait:* we drop the fast lane (§10) and use one first-in-first-out queue. That gives the same drain time with simpler code.

### Clocks and echoes

**A12. The Salesforce and portal clocks differ by at most ε = 2 s. Both are synced to network time.**
- *Question:* can we confirm Salesforce's clock accuracy? We will measure the offset ourselves from the HTTP `Date` header on every Salesforce response, which has 1-second resolution.
- *If the drift is larger:* the window where §7 has to guess widens. A measured offset above ε raises an alert (§11).

**A13. Every write we make comes back as a webhook (an echo) with `changedBy` = our integration user. The echo includes any field values that Salesforce automation (flows, triggers) changed during our write.**
- *Question:* does automation run as our integration user or as a separate automation user? Can an echo be lost?
- *If automation runs as another user:* we add that user to the echo match in §7. *If echoes can be lost:* the 15 s backstop read in §7 covers it, at one extra call per lost echo.

**A14. When a Salesforce edit did not see the portal value it competes with, and the two are within ε, Salesforce wins.** This is the only case where we compare clocks. A portal save that did not see the current value is rejected (§7), so it never reaches a clock comparison.
- *Why:* a tie then never forces a correction write, so sales users do not see their value flip.
- *Question:* should some fields belong to one side instead? For example, finance could own the billing city and sales the phone.
- *If yes:* a per-field owner replaces this tie rule. The rest of §7 is unchanged.

### Creates and IDs (APIs the brief does not give us)

**A16. We may add a unique external-ID field, `Portal_Id__c`, to Account and Contact in Salesforce, and the record API supports *upsert* by that field.** Upsert creates the record if no record has that `Portal_Id__c` and updates it if one does, and it returns the Salesforce `Id` either way.
- **This conflicts with the brief.** The brief says Salesforce "stays as it is", and adding a field is a change to the client's Salesforce configuration, even though it is small and touches no data. We ask before relying on it.
- *Question:* may we add `Portal_Id__c` to Account and Contact? Is upsert by external ID available to our integration user?
- *If not, the fallback:* a create is a plain create. When a create times out (outcome unknown, §9), we run **one exact-match query** before resending:
  - contacts by `Email`, customers by `Name`;
  - limited to records **created by our integration user after we sent**, which rules out most look-alikes.
  - One match: take its `Id` as `sf_id`, and do not resend. None: resend the create once. More than one: do not resend; alert and let a person decide.
  - We use an exact field query, not Salesforce's full-text search, because the search index can lag behind a record that was just created.
  - This needs a query-by-field API (assumed, like the reconcile query in A7). It is less safe than upsert: a contact with no email, or a missed match, can still produce a duplicate. Without `portalId` in webhooks (A18), we also match a create's echo by integration user, object type and identical field values to the in-flight create.

**A17. Customers are Salesforce Accounts and contacts are Contacts. A contact's "customer they belong to" is its `AccountId`.**
- *Question:* is that the mapping, or does the client use a custom object?
- *If wrong:* only the object names in the API calls and the `customerId` field (A18) change. If a contact can belong to several customers (a junction object), the customer link becomes a list, and §6's dependency rule applies to each entry.

**A18. We add two fields to the webhook payload: `portalId` (the record's `Portal_Id__c`) and, for contacts, `customerId` (the `AccountId`).** The brief allows added fields if we say why:
- `portalId` lets us match the echo of our own create even when it arrives before the create call returns, when we don't yet know the Salesforce `Id`. Without it, that echo would look like a new Salesforce record, and we would make a duplicate in the portal.
- `customerId` lets us link a contact to its customer without an extra read.
- *Question:* can the client's webhook configuration include these fields?
- *If not:* we read each unknown record once by `Id` (one call) before deciding whether it is new.

**A19. We do not detect the same real-world customer or contact being created on both sides.** If sales creates "Acme Ltd" in Salesforce while finance creates "Acme Ltd" in the portal, each create syncs to the other side, and both systems end up with **two records**. Each record is correct on its own. Nothing is lost, but there is a duplicate (§12).
- *Question:* how often does this happen, and does the client want it caught? If so, by which fields (name, email, tax id), and who merges the two?
- *If they want it caught:* creates need a match step: a query by those fields before creating, and a review queue for likely matches. Merging two records means deleting one, which needs deletes, and deletes are out of scope. This is a project of its own.

We also read one record by `Id`. §7 and §9 already rely on that read, and it is a standard record API call.

### Webhook delivery

**A20. Salesforce signs each webhook with HMAC-SHA256 over the raw body, using a secret shared with us, and sends the signature and our org id in headers.**
- *Question:* how are the client's webhooks authenticated? Can they sign them, or present a client certificate?
- *If they cannot sign:* we require mutual TLS with Salesforce's client certificate, check the `OrganizationId` in the payload, and allow only Salesforce's published IP ranges. Each of these is weaker on its own than a signature, so we use all three together.

**A15. A redelivered webhook carries the same `eventId` as the original, and Salesforce stops redelivering an event within 72 hours.**
- *Question:* is `eventId` stable across redeliveries? What is the longest gap between two deliveries of one event?
- *If `eventId` changes on redelivery:* we dedup on a content key instead: `(recordId, occurredAt, changedBy, hash of changedFields)`. Two genuinely different edits with all four equal are practically impossible.
- *If redelivery can come later than 72 hours:* we lengthen the dedup retention in §8 to match. The history guard in §8 stops duplicate history rows either way.

### Questions the brief names explicitly

**A21. A webhook carries only the changed fields, as in the brief's sample.**
- *Question:* changed fields only, or the full record?
- *If it carries the full record:* the §7 full-record filter applies. A field counts as an edit only if the event is newer than `sf_occurred_at` and the value differs from `sf_value`. A create event always counts as a changed-fields event (§6). The design works either way. The cost of full records is in §7: out-of-order events can lose changes in between or name the wrong actor. That is a reason to ask for changed fields only.

**A22. A portal edit's time and actor come from our server, never from the request.** This answers the brief's "what do we trust for order on a portal edit".
- *Time:* the server clock at commit (`occurred_at`, §7). A browser clock can be wrong or set by the user.
- *Order between portal saves* does not use time at all. Saves lock the record and commit one at a time, and history ids come from a sequence (§7). Time matters only against a webhook, and then only beyond ε (A12, A14).
- *Actor:* the signed-in user from the session. An `editedBy` in the body (as in the brief's sample) is ignored (§2, Interface 3).
- *Question:* does the portal have server-side sessions we can trust for identity? We assume it does.
- *If wrong:* we cannot trust the actor. History would record whatever identity the client claims, and the "changed by" shown on a rejected field could name the wrong person. We would need another way to identify users, such as a signed token from the client's identity provider that the server verifies on every save. Until that exists, portal actors are stored as unverified. Time is unaffected, because it comes from our server clock either way.

**A23. When two portal users edit the same field, the later save is rejected for that field if its form did not show the earlier save.**
- *What the second user sees:* the field rejected, with the current value, who changed it and when (409, or 200 if other fields saved; §2 Interface 3). They can save again from the new version.
- *What we send Salesforce:* only the saved value. The outbox merge (§4) means Salesforce gets one call carrying the winner. The rejected value is never sent.
- If the second user's form had already loaded the first save, nothing is rejected: the second save is a deliberate change and wins (§7 step 1).
- *Question:* would the client rather have silent last-save-wins for portal users?
- *If yes:* step 3 of §7 changes for portal-vs-portal only. The cost is overwriting a colleague's fix without warning.

**A24. On day one the portal's existing records can be linked to Salesforce's 5,000,000 records.** The outline is in §12.
- *Question:* do the portal's records already store the Salesforce `Id`? If they disagree with Salesforce on day one, which side wins?
- *If they don't store it:* linking falls back to matching by email and name with a manual review queue, which is a project of its own.

**A25. Owners are Salesforce users. We map them to portal users by email, in a `user_map` table refreshed every hour from Salesforce's User records** (a query we assume, like A7).
- An owner field holds the Salesforce user `Id` on both sides. The portal shows the mapped person's name (§6).
- *Question:* does every portal user who can own records have a Salesforce user? Is a person's email the same in both systems?
- *If wrong:* a portal user with no Salesforce user cannot be an owner. A save that sets one is rejected for that field (§6). If the emails differ, the client maintains the mapping by hand.

**A26. Customer status has the same set of values on both sides.**
- *Question:* are the status values identical, or does Salesforce use a picklist with different labels?
- *If wrong:* a value-mapping table translates in both directions. A Salesforce value with no mapping is stored as is and raises a ticket (§11). A portal save with an unmapped value is rejected for that field.

## Summary

**Shape.** Two processes share one Postgres (§2):
- **Webhook intake** is public and holds the HMAC secret. It verifies, deduplicates and stores each webhook, then answers 200.
- **Sync worker** is private and holds the Salesforce credentials. It applies stored events, and is the single outbound sender at ≤ 80 requests/s, retries included.

The only thing that crosses from intake to worker is an `inbound_events` row. Portal saves reach the worker through the `outbox`.

**Key rules**

| Problem | Rule | § |
|---|---|---|
| What we store | Per field: the current `value` and `version`, and what Salesforce holds (`sf_value`, `sf_occurred_at`). Every edit from either side is in `field_history`, which is never rewritten. Different fields never conflict. | §4, §7 |
| Conflict, same field | **Seen-first.** An edit whose author saw the current value wins (portal: `base_version` matches; sales: our write's echo landed before their edit). A portal save that did not see it is **rejected for that field**, showing who changed it. A webhook that did not see our value wins only if it is later by more than ε = 2 s; inside ε, **Salesforce wins**. | §7 |
| Duplicate webhook | `eventId` is inserted with `ON CONFLICT DO NOTHING` in the same transaction that stores the event. Dedup rows are kept 7 days, and history has a unique key on `(source, origin_id, field)` forever. | §8 |
| Out of order | Salesforce events are compared per field by `ordered_at`. An older event becomes one history row with `applied = false` and changes no current value. For full-record input, fields not newer than `sf_occurred_at`, or equal to `sf_value`, are skipped. | §7, §8 |
| Sync loop | Only a portal save, or a correction while `value ≠ sf_value`, queues a call. Our echo sets `sf_value` to what we sent, so the two agree and it stops. A value reformatted by automation is adopted if our edit still wins. At most 3 corrections per field per hour, then an alert. | §7, §9 |
| Outbound queue | One pending and one in-flight row per record, merged field by field. A stale field (version changed) is dropped before sending. The payload is committed before the call. A timeout means one read, then at most one resend. | §4, §9 |
| Creates | Our own `portal_id` for every record. Creates are upserts by `Portal_Id__c` (A16). A contact waits on `depends_on` until its customer has a Salesforce `Id`. | §6 |
| Outage | The circuit opens after 30 s of failures. On recovery: reconcile from `reconciled_through − 1 h` up to now, **then** drain. A 15-minute reconcile (lagged by 2 min) also runs all the time, so a silent webhook stop is delayed, never lost. | §10 |

**The 6-hour outage, worst case (portal at its 8 edits/s peak for all 6 hours):**

```
backlog:   8 edits/s × 21,600 s           = 172,800 pending calls (on disk)
spare:     80 req/s − 8 new edits/s        = 72 req/s for the backlog
drain:     172,800 ÷ 72                    = 2,400 s = 40 min
typical:   1.1/s × 21,600 = 23,760;  23,760 ÷ (80 − 1.1) ≈ 301 s ≈ 5 min
missed Salesforce changes: (6 h + 1 h margin) × 12/s ÷ 2,000 per page ≈ 152 calls ≈ 2 s, read before the drain
```

**What we watch (§11):** outbound lag (page if over 30 s for 5 min), inbound lag (page if over 30 s for 2 min), and webhook acceptance (page on a burst of 401s, or 15 min with no accepted webhook).

**The open questions that change the design most (§1):**
- **A7:** can we query what changed since T? Without it, recovery is a 19-hour re-read.
- **A16:** may we add `Portal_Id__c`? The brief says Salesforce stays as it is.
- **A10:** does the 30 s target apply during catch-up?
- **A11:** what is the daily API allowance?

## 2. Systems, who calls whom, interfaces

```
 Sales user                                          Finance / CS user
     | uses                                                 | uses
     v                                                      v
 Salesforce CRM                                       Portal app (exists)
 (their app, their database)                          save = record + history
     |                                                  + outbox, one txn (§4)
     |                                                      |
 ====|============ public internet, HTTPS only ===========  |  ==========
     |                                                      v
     | (A) webhook, signed (A20)                 +---------------------+
     +-------> [1] Webhook intake ---- writes -->|      Postgres       |
     |             public, stateless             | inbound_events      |
     |             holds: HMAC secret only       | processed_events    |
     |                                           | outbox              |
     |                                           | records, history    |
     |                                           +---------------------+
     |                                                  ^ reads/writes
     |                                                  |
     |                                           [2] Sync worker
     |                                           private; holds the
     |                                           Salesforce credentials
     | (B) record API, ≤ 80 req/s incl. retries         |
     <--------------------------------------------------+
         upsert · update · read · query
```

### One service or two: two

[1] **Webhook intake** and [2] **sync worker** are two processes from one codebase. They never call each other.

- **Why two:** intake must keep answering in milliseconds while the worker is busy draining an outage backlog (§10) or applying a burst (§5). Intake is the only part exposed to the internet, and it holds no Salesforce credentials, so compromising it cannot write to Salesforce. The two also scale separately.
- **What crosses the boundary:** one Postgres row per webhook, in `inbound_events`. It is the verified, deduplicated event, with status `new` (§5). Intake writes it; the worker reads it, applies it, and marks it `applied`. Nothing else crosses: no shared memory, no internal HTTP.
- **Inside the worker:** apply workers can run as several instances, serialized per record (§5). The **outbound sender runs as exactly one active instance** (a Postgres advisory lock picks it), so a single token bucket enforces the 80/s cap (A4). Several senders would each need a share of the cap, and could exceed it together.
- **Sender failover.** If the sender dies, its Postgres connection closes, the lock is freed, and a standby takes it. The headroom of 20/s (A4) only covers a *brief* overlap, a few stray calls. It cannot cover two live senders, which would be 80 + 80 = 160/s. So we make sure the old sender has stopped before the new one starts:
  - The active sender runs a heartbeat query every 1 s. If the heartbeat fails, or takes more than 2 s, it **stops sending at once**, because it can no longer be sure it holds the lock.
  - Postgres is set to drop a dead client connection within about 10 s (TCP keepalives), so the lock of a sender that lost its network is freed only after that sender has stopped itself.
  - A new sender that takes the lock **waits 5 s before its first call**. That is longer than the old sender's 2 s stop rule.
  - What is left is a sender frozen mid-call (a long pause) that sends a few calls before noticing. The headroom covers those, and any excess comes back as 429, which we handle anyway (A6).
  - Failover costs about 10 s + 5 s = 15 s with no sending. Rows stay queued on disk, so nothing is lost, and it fits inside the 30 s target for most edits.
- **The portal app** is the third writer, but it is not a sync component. Its save transaction writes the record, the history rows and the outbox row (§4). The outbox is the boundary between the portal and the worker.

### Interface 1: our webhook endpoint (Salesforce → us)

`POST /webhooks/salesforce`

- **Headers:** `X-Signature` (HMAC-SHA256 of the raw body) and `X-Org-Id` (A20).
- **Body:** the brief's sample, plus `portalId` and `customerId` (A18), with either `changedFields` or a full record (§7).

| Code | When | Salesforce should |
|---|---|---|
| 200 | Stored, or a duplicate already stored (§5, §8) | Stop |
| 400 | Malformed, missing fields, unknown object type, too big (§5) | Stop. We alert, since a retry will not fix it |
| 401 | Bad signature or wrong org (§5) | Stop. **Risk:** if *our* secret is wrong (a bad deploy or rotation), every genuine webhook gets 401, Salesforce stops redelivering, and no error appears on our side. A 401 alert (§11) catches it. The 15-minute reconcile (§10) keeps pulling changes through the API meanwhile, so we are delayed, not lossy |
| 5xx | Our commit failed | Redeliver |

We never answer 429. Store-first absorbs bursts (§5), so we never ask Salesforce to slow down.

### Interface 2: the Salesforce calls we make (us → Salesforce)

All of these go through the single sender's limiter, and all count against 80/s, including retries (A4).

| Call | Used for | See |
|---|---|---|
| Upsert by `Portal_Id__c` | Portal creates; a retry cannot duplicate | §6, A16 |
| Update by `Id` | Portal edits and corrections | §4, §7 |
| Read by `Id` | Backstops: missing echo, timed-out call, early contact or edit | §6, §7, §9 |
| Query "changed since T" | Post-outage reconcile | §10, A7 |
| Query by email or name | Create fallback if upsert is refused | A16 |

| Response | What we do |
|---|---|
| 2xx | Success: the row becomes `sent`, and `sf_id` is set on a create (§4, §6) |
| 429 / 503 with Retry-After | Slow down and keep the row. The limiter pauses for Retry-After (A6) |
| Other 4xx (validation) | Permanent: mark the row failed, alert, and its dependants wait (§6) |
| Refused connection / other 5xx | Not landed: retry with backoff |
| Timeout / dropped after send | Unknown: read, then resend at most once (§9) |

### Interface 3: the portal save (portal user → portal)

The brief's sample has no time and no versions. We add `baseVersions`; the time and the actor come from the server.

```
POST /records/Contact/{portalId}          (create: POST /records/Contact, no id)
{
  "changedFields": { "city": "Noida", "phone": "+919876543210" },
  "baseVersions":  { "city": 1201,    "phone": 1187 }
}
```

- **Actor:** the signed-in user from the session. An `editedBy` in the body is ignored.
- **Time:** the server clock at commit (§7).
- **`baseVersions`:** the version of each field as the form loaded it (§7, step 1).

Response: **200** if at least one field was saved, **409** if every field was rejected. The body has the same shape either way:

```
{
  "saved":    { "city":  { "version": 1240 } },
  "rejected": { "phone": { "currentValue": "+91 98765 00000",
                           "changedBy": "sales.user@client.example",
                           "changedAt": "2026-11-02T11:30:04Z",
                           "version": 1238 } },
  "sync": "queued"
}
```

The UI shows each rejected field with who changed it and when, and the user can save again from the new version (§7, step 3). `sync` tells the user the change is queued for Salesforce, not already there. Creates return the new `portalId`. 400 means our own validation failed; 401/403 mean an authentication problem.

## 3. Subproblems in build order

**Principle: silent data loss first, loud failures later.** A wrong current value, a lost edit or a missing history row can go unnoticed for weeks. A rejected call or a stalled queue shows up on a dashboard within minutes. Each step ends with a test that would catch its failure. The brief's four demo checks are marked ★.

| # | Subproblem | Why here | Component it adds | Sections |
|---|---|---|---|---|
| 1 | Per-field state, history, conflict rule, and the `portal_id` ↔ `sf_id` map | Every later step writes through these. A wrong rule here silently picks the wrong value or drops history. Nothing can be stored without knowing which record an event is for, so the ID map is needed from the first test | Record tables with per-field state; `field_history`; the conflict function | §4, §6 (IDs), §7 |
| 2 | Duplicates and out-of-order events, including the intake transaction (dedup + store) and the full-record filter | Silent: a duplicate writes a second history row, and an old event can overwrite a new one. ★ duplicate, ★ older after newer | `processed_events`, `inbound_events`, apply worker | §5 (intake), §8 |
| 3 | **Inbound reconcile after an outage** (the "changed since T" query through the full-record filter) | Silent: webhooks lost in an outage leave Postgres wrong with no error at all. It also rests on the biggest open question (A7), whose answer could change the design, so we want it early | `sync_state`, the reconcile job | §10, A7, A8 |
| 4 | Outbox, rate limiter, retries, staleness check, timeouts, restart | First loud part. It is a prerequisite for 5 and 6, and it holds the restart guarantee. ★ pending call survives a restart with Salesforce down | `outbox`, the single sender (advisory lock), token bucket | §4, §9 (timeouts), A4, A6 |
| 5 | Echoes, loop rule, corrections | It can only be tested once we send. Silent if wrong: Salesforce quietly holds a different value from us. ★ webhook not sent back | Echo matcher and correction check (no new table) | §7 (corrections), §9 |
| 6 | Creates, upsert, dependencies, early contact or edit, owners | Duplicate records are silent, but they need 4 and 5 to exist, and most of the risk is in A16, which is a question for the client | `depends_on`, upsert path, `user_map` | §6 |
| 7 | Outage drain: reconcile before drain, fast lane, the arithmetic | Mostly the outbox from 4 running at volume. What is left is ordering and the A10 decision | Outage circuit; fast lane only if A10 holds | §10 |
| 8 | Intake HTTP edge: signature, checks, response codes | Well understood and easy to test, so low uncertainty. It must be done **before anything faces the internet**, though, because a missing signature check is silent too | The public HTTPS endpoint | §2, §5 |
| 9 | Alert thresholds | The metrics themselves are built with the step they measure. This step only sets the thresholds and who is called | Alert rules | §11 |

Each component appears at the first step that needs it. No step adds a component it does not use.

**Where this differs from the first proposed order** (1 state/history/conflict, 2 dupes/order, 3 outbox, 4 echo, 5 creates, 6 outage, 7 intake, 8 monitoring):
- **The ID map moved into step 1.** Every event names a Salesforce `Id`, and every row we store keys on `portal_id`. The conflict rule cannot be tested without the map, so it is not part of "creates".
- **The inbound reconcile was split out of "outage" and moved to step 3.** Lost webhooks are the purest case of silent loss. The drain half of the outage (step 7) is a loud, queue-shaped problem and stays late.
- **Step 8 got a note.** Building intake late is fine. Exposing anything without it is not.

## 4. Data we store

All tables, and where each is defined:

| Table | Holds | Defined in |
|---|---|---|
| customers, contacts | `portal_id`, `sf_id`, and per field: `value`, `version`, `occurred_at`/`ordered_at`, `source`, `sf_value`, `sf_occurred_at` | §6, §7 |
| `outbox` | What Salesforce still needs to receive | below |
| `field_history` | Every edit, from either side | below |
| `inbound_events` | Verified webhooks and reconcile results waiting to be applied | §5 |
| `processed_events` | Dedup keys, 7 days | §8 |
| `sync_state` | `reconciled_through`, outage start and end | §10 |
| `user_map` | Salesforce user `Id` ↔ portal user, by email | A25, §6 |

The outbox and the history log are kept separate on purpose. The **queue** holds what Salesforce still needs to receive, and it merges. The **history log** holds every edit that ever happened, and it never merges or deletes.

### Outbound queue: `outbox`

| Column | Meaning |
|---|---|
| `id` | Row id |
| `object_type`, `portal_id` | The record this call is for. Keyed on our own id, because a record created in the portal has no Salesforce `Id` until its create succeeds (§6) |
| `operation` | `upsert` (create or update by `Portal_Id__c`) or `update` (by Salesforce `Id`), chosen at send time (§6) |
| `depends_on` | The `portal_id` of a record this call refers to, for example a contact's new customer. The row waits until that record has a Salesforce `Id` (§6) |
| `fields` | JSON map of field → `{value, version}`. `version` is the `field_history` row id of the portal edit that set this value |
| `status` | `pending`, `sending` (call made, no answer yet) or `sent` (Salesforce accepted it, echo not yet matched) |
| `attempts`, `next_attempt_at` | Retry state; survives restarts |
| `created_at`, `updated_at` | Server clock |

A record has at most one `pending` row, enforced by a unique index on `(object_type, portal_id)` where `status = 'pending'`. It also has at most one **in-flight** row, meaning `sending` or `sent`. A write stays in flight until its echo is matched (§7), not just until the HTTP response, because the echo is what tells us when the write landed.

**Merge rule for a new portal edit to record R:**
1. If R has a `pending` row, merge the edit into it field by field. A field in the new edit overwrites that field's value in the row. Other fields in the row stay as they are.
2. If R has no `pending` row, insert one, even when R has an in-flight row.
3. An in-flight row is never modified. It is already on the wire, and changing it would make the record of what we sent wrong, which breaks echo matching.

**Rules this forces on the worker:**
- The worker does not pick up R's `pending` row while R has an in-flight row. Otherwise two calls for R could race, and the older one could land last in Salesforce.
- If the `sending` row fails and will be retried while a `pending` row exists, fold it into the `pending` row. Fields already in the `pending` row keep their value because they are newer. Fields only in the failed row are added. The failed row is then deleted. This way one call carries both, and nothing older overwrites anything newer.
- On HTTP success the row becomes `sent`. It is deleted when its echo is matched, or after the 15 s backstop read (§7).
- **After a restart or a sender failover (§2),** the new sender first deals with what the old one left:
  - A `sending` row has an **unknown outcome**: the process may have died before or after Salesforce received the call. It goes through the timeout rule (§9): read the record once, then resend at most once. A create simply resends its upsert (§6).
  - A `sent` row keeps waiting for its echo. Its 15 s backstop counts from the stored `updated_at`, so an overdue row is read straight away.
  - `pending` rows are untouched and go out in the normal way.
  - Nothing is held only in memory. Timers are rebuilt from stored timestamps.
- **Inbound after a restart:** an apply transaction cut off by the crash rolled back, so its `inbound_events` row is still `new` and is applied again. Parked events stay parked until their echo or backstop.

**Staleness check before every send.** In the same transaction that moves a row from `pending` to `sending`, lock R and check each queued field. That transaction **commits before the HTTP call starts**, so the exact payload is on disk before Salesforce can echo it. The echo can arrive before the call returns.
1. The current record table stores, for each field, the `field_history` id of its current value (§7). Compare that id with the field's `version` in the row.
2. If they match, the queued value is still current, so keep the field.
3. If they differ, something newer won since we queued it, for example a sales edit applied by webhook or by the post-outage reconcile. Drop that field from the call. Nothing is lost: the portal edit is still in `field_history`.
4. If every field was dropped, delete the row and make no call. That saves budget.
5. Count the dropped fields as a metric. A sudden rise means many conflicts.

"Current" means whatever the conflict rule (§7) decided when it applied the newer edit. The check does not decide winners, it only refuses to undo them.

The check compares versions, not values, because of this sequence: portal sets city = Noida, sales sets Delhi, then sales sets Noida again. A value comparison would say the queued Noida is still current and send it. That is harmless but wasted, and it would come back as an echo webhook. A version comparison drops it correctly.

**Gap it does not close on its own:** a sales edit made in Salesforce after our check but before our call lands. Postgres has not seen that edit yet, so no local check can catch it. §7 closes it after the fact: we track what Salesforce holds per field and send a correction when it disagrees with the winner.

**Effect on the arithmetic:** the backlog is now bounded by the number of distinct records edited, not the number of edits. The 172,800 in §10 stays as the worst case, where every edit hits a different record.

### History log: `field_history`

One row per field per edit, from either side. What happened (value, actor, times, source) is never changed or deleted. Only a few columns are filled in later, and each only once: `applied`, when a parked edit is decided (§7); `landed_at`, when a portal edit's echo is matched (§7); and `confirmed_event_id` with `confirmed_actor`, when a late webhook matches an edit the reconcile already recorded (§10). A unique constraint on `(source, origin_id, field)` means the same edit can never be recorded twice (§8).

| Column | Meaning |
|---|---|
| `object_type`, `portal_id`, `field` | What changed. Keyed on our own id, which every record has from its first moment, whichever side created it (§6) |
| `old_value`, `new_value` | Before and after, as we saw them |
| `actor` | Salesforce: `changedBy` from the webhook. Portal: the signed-in user from the session, not from the request body |
| `source` | `salesforce` or `portal` |
| `occurred_at` | Salesforce: `occurredAt` as reported. Portal: server clock at save |
| `ordered_at` | The time used for comparisons. Equal to `occurred_at`, except for a Salesforce event dated more than 5 min in our future, where it is our `received_at` (§5) |
| `recorded_at` | Server clock when we wrote the row |
| `origin_id` | Salesforce `eventId`, or our id for the portal save |
| `applied` | Whether this edit became the current value (false for an older edit that arrived late). Empty while parked |
| `landed_at` | Portal edits only: the echo's `occurredAt`, meaning when it landed in Salesforce (§7) |
| `confirmed_event_id`, `confirmed_actor` | Reconcile rows only: filled once if the edit's own webhook arrives later (§10). Until then, `actor` is the record's last modifier, which may be someone else |

A portal save writes the record, its `field_history` rows, and the `outbox` merge **in one Postgres transaction**. Merging in the queue therefore never loses history. If finance changes the city twice before the first change is sent, Salesforce gets one call with the second value, and the history keeps both edits with their actors and times.

## 5. Inbound path (webhook → Postgres)

Two steps, both ours, joined by one Postgres table, `inbound_events`:
1. **Intake** (the HTTPS endpoint) authenticates and checks the webhook, stores it, and answers.
2. **Apply** (a worker) runs the rules in §6–§8 against each stored event.

Intake never calls Salesforce, so a slow Salesforce cannot slow it.

**How this fits the brief.** The brief says:

> "Our endpoint has to accept it, check it, and apply it before anything is stored."

Storing first can look like it contradicts that. We read "stored" as **stored into the portal's copy of the data**: the customer and contact records and their history. On that reading:
- **Every check runs before anything is written:** signature, org, size, required fields, object type, field names. A webhook that fails a check leaves no trace except a counter.
- What intake writes is the **verified message itself**, plus its dedup row. That is part of accepting it, so that a 200 is a promise we can keep.
- **No record or history row changes until the apply step,** which runs the §6–§8 rules in one transaction.

*Question:* does the client mean no persistence at all before apply? If so, we apply inline in the request. We would lose the burst protection described below, and during a mass update Salesforce would see slow responses and redeliver.

### Is it really from Salesforce?

- HTTPS only.
- We verify the **HMAC-SHA256 signature over the raw body bytes**, before parsing anything, with a constant-time comparison (A20). During a secret rotation we accept either the old or the new secret.
- The org id header must be the client's org.
- Failure: **401**, nothing stored, and the failure is counted (§11).
- We do not add a timestamp freshness window. A replayed genuine event is harmless: it is a duplicate within 7 days (§8, Layer 1), and after that it cannot write history (§8, Layer 2) or move a value backwards (§7). A freshness window would also risk rejecting a legitimate late redelivery.

### Checks before anything is stored

In this order, and any failure answers **400**, stores nothing, and is counted (§11):
1. Body at most 1 MB. A record has 6 fields, so anything bigger is wrong.
2. Signature (above), then parse the JSON.
3. Required fields are present: `eventId`, `recordId`, `objectType`, `occurredAt`, `changedBy`, and `changedFields` or a full record.
4. `objectType` is Account or Contact (A17).
5. `occurredAt` parses as a valid time. A future value is **not** rejected; see below.
6. Field names: we keep only the fields in scope (customer name, status, owner; contact full name, phone, email, city, owner, customer), plus `portalId` and `customerId` (A18). Unknown fields are dropped and counted, but they do not reject the event.

We do **not** validate field *formats*, such as email syntax. Salesforce is a source of truth for its own users' data, so a value it accepted is stored as is.

A 400 will not get better if Salesforce retries it, so a rise in 400s raises an alert (§11) rather than waiting for redelivery.

**`occurredAt` in the future.** If `occurredAt` is more than 5 minutes after our `received_at`, the event is still accepted. The signature is valid, so it is a real sales edit; Salesforce's clock is just off. Rejecting it would lose that edit.
- We store it, and **alert** (clock drift, A12).
- For every §7 and §8 comparison we use **`ordered_at` = our `received_at`**. A far-future time would otherwise win every later comparison, and nothing could ever replace that value.
- **History keeps the original timestamp.** `field_history.occurred_at` is what Salesforce reported. `ordered_at` sits beside it, and is the same as `occurred_at` for every normal event.
- The per-field `occurred_at` and `sf_occurred_at` (§7) hold `ordered_at`.
- 5 minutes is well above ε (A12), so normal drift never triggers this.

### When we answer 200

**After the intake transaction commits, not after the event is applied.** The intake transaction:
1. inserts into `processed_events` with `ON CONFLICT DO NOTHING` (§8, Layer 1). A conflict means a duplicate: roll back and answer **200**.
2. inserts the event into `inbound_events`, with status `new`;
3. commits, then answers **200**.

If the commit fails, we answer **5xx** and Salesforce redelivers. A 200 therefore means the event is safely on disk. It does not mean the event is applied yet.

### Bulk updates: store first, apply later, always

A mass update of 50,000 contacts can send 50,000 webhooks within a minute. If we applied them inline, each request would hold record locks and run §7 while Salesforce waited. Under a burst, responses would slow, Salesforce would time out and redeliver, and the redeliveries would add more load.

So **every** webhook takes the store-first path, not only during bursts. One code path is easier to test than a normal mode and a burst mode.

- **Intake cost** is one signature check and two small inserts, a few milliseconds. Postgres takes thousands of these a second, so a burst queues in `inbound_events`, not in Salesforce's retries.
- **Apply workers** take `new` events, serialized **per record** (events are partitioned by a hash of `recordId`), and run in parallel across records. Applying an event and marking it `applied` happen in **one transaction**, so a crash re-applies nothing and loses nothing.
- **Ordering within a record** does not need to be perfect. §7 and §8 already handle out-of-order events. Workers take events oldest `occurredAt` first only to reduce history marked `applied = false`.
- **Throughput (an estimate, to be measured):** about 2 ms per apply × 8 workers ≈ 4,000 events/s. A 50,000-event burst would clear in about 12.5 s. A normal peak of 12/s is 0.3% of that.
- **Lag is the number to watch:** the age of the oldest `new` event (§11). Normally it is under a second. If a burst pushes it past 30 s, that is a breach of the sync target, and we alert.
- **Backstop reads during a burst** (contact before customer, edit before create, §6) are combined: one read per unknown Salesforce `Id`, however many events wait on it. They go through the same rate limiter as everything else (§4).
- **Parked events (§7)** stay in `inbound_events` until their echo or backstop decides them.

## 6. Outbound path (portal edit → Salesforce)

### The path, step by step

One portal edit, from save to Salesforce:

1. **Save (portal app, one transaction):** check `baseVersions`, and reject stale fields (§7). Write the record and one `field_history` row per field. Merge the change into the record's `pending` outbox row (§4).
2. **Pick up (sender):** take the oldest eligible `pending` row. It is eligible if it has no in-flight row for the same record and no unmet `depends_on` (below), and the limiter has a token for it (80/s, A4).
3. **Claim (one transaction):** run the staleness check and drop superseded fields (§4). Re-check `value ≠ sf_value` for a correction (§9). Move the row to `sending`, and **commit before the call** (§4).
4. **Call:** `update` by `sf_id`, or `upsert` by `Portal_Id__c` if the record has no `sf_id` yet (below).
5. **Response:**
   - 2xx: the row becomes `sent`.
   - 429 or 503: wait for Retry-After and keep the row.
   - Any other 4xx: the row is marked failed and an alert is raised.
   - A refused connection or 5xx: retry with backoff.
   - A timeout: the outcome is unknown, so follow §9.
   - All of these are in §2, Interface 2.
6. **Echo:** the webhook for our write is matched to the in-flight row (§7). It sets `sf_value` and `landed_at`, and the row is deleted. With no echo within 15 s, we read the record once instead (§9).

The rest of this section covers creates and the links between records.

### IDs: two per record, one mapping

Every record in Postgres has:
- `portal_id`: a UUID **we assign at the moment the record first exists**, whichever side created it. All our tables key on it (§4).
- `sf_id`: the Salesforce `Id`. It is unique, and empty until Salesforce has the record.

| Created in | `portal_id` | `sf_id` | `Portal_Id__c` in Salesforce |
|---|---|---|---|
| Portal | Assigned at save | Filled when the create succeeds or its echo arrives | Set by our create |
| Salesforce | Assigned when the first webhook arrives | From the webhook's `recordId` | Empty. We don't need it, because we look these up by `sf_id` |

### Creates that retry safely

A portal create is an **upsert by `Portal_Id__c`** (A16), with `Portal_Id__c = portal_id`:
- **First attempt:** no record has that `Portal_Id__c`, so Salesforce creates one and returns its `Id`.
- **Retry after a timeout:** if the first attempt landed, the upsert finds that record and updates it with the same values, so there is no duplicate. If it didn't land, the upsert creates it now.

So a create needs **no read-before-resend**. The §9 timeout rule (read, then resend once) is still used for updates, but a create just resends the upsert. One unique key in Salesforce makes the whole thing safe to repeat. If the client will not allow the field, a timed-out create instead runs one exact-match query by email or name before resending (A16 fallback). That is weaker, and can occasionally produce a duplicate.

**Recording the `Id`:** whichever arrives first fills `sf_id`: the upsert response, or the create's echo, matched by its `portalId` (A18). The echo can win the race, which is why A18 adds that field. Whichever arrives second finds `sf_id` already set and changes nothing.

**Updates to a record whose create has not been sent yet** merge into the same pending row (§4), so the create carries the latest values in one call. **Updates while the create is in flight** go into a new pending row, which waits for the in-flight row to end (§4). By then `sf_id` is known.

**Choosing the operation at send time:** `update` by `sf_id` if we have it, otherwise `upsert` by `Portal_Id__c`. A record created in Salesforce always has an `sf_id`, so it never needs `Portal_Id__c`.

### Dependencies: customer first, then contact

Finance creates customer C and then contact K belonging to C. K's create needs C's Salesforce `Id` for `AccountId`, and C has none yet.

**Rule:** an outbox row that refers to another record without an `sf_id` gets `depends_on` = that record's `portal_id`. The worker **skips a row whose dependency has no `sf_id` yet**. When it sends the row, it fills in `AccountId` from the dependency's `sf_id` at that moment. The queue stores `portal_id`s, never a Salesforce `Id` that does not exist yet.

```
t=0.0  finance saves C               outbox: C upsert
t=0.5  finance saves K (customer=C)  outbox: K upsert, depends_on=C       (skipped: C has no sf_id)
t=1.0  worker sends C                C in flight
t=1.4  C's upsert returns Id 001…    C.sf_id set                          (K now eligible)
t=2.0  worker sends K with AccountId=001…
```

- **Latency:** K waits for one round trip of C's create, about 1–2 s, so it stays far inside 30 s. K waits for C's *response*, not for C's echo, because the `Id` is all K needs.
- **The same rule covers updates.** Moving an existing contact to a customer that is still being created waits the same way.
- **Outage:** C and K are both queued, and the drain respects `depends_on`. C was saved first, so it is usually sent first anyway. The arithmetic in §10 does not change, because a create is one call like an update.
- **C is rejected permanently** (for example, a Salesforce validation error): C's row is marked failed and stops retrying. Everything that depends on C waits. Both show as "not synced" in the portal, and we alert (§11). We never send K without its customer.
- **What we did not use:** Salesforce can set a lookup by the parent's external ID, and that would avoid the wait. It still fails if C has not been created yet, so the ordering rule is needed either way. That makes it an optimisation for later, not a replacement.

### First webhook for a new record is an edit, not the create

Webhooks can arrive out of order, so the create of record R (10:00) can arrive after an edit to R (10:01). The edit names an `Id` we have never seen.

**Rule: create R from the edit, and let the create fill in the rest.**
- The edit makes a new portal record with a new `portal_id` and `sf_id` = the event's `recordId`. The fields the edit named get their values and `sf_occurred_at` = 10:01. The fields it did not name are empty, with no `sf_occurred_at`.
- **When the create (10:00) arrives,** it is handled per field by the §8 rules:
  - Fields with no `sf_occurred_at` (empty so far) are filled from the create.
  - Fields the edit already set are newer, so the create's values for them go to history with `applied = false`, and the current value stays.
- **A create event is treated as a changed-fields event,** even if webhooks carry the full record. Every value in a create really was set by that create. So the full-record skip rule (§7) does not apply to it: an older field still gets its history row with the creator as actor.
- **Backstop:** if the create has not arrived within **15 s**, we read R by `Id` once (one call) and fill the empty fields from it. This also covers a lost create webhook.
- **Until then** R shows in the portal with some fields empty. It is not queued anywhere, because a webhook never queues anything (§9). Empty on both sides of the §7 comparison means `value = sf_value`, so no correction is triggered.
- With A18, the edit carries `customerId` for a contact, so even a partial contact is linked to its customer. That then follows the rule in the next subsection.

### Contact webhook before its customer

A sales user creates customer C and contact K. K's webhook arrives first, with `customerId` = C's `Id` (A18), which we have never seen.

**Rule: store the contact now, and link it when the customer turns up.**
- K is saved straight away with its customer recorded as **unresolved**. We keep `customer_sf_id` = C's `Id` and leave `customer_portal_id` empty. K is visible in the portal within the 30 s target, with its customer shown as "syncing".
- **When C's webhook arrives,** C is created with its own `portal_id`. Then every contact waiting for C's `Id` is linked, in the same transaction, through an index on `customer_sf_id`.
- **Backstop:** if C has not arrived within **15 s**, we read C from Salesforce by `Id` (one call) and process it as a Salesforce record, as if its webhook had come. This also covers C's webhook being lost.
- **During an outage** that read fails as well. K stays unresolved until the post-outage reconcile (§10) brings C in.

**Why not the alternatives:**
- *Holding K's webhook until C arrives:* if C's webhook is lost, K waits forever, and it misses the 30 s target even when nothing is lost.
- *Rejecting K so Salesforce redelivers it:* that depends on retry behaviour we have not confirmed (A9), and wastes deliveries.
- *Reading C every time:* a call per contact, when C's own webhook usually arrives within a second.

**The customer field in §7.** For a contact's customer, `value` holds C's `portal_id` and `sf_value` holds C's Salesforce `Id`, and they are compared through the ID mapping. While the link is unresolved the two cannot be compared, so no correction is queued for that field until C resolves. The other fields of K sync normally.

### Owner fields

- **Value:** the Salesforce user `Id` (A25). The portal shows the mapped name.
- **Portal saves:** the form only offers users in `user_map` who have a Salesforce `Id`. A save naming anyone else is rejected for that field with "this person has no Salesforce user" (§2, Interface 3).
- **Inbound:** an owner `Id` that is not in `user_map` is still stored. It is shown as "unknown Salesforce user" and triggers one `user_map` refresh, which is one query call.
- **Salesforce refuses the owner** (for example an inactive user): this is the permanent-failure path (§2, Interface 2). The row is marked failed, a ticket is raised, and the record shows "not synced".
- **Cascades:** when a customer's owner changes, Salesforce may also change the owner of its contacts. Those contact webhooks come from our integration user, but we never wrote to those contacts, so they are **not echoes**. They are automation side effects: ordinary Salesforce edits, with actor "Salesforce automation, on write by <portal user>" (§7, echo matching). Treated as late echoes, they would be corrected straight back.

### Capacity

At peak: 8 calls/s plus 10% retries ≈ 8.8 calls/s, which is 11% of the 80/s ceiling. Queue wait is negligible. End-to-end delay is how often the worker checks for work (about 1 s) plus the Salesforce response time (0.3–1 s). That is well under 30 s.

## 7. Conflict rule (both sides change the same record)

Edits to different fields never conflict. Each field is decided on its own, so finance's city and sales' phone both survive. This section is about two edits to the **same field**.

### What we store per field

On the current record:

| Field | Meaning |
|---|---|
| `value`, `version` | The current winner. `version` is its `field_history` row id |
| `occurred_at`, `source` | When the winner was made, on which clock (`salesforce` or `portal`). Holds `ordered_at` (§4, §5) |
| `sf_value`, `sf_occurred_at` | What Salesforce holds, according to the Salesforce event with the highest `ordered_at` we have seen. Echoes of our own writes count as Salesforce events |

On each `field_history` row from a portal edit there is also `landed_at`: the `occurredAt` of that edit's echo, meaning when it landed in Salesforce, on Salesforce's clock. It is empty until the echo is matched.

### Which time field we use

| Edit | Time field | Clock | Also carries |
|---|---|---|---|
| Webhook | `occurredAt`, used as `ordered_at`, which is our `received_at` if `occurredAt` is more than 5 min in our future (§5) | Salesforce | `changedBy` |
| Portal save | `occurred_at`, server clock at commit (never from the browser or the request) | Ours | Actor from the session, and the `version` of each field as the form loaded it (`base_version`) |

### The rule: incoming edit E against current winner W

**All comparisons below use `ordered_at`** (§4). For a normal webhook that is its `occurredAt`; for a portal save it is the server time at commit. We write `occurredAt` below where the Salesforce event's own time is meant.

**Step 1: did E see W?** If E's author had W in front of them, E is a deliberate change of W and wins, whatever the clocks say.

| E | W | E saw W when… |
|---|---|---|
| Portal save | Anything | `E.base_version == W.version`. The form showed W. |
| Salesforce edit | Portal edit | `W.landed_at < E.occurredAt`. W was in Salesforce when the sales user saved. Both times are on Salesforce's clock. |
| Salesforce edit | Salesforce edit | Same clock: compare `occurredAt` (out-of-order handling is in §8). |
| Portal save | Portal save | Saves lock the record and commit one at a time, so W is always visible to a form loaded after it. |

If W is a portal edit that is **still queued**, it has not reached Salesforce, so a sales edit E did not see it.

If W is a portal edit **in flight with no echo yet**, we cannot answer step 1. We **park E** (written to `field_history` as undecided) until W's echo arrives, then decide. If no echo arrives within **15 s of Salesforce accepting our call** (the row reaching `sent`, §4, §9), we read the record from Salesforce once and use what it shows (A13). For a call that timed out, the 15 s count starts at the send instead (§9). 15 s keeps the decision inside the 30 s target.

**Step 2: if E saw W, E wins.**

**Step 3: if E did not see W.**
- *E is a portal save, whatever side W came from:* **reject that field.** The user sees "City changed to Delhi by sales.user@… at 10:00:00", and can review and save again. Other fields in the same save whose versions are current are still saved, because different fields never conflict. No clock is consulted. The user is present, so they can decide better than a timestamp can.
- *E is a webhook (or reconcile result) against a portal W:* this is **the only cross-clock comparison**. The later one wins **only if it is later by more than ε = 2 s** (A12). Within ε we cannot tell the order, so **Salesforce wins** (A14). A webhook cannot be rejected back to its author, so it has to be decided by time.
- *E is a webhook against a Salesforce W:* same clock, compare `occurredAt` (§8).

**Step 4: record both.** The winner becomes current. The loser is in `field_history` with `applied = false`, so its value, actor and time are kept.

"Saw" on the Salesforce side means "was in Salesforce when the sales user saved". Salesforce does not tell us what was actually on that user's screen, so a page left open for an hour still counts as having seen the value. This is a limit of what we can know, not a choice.

### Full-record input: which fields actually changed

The post-outage reconcile query (A7) returns whole records with one record-level timestamp. A webhook may also carry the full record instead of only the changed fields; the brief leaves that open. In both cases most fields in the payload did not change. Treating them all as edits at the record's timestamp would be wrong.

> Sales changes only the phone during the outage. The reconcile returns the record with city = Pune and the phone change's timestamp. Our queued Noida is waiting. If city = Pune counted as a new Salesforce edit, it would beat Noida, and the staleness check would drop Noida. Finance's change would be lost to a value nobody edited.

**Rule:** for full-record input, check each field in this order:
1. **If the event is not newer than `sf_occurred_at`, skip the field.** We already know a later Salesforce state for it. A difference from `sf_value` here only means the value has moved on since this snapshot, not that this event changed it. Equal timestamps are skipped too.
2. **If its value equals `sf_value`, skip the field.** Salesforce still holds what we already knew.
3. **Otherwise it is a Salesforce edit.** It goes through steps 1–4.

A skipped field creates no edit, no history row and no conflict.

Changed-fields-only events are different. Every field they name was really changed by that event, so an older one still gets its one history row with `applied = false` (§8). Only full-record snapshots are skipped.

For changed-fields-only webhooks the payload already names what changed, so every field in it is an edit. If webhooks turn out to carry the full record, this same filter applies to them, so the design works under either answer.

**Limits of full-record input:**
- *The timestamp is the record's, not the field's.* A changed field gets the record's last-modified time, which may be later than when that field actually changed. In an ε comparison this can only make the Salesforce edit look newer, so the error leans towards Salesforce winning.
- *The actor is the record's last modifier,* who may not be the person who changed this field. History records it as "last modifier per reconcile", not as a confirmed actor (A8).
- *A → B → A in Salesforce during the outage* is invisible: the field equals `sf_value`, so it counts as unchanged. A queued portal value would then be sent over a sales edit that restored A. Only field history from Salesforce (A8) could close this.
- *Out-of-order full-record events lose changes in between.* Say event 1 (10:00, Asha) changes the city and event 2 (10:05, Ravi) changes the phone, and event 2 arrives first. Its snapshot shows the new city, which differs from `sf_value`, so the city change is recorded at 10:05 **under Ravi**. When event 1 arrives, it is older than `sf_occurred_at`, so it is skipped. The current value is right, but the history has the wrong actor and time for the city, and Asha's edit is not in it. This is the price of not writing false rows from stale snapshots.
- This is a strong reason to prefer changed-fields-only webhooks, which have neither problem. It is worth asking the client to configure that if they can.

### Worked examples

**Finance corrects a sales edit.** Sales sets city = Delhi at 10:00:00. Finance opens the record, sees Delhi, and saves Noida at 10:00:01. `base_version` = Delhi's version, so finance saw it and **Noida wins**. The two are 1 s apart, inside ε, but ε is never consulted.

**Sales corrects a portal edit.** Finance saves Noida at 10:00:00. It lands in Salesforce, and the echo says 10:00:01. Sales changes it to Delhi at 10:00:05 (Salesforce clock). `landed_at` 10:00:01 < 10:00:05, so sales saw Noida and **Delhi wins**.

**Finance's form is out of date.** Finance loaded the form before sales' Delhi edit existed and saves Noida 1 s after it. `base_version` ≠ Delhi's version, so finance did not see Delhi. **The city field is rejected**, and finance is shown "changed to Delhi by sales.user@… at 10:00:00". The 1 s gap is never looked at. If finance saves Noida again from the refreshed form, the first example applies and Noida wins.

**A webhook that did not see our value.** This is the only case decided by clocks. The correction timeline below shows it: Delhi arrives against a Noida it did not see, 1 s apart and within ε, so Delhi wins.

### Keeping Salesforce in line: corrections

The local rules decide the winner in Postgres. Salesforce can still hold something else. This happens when a sales edit lands between our staleness check (§4) and our call landing, so our older value overwrites it in Salesforce.

**Rule:** whenever the winner or `sf_value` changes for a field, compare them. If `value ≠ sf_value` and the record has no write in flight, queue a correction carrying the winner's value and version. The staleness check accepts it, because that version is current.

| Time | Event | Winner (Postgres) | `sf_value` |
|---|---|---|---|
| 10.0 ours | Finance saves Noida; check passes; payload committed; call starts | Noida | Pune |
| 11.0 SF | Sales sets Delhi in Salesforce | Noida | Pune |
| 12.0 SF | Our call lands and overwrites Delhi | Noida | Pune |
| — | Delhi webhook arrives. W = Noida is in flight with no echo, so it is parked | Noida | Delhi (11.0) |
| — | Echo of our write arrives, `occurredAt` 12.0. `landed_at` = 12.0 > 11.0, so sales did not see Noida. Concurrent, 1 s apart, within ε, **Delhi wins** | Delhi | Noida (12.0) |
| — | `value` Delhi ≠ `sf_value` Noida, so a correction is queued and sent | Delhi | Noida |
| — | Correction's echo arrives | Delhi | Delhi: agree, stop |

**Why it stops:** a correction is only queued while `value ≠ sf_value`, and its echo makes them equal. Another correction needs another disagreement, and only a new edit can cause one. As a safety net, if one field gets **more than 3 corrections in an hour**, we stop correcting it and alert. That catches automation we do not know about.

### Echoes and Salesforce automation

**Matching.** A webhook is an echo of our write when `changedBy` is our integration user (A13) and the record has an in-flight row. The payload was committed before the call (§4), so a match works even when the echo beats the HTTP response.

A webhook from our integration user for a record with **no** in-flight row is a late echo (§8, §9) only for fields whose value equals the last value we wrote to that field. Any other field is an automation side effect, for example an owner change cascading from a customer to its contacts (§6). It is handled as an ordinary Salesforce edit through steps 1–4.

For each field in a matched echo:
- **Same value as we sent:** this confirms the write. Set `landed_at` on the edit's history row, and update `sf_value` / `sf_occurred_at`. It is not a new edit: no new history row, nothing queued.
- **Different value:** Salesforce automation changed what we sent, for example a flow reformatting `+919876543210` to `+91 98765 43210`. Update `sf_value` either way, and write a history row with `source = salesforce` and actor "Salesforce automation, on write by <portal user>". Then:
  - **If the edit we sent is still the winner** (its version is still the field's current `version`): **adopt Salesforce's value as the winner**, and set `value = sf_value`. They now agree, so nothing is corrected. Without this, we would send our format, the flow would reformat it, and we would correct it again, forever.
  - **If something newer has won since we sent it** (a later portal save, or a sales edit that beat it): do not adopt. The automation reformatted a value that is no longer current, so it must not overwrite the newer winner. The history row gets `applied = false`. The normal correction rule then sees `value ≠ sf_value` and sends the current winner. If automation reformats that one too, its echo comes back for an edit that *is* the winner, and is adopted, so this still stops.
- **A field we did not send:** if it differs from `sf_value`, it is an automation side effect: treat it as an ordinary Salesforce edit through steps 1–4. If it equals `sf_value`, it is unchanged (the full-record filter above), so ignore it.

An echo whose `occurredAt` is older than a Salesforce edit we already applied changes nothing. Both times are on Salesforce's clock, and the newer one stands.

The in-flight row ends when its echo is matched, or after the backstop read, 15 s after Salesforce accepted the call (§9).

### Ties, collected

| Tie | Resolution |
|---|---|
| Webhook against a portal value it did not see, within ε | Salesforce wins (A14) |
| Exactly equal timestamps across clocks | Same as above: inside ε |
| Portal save against a value it did not see | Not a tie: the field is rejected, no clocks |
| Two Salesforce events with the same `occurredAt` | Higher `eventId` wins. Consistent, though not meaningful (§8) |
| Two portal saves | Cannot tie: the record lock serializes them, and history ids come from a sequence |

This rule also changes §9: an echo is never simply dropped. It updates `sf_value`, and either confirms our write or is adopted.

## 8. Duplicate and out-of-order webhooks

### Out of order (summary; the rules are in §7)

Salesforce events are compared with each other per field by `occurredAt`, on one clock. An event older than the current Salesforce winner is still a real edit. It gets **one** history row with `applied = false`, and changes neither `value` nor `sf_value` (`sf_value` only moves to a newer `occurredAt`). Ties on `occurredAt` go to the higher `eventId`. Against a portal value, §7 steps 1–3 apply.

That holds for changed-fields events. For **full-record** events, a field whose event is not newer than `sf_occurred_at` is skipped entirely, with no history row, because a stale snapshot does not show what that event changed. Some changes in between can be missed as a result (§7, "Full-record input").

### Duplicates: three layers

**Layer 1: the dedup table, checked first.**

```
processed_events
  event_id     text primary key     -- Salesforce eventId (A15)
  record_id    text
  occurred_at  timestamptz
  received_at  timestamptz          -- our clock; drives retention
```

Every webhook, including echoes and events the full-record filter turns into no-ops, does this **as the first statement of the intake transaction that stores it** (§5):

```
INSERT INTO processed_events (...) VALUES (...) ON CONFLICT (event_id) DO NOTHING
```

- **1 row inserted:** new event. Store it in `inbound_events` in the same transaction, commit, and then answer HTTP 200. An apply worker applies it later (§5).
- **0 rows inserted:** duplicate. Roll back, answer HTTP 200, and do nothing else. We answer 200 so Salesforce stops redelivering; a 4xx might make it retry.
- **The transaction fails:** answer HTTP 5xx, so Salesforce redelivers and we try again from scratch.

**Marking as seen must be atomic with something durable.** A naive split fails either way:

| Order | Crash between the two steps | Result |
|---|---|---|
| Apply, commit, then mark as seen | Change applied, not marked | Redelivery applies it again: a second history row, and possibly a second correction |
| Mark as seen, commit, then apply | Marked, not applied | Redelivery is skipped as a duplicate: **the edit is lost** |

With store-first (§5) there are **two transactions, each atomic**:
1. **Intake:** mark as seen + store the event. Either both happen or neither does, so a marked event is always on disk to be applied, and nothing is lost.
2. **Apply:** apply the change + set the stored event to `applied`. Either both happen or neither does, so a crash leads to a retry of the stored event, never a second application.

This gives the same guarantee as one transaction covering everything, without holding record locks while Salesforce waits for our answer.

**Two copies arriving at the same moment** are handled by the same statement. The second `INSERT` waits on the first transaction's unique-index entry. If the first commits, the second gets a conflict and is a no-op. If the first rolls back, the second inserts and stores the event.

**Parked events (§7):** the dedup row was written at intake, so a redelivery while the event is parked is skipped.

**Retention: 7 days.** A15 assumes redelivery stops within 72 hours, so 7 days is more than double that. Rows are partitioned by `received_at` day, and a partition older than 7 days is dropped whole, which is cheaper than deleting row by row.

```
events/day (A1):   60,000 sales edits + ≤ 40,000 echoes   ≤ 100,000
7 days:            100,000 × 7                             =   700,000 rows
size:              700,000 × ~150 bytes (row + index)      ≈ 105 MB
worst days (A1):   (12 × 36,000) + (8 × 36,000) = 720,000/day
                   × 7 = 5,040,000 rows × 150 B             ≈ 760 MB
```

That is small for Postgres. The retention period is set by how long Salesforce can redeliver, not by space.

**Layer 2: history cannot hold the same edit twice, ever.** `field_history` has a unique constraint on `(source, origin_id, field)`. `origin_id` is the `eventId` for Salesforce edits and our save id for portal edits. History inserts use `ON CONFLICT DO NOTHING`. This covers what Layer 1 cannot:
- **A redelivery after the 7-day dedup row is gone.** That includes an old event arriving again after a newer one was applied. Its first arrival wrote one history row with `applied = false`. The second arrival hits the constraint, so it writes no new row, and because it is older than the winner it changes nothing else.
- **A bug that bypasses Layer 1.**

**Layer 3: a late echo can't write history.** Echoes never write their own history row (§7): a confirmed echo only sets `landed_at` on the portal edit's row. A duplicate echo that arrives after its in-flight row has ended, and after its dedup row has expired, matches nothing. It may only move `sf_value` forward if its `occurredAt` is newer than `sf_occurred_at` (it will not be, since the original already did that), and it creates no history row and queues nothing.

### What a duplicate never does

- Write a second history row: prevented by Layer 1, and by Layer 2 forever.
- Move a field backwards: `value` and `sf_value` only change for a newer edit, by the §7 rules.
- Trigger a second correction: a correction only fires when `value ≠ sf_value`, and a duplicate changes neither.

## 9. Loop prevention

**Rule.** Only two things put a row in the outbox:
1. a portal save, and
2. a correction, which is queued only while a field's `value ≠ sf_value` (§7).

A webhook never queues anything directly. It updates `value` and/or `sf_value` by the §7 rules, and then the correction check runs. Every write we make comes back as an echo that sets `sf_value` to what we sent, so after the echo the two agree and nothing more is queued.

**Finance edits: sent once, the echo stops it.**

| Step | `value` | `sf_value` | Queued? |
|---|---|---|---|
| Finance saves city = Noida (§4: history row, outbox row) | Noida | Pune | yes, the save |
| Payload committed, call made (§4) | Noida | Pune | in flight |
| Echo arrives: `changedBy` = integration user, in-flight row matches (§7). Sets `landed_at`, no history row | Noida | Noida | no: they agree. **Stops.** |

**Sales edits: applied, never sent back.**

| Step | `value` | `sf_value` | Queued? |
|---|---|---|---|
| Sales sets city = Delhi; webhook arrives, deduped (§8), wins (§7) | Delhi | Delhi | no: one event set both |

The only way a sales edit leads to a write is if it *loses* under §7. Then `value ≠ sf_value`, and we send the winner back as a correction. That is a deliberate correction, not a loop, and its echo stops it the same way as in the first table.

**Echo arriving after the 15 s backstop.** The backstop read (§7) is processed exactly as the echo would have been. It ends the in-flight row, sets `sf_value` and `sf_occurred_at` from the record's last-modified time, and sets `landed_at` once. The real echo arriving later:
- is deduped as a new `eventId` (§8 Layer 1), but then matches no in-flight row, so it is a late echo (§8 Layer 3);
- writes **no history row**, because echoes never do;
- can only move `sf_value` forward if its `occurredAt` is newer than `sf_occurred_at`. It is not. The 15 s count starts when Salesforce accepts our call (`sent`, §4), so the write has already landed when we read, and the record time we read is at or after the moment it landed;
- leaves `landed_at` alone, because it is already set;
- queues nothing, since `value` and `sf_value` are unchanged.

**Our call times out.** Salesforce never says it accepted the call, so the row never reaches `sent` and the 15 s above never starts. We do not know whether the write landed. Only a timeout, or a connection dropped after the request went out, is unknown. A refused connection or an error status Salesforce returned did not land, and is simply retried with backoff.
- For an unknown outcome, **the 15 s counts from when we sent**. Then we read the record once.
- **The read shows our value:** it landed. Process the read as a backstop read (above): the in-flight row ends, and `sf_value` and `landed_at` are set. Our value can only be there if the write landed before the read, so a late echo is still older than the record time we read and changes nothing.
- **The read does not show our value:** process the read as full-record input (§7) to update `sf_value`, end the in-flight row, and let the normal rules decide. If our value is still the winner, `value ≠ sf_value`, so it is **resent once** as a correction, through the staleness check (§4).
- **Then the original lands late anyway:** its echo matches the resend's in-flight row and confirms the same value. The resend's own echo then arrives as a late echo and changes nothing. If the original lands after a newer sales edit, its echo makes `sf_value` our old value, and the §7 correction puts the winner back. Both paths end.
- **Cost:** at most 1 read and 1 resend per timeout, both counted against the rate cap. An update with the same values is harmless to repeat. This rule is for updates only. A resent *create* could make a duplicate record in Salesforce, so creates need their own idempotency key (§6).
- **During an outage the read fails too.** The row stays in flight and the read is retried with backoff, then done first when Salesforce comes back. That is one read per record with an unknown call, not one per backlog row, because only one call per record can be in flight.

**One extra check, which covers the backstop and any other race:** when the worker claims a correction row, it re-checks `value ≠ sf_value` in the same transaction as the staleness check (§4). If they already agree, for example because a late echo has just arrived, the correction is dropped without a call.

**Safety net (§7):** more than 3 corrections for one field in an hour stops corrections for that field and alerts. If an automation we don't know about makes a loop that the rules above miss, it is capped at 3 calls and reaches a person.

## 10. Six-hour Salesforce outage

### Backlog on disk

Worst case: the portal runs at peak (8/s) for the full 6 hours, and repeat edits to the same record are not merged.

```
8 edits/s × 21,600 s = 172,800 pending calls (stored in Postgres)
```

Typical case: the portal runs at its daily average. From A1, 100,000 edits/day × 40% from the portal = 40,000 portal edits over a 10-hour business day.

```
40,000 ÷ 36,000 s ≈ 1.1 edits/s
1.1 × 21,600 = 23,760 pending calls
```

This is still derived from A1, not measured. An outage that runs partly overnight would leave a smaller backlog.

**What is on disk:** the `outbox` rows (`pending`, `sending`, `sent`), the `inbound_events` not yet applied, and `sync_state`. All of it is in Postgres, so a restart of our own processes during the outage loses nothing. The restart rules are in §4.

### Drain time

New portal edits keep arriving during the drain at the same rate as in that case, so the backlog only gets the spare capacity.

```
worst case:  spare = 80 − 8   = 72 calls/s    172,800 ÷ 72   = 2,400 s = 40 min
typical:     spare = 80 − 1.1 = 78.9 calls/s   23,760 ÷ 78.9 ≈   301 s ≈  5 min
at full cap: 172,800 ÷ (100 − 8) = 172,800 ÷ 92 ≈ 1,878 s ≈ 31 min   (not used: gives up the headroom)
```

Both figures ignore the merge rule (§4) and the staleness check (§4). Each of those can only make the backlog smaller.

How the worst case depends on the portal's peak rate:

| Portal peak | Backlog after 6 h | Spare rate (80 − peak) | Drain time |
|---|---|---|---|
| 4/s | 86,400 | 76/s | 1,137 s ≈ 19 min |
| 8/s | 172,800 | 72/s | 2,400 s = 40 min |
| 20/s | 432,000 | 60/s | 7,200 s = 2 h |
| 40/s | 864,000 | 40/s | 21,600 s = 6 h |
| ≥ 80/s | — | ≤ 0 | never drains |

### Salesforce changes we missed

During the outage, 12/s × 21,600 s = 259,200 Salesforce edits produced no webhook.

- With A7 as assumed (values returned, 2,000 per page): 259,200 ÷ 2,000 ≈ 130 calls, or about 152 with the 1 h margin (below). At 72/s that takes about 2 s. This is an upper bound, because many edits hit the same records.
- With IDs only: 259,200 ÷ 72 = 3,600 s = 60 min of extra reads.
- With no such query: a full re-read takes about 19 h (see A7).

### Detecting the outage, and choosing T

**Stored state.** A `sync_state` row per object type holds:

| Column | Clock | Meaning |
|---|---|---|
| `reconciled_through` | Salesforce | Every Salesforce change before this time is in Postgres |
| `sf_down_since` | Ours | When the sender's circuit opened. Empty while Salesforce is up |
| `sf_up_since` | Ours | When the last outage ended. Used for the §11 outbound-lag exclusion |

**Outage start.** The sender opens its circuit when **every call fails for 30 s** (refused connections, 5xx, or timeouts; not 4xx or 429). `sf_down_since` is the time of the first of those failures. The sender stops making calls; rows stay queued.

**Outage end.** While the circuit is open, the sender makes **one probe read every 30 s**. The first success sets `sf_up_since` and clears `sf_down_since`. Then come the reconcile and then the drain, in that order (below).

**T does not come from `sf_down_since`.** Webhooks can stop before API calls start failing: Salesforce's outbound delivery can fail on its own, our secret can be wrong (§11), or the network can break in one direction only. An outage we detect at 10:30 may have cost us webhooks from 10:05. So T comes from a watermark that only a successful read can move:

```
T = reconciled_through − 1 h
```

- **`reconciled_through` is moved only by a completed reconcile run,** never by webhooks. It is set to Salesforce's time when that run's query *started* (from the response `Date` header), minus ε. A change made during the run is caught by the next run, or by its webhook.
- **The 1 h margin** covers changes that commit in Salesforce slightly after their `LastModifiedDate`, and the 1-second resolution of `Date`. Overlap is cheap: the full-record filter (§7) turns already-known fields into no-ops, so extra pages cost only calls.
- **The reconcile also runs every 15 minutes**, outage or not. A silent webhook stop is then caught within about 15 minutes, whatever its cause and whether or not we detected it. That includes the wrong-secret case (§11), which becomes delayed rather than lost.
- **A periodic run reads only changes older than 2 minutes:** `LastModifiedDate` in `[T, start − 2 min)`, and `reconciled_through` is set to `start − 2 min − ε`. Without that lag, a sales edit made just before a run would usually be read by the reconcile before its webhook arrived. The reconcile would record it with the record's last modifier as actor (§7), and the webhook would then add a second history row for the same edit. At peak that would happen on every run. With the lag, the webhook has normally been applied already, so the reconcile sees the field equal to `sf_value` and does nothing.
- **The post-outage run reads everything, up to now,** with no 2-minute lag. Webhooks from the outage may never come. Our backlog drains straight after this run (see "Order" below), so a sales edit from the outage's last 2 minutes that the run skipped would be overwritten by the drain in Salesforce, and the next run would see only our value: a silent loss. The duplicate risk this reopens is bounded to the few minutes around recovery, and the rule below covers it.
- **A webhook arriving after the reconcile has already recorded its edit** (a webhook delayed past 2 minutes, or the post-outage run) is matched instead of recorded twice. The match is: same record and field, same value, and the reconcile row is the latest Salesforce row for that field. Then no new history row is written. The reconcile row gets the webhook's `eventId` and actor in two fill-once columns (`confirmed_event_id`, `confirmed_actor`, §4), so the history ends up with the right person, exactly once. Matches are counted. A high count means webhooks are routinely later than 2 minutes, and the lag should grow.
- Reconcile results enter `inbound_events` as full-record events (source `reconcile`), so they go through the same apply path and rules as webhooks (§5, §7).

**Cost (A7 as assumed, 2,000 records per page):**

```
periodic run, peak:   window 15 min + 1 h = 75 min × 12 edits/s = 54,000 changes  (the 2 min lag shifts the window, not its size)
                      54,000 ÷ 2,000 = 27 calls per run (upper bound)
                      27 × 96 runs/day ≈ 2,600 calls/day ≈ 0.5% of A11's 500,000
after a 6 h outage:   (6 h + 1 h) × 12/s = 302,400 changes ÷ 2,000 ≈ 152 calls
```

**Order:** read Salesforce's changes before sending our backlog. Reading them first is not enough on its own: it only puts the newer sales values into Postgres. The queue would still send the portal value it was holding. The staleness check in §4 is what stops that: before each call, every queued field is compared with the current value, and superseded fields are dropped. The reconcile gives the check something to compare against, and the check enforces it.

### Fast lane for new edits (depends on A10)

Under A10, an edit made during catch-up must reach Salesforce within 30 s. Behind a first-in-first-out backlog it would wait up to 40 minutes. The fast lane sends new edits ahead of the backlog.

**Drain time is unchanged.** Changing the order does not change the total work or the rate. In both cases we send 172,800 + 8t calls in t seconds at 80/s:

```
80t = 172,800 + 8t  →  t = 172,800 ÷ 72 = 2,400 s = 40 min
```

The only difference is who waits:
- With first-in-first-out, the backlog is sent first: 172,800 ÷ 80 = 2,160 s. In that time new edits pile up to 8 × 2,160 = 17,280, and those take another 17,280 ÷ 72 = 240 s. Total: 2,400 s. A new edit waits up to about 36–40 min.
- With the fast lane, a new edit waits seconds and the backlog finishes at the same 2,400 s.

**What it does cost:**

| Cost | Size | Mitigation |
|---|---|---|
| Stale overwrite: a new edit to record R goes out, then R's older backlog entry overwrites it | Correctness bug, no time cost | Handled by the `outbox` merge rule (§4): one `pending` row per record, merged field by field, so there is no older entry left behind to land later. This also saves calls. |
| New edit sent before Salesforce's missed changes are read (see "Order" above) | With A7 values: fast lane opens after the ~2 s reconcile, **+2 s** | With A7 IDs only: read R from Salesforce before writing it. That is 2 calls per new edit, so 16/s. The backlog gets 64/s. 172,800 ÷ 64 = 2,700 s = 45 min, so **+5 min**. Including the 259,200 reads: 432,000 ÷ 64 = 6,750 s ≈ 112.5 min against 432,000 ÷ 72 = 6,000 s = 100 min, so **+12.5 min**. |
| A portal burst starves the backlog | None at 8/s | Cap the fast lane at 40/s, so the backlog always gets at least 40/s. Above that, new edits queue too and A10 is breached. That breach should raise an alert. |
| Code complexity | Two lanes, per-record merging, a "reconciled" flag | If the client says new edits may wait (A10), skip the fast lane. |

## 11. What we watch, and when we call someone

**Page** means the on-call engineer is called now. **Ticket** means someone looks at it on the next business day.

### The three numbers

**1. Outbound lag: the age of the oldest `pending` outbox row created while Salesforce was reachable.**
- **Page** if it is over **30 s for 5 minutes**.
- *Rows excluded:*
  - Rows blocked behind a permanently failed dependency (§6) would stay old forever and page forever. Those have their own alert (secondary list).
  - Rows created *during* an outage are the planned backlog (§10). A drain is expected to take up to 40 minutes, so counting them would page on every recovery. We count only rows created after Salesforce came back. That makes this the A10 check: new edits during a drain must still go out within 30 s. The drain has its own alert.
- *"Reachable"* means the sender has had a successful call in the last 60 s.
- It catches: a dead or stuck sender (including a failover that never completes, §2), a limiter set wrong, or a fast lane that is not working.

**2. Inbound lag: the age of the oldest unapplied event in `inbound_events`, measured from our `received_at`.**
- **Page** if it is over **30 s for 2 minutes**.
- **Ticket** at over 30 s for any length of time, because a large mass update (§5) can briefly cross 30 s without anything being broken.
- *Parked events (§7)* count. They decide within 15 s, so a parked event over 30 s means something is wrong.
- *An event that fails every time it is applied* stays the oldest and pages, which is what we want: one bad event must not hold back the record it belongs to unnoticed.
- *Limit:* this measures our delay only. Salesforce's own delivery delay before `received_at` is invisible to us. A large gap between `occurredAt` and `received_at` shows up under clock drift instead.

**3. Webhook acceptance: the share of webhooks answered 200.**
- **Page** if more than 5 webhooks get 401 within 1 minute, or if 401s exceed 1% of webhooks over 5 minutes. A wrong HMAC secret on our side makes *every* webhook fail. Salesforce then stops sending and nothing else on our side errors (§2, §5), so this is silent loss.
- **Also page** if no webhook has been accepted for 15 minutes during business hours. That catches total silence, whatever the cause.
- **Recovery:** fix the cause. The 15-minute reconcile (§10) reads Salesforce through the API, not through webhooks, so it has kept pulling changes in meanwhile. The failure makes us up to about 15 minutes stale; it does not lose changes.

Numbers 1 and 2 cover the 30 s target in each direction, and number 3 covers the inbound path going quiet. None of the three catches **Postgres and Salesforce quietly disagreeing**, so the first secondary alert below also pages.

### Secondary list

| Metric | Threshold | Action | Why |
|---|---|---|---|
| Fields where `value ≠ sf_value` with nothing queued or in flight (fields whose write failed permanently are excluded; they have their own ticket) | Any, for over 5 min | **Page** | The two sides disagree and nothing is going to fix it. This is silent divergence (§7) |
| Corrections cap hit (more than 3 per field per hour) | Any | **Page** in business hours | Unknown automation is fighting us. Corrections have stopped for that field (§7) |
| Daily API usage against the allowance (A11) | 50% / 80% | Ticket / **Page** | At 80% a reconcile could run out of calls |
| Drain progress after recovery | Projected drain over 60 min, or the backlog not shrinking for 10 min | **Page** | The design expects 40 min worst case (§10) |
| Permanently failed outbox rows (Salesforce 4xx) | Any | Ticket | Dependants are blocked (§6). The portal shows "not synced" |
| Clock offset from Salesforce's `Date` header | Over ε = 2 s for 10 min | Ticket | §7's ε comparison is no longer safe (A12) |
| Events dated more than 5 min in the future | Any | Ticket | Salesforce clock fault. We compare on `received_at` (§5) |
| 429 responses | Sustained for over 5 min | Ticket | The limiter is set wrong, or the allowance is shared with another integration (A4, A11) |
| Stale fields dropped at send (§4) | 10× the normal rate | Ticket | Many conflicts; check what the users are doing |
| Status values with no mapping (A26) | Any | Ticket | A Salesforce value is stored as is |
| Webhook 400s | Over 0.1% | Ticket | Salesforce changed the payload, and those events are lost (§5) |
| Lost echoes (backstop reads, §7) | Over 1% of writes | Ticket | A13 does not hold. It also costs API calls |
| No sender holding the lock | Over 30 s | Covered by number 1 | — |

## 12. Out of scope this weekend

**Set by the brief:** deletes, Salesforce login screens, a visual user interface, a second region, and a load test against real Salesforce.

**Left out by us:**
- **Duplicate detection across sides (A19).** The same customer or contact created in both systems at about the same time becomes two records on both sides. We record it as a known gap and an open question. Catching it needs a matching rule, a review queue and merges, and merges need deletes.

- **The initial load: linking the 5,000,000 existing records on day one (A24).** The design assumes every record already has a `portal_id` ↔ `sf_id` link and per-field state. Getting there is a one-off project. Outline:
  1. **Start intake first,** with apply paused. Webhooks arriving during the load are stored in `inbound_events` (§5), so nothing is lost while we copy.
  2. **Snapshot Salesforce** with the "changed since" query from the beginning of time: 5,000,000 ÷ 2,000 = 2,500 calls, about 35 s of API time at 72/s, and 0.5% of A11. Salesforce's bulk export would be gentler, but it is another API we have not assumed. Set `reconciled_through` to the snapshot's start, minus ε (§10).
  3. **Link:** if the portal's rows already hold the Salesforce `Id`, link them directly. Otherwise match contacts by email and customers by name. Anything unmatched or ambiguous goes to a person, never to an automatic merge (A19).
  4. **Seed state:** `sf_value` and `sf_occurred_at` come from the snapshot. Where the portal and Salesforce disagree on day one, the client decides which side wins (A24). Each field gets one baseline history row: source `initial_load`, with the actor and time of Salesforce's last modification.
  5. **Resume apply.** The queued webhooks overlap the snapshot, and §7 and §8 handle that, because `sf_occurred_at` comes from the snapshot.
  6. **Open portal edits and start the sender.**
  - *Size:* about 5,000,000 × 4 fields ≈ 20,000,000 baseline history rows.
- **History retention.** `field_history` grows forever: about 100,000 edits/day ≈ 36,500,000 rows a year, on top of the baseline. We would partition it by month. How long to keep it is the client's call, and so is erasure on request, which needs deletes.
- **The batch endpoint (A5).** It is not used. If it exists, it is the first optimisation: the drain would drop from 40 minutes to seconds.
- **Field ownership (A14).** It is designed as an alternative tie rule, not built.
- **The fast lane (§10)** is designed, but built only if the client confirms A10.
- **New Salesforce fields.** Fields outside the brief's list are dropped at intake (§5). Adding a field means a code change and a backfill.
- **Portal screens** for rejected fields and "not synced" records. The API returns everything they need (§2), and the brief excludes a UI.
- **Operational tooling:** secret rotation, replaying failed rows, a dashboard. The alerts are defined (§11); the tools are not.
