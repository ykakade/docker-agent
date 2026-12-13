---
name: triage-prs
description: Triage open pull requests on docker/docker-agent — apply area/* and kind/* labels, move non-draft PRs to draft with status labels and comments for confirmed merge conflicts or invalid/unverified commit signatures (and clear those flags once resolved), investigate failed required ci/gate checks with open flaky-test correlation and PR comments, and evaluate draft PRs pushed after changes-requested reviews for gentle per-review-cycle reminders (requiring verified authoritative head-transition event evidence, durable fencing, and verified triage identity; abstaining on standard GitHub). Defaults to PRs updated within 1h or runs a full sweep over all open PRs when requested.
---

# Triage Pull Requests

Triage open pull requests on the `docker/docker-agent` repository:

- Classify PRs with `area/*` and `kind/*` labels using the existing repository taxonomy.
- Move non-draft PRs to draft, apply status labels, and (when both verified durable
  pending-create fencing and a verified stable cross-run trusted prior triage author
  set are available) comment when confirmed merge conflicts or invalid/unverified
  commit signatures are present; clear those status labels once resolved when both a
  positively verified dedicated non-human triage identity and verified durable fencing
  are available (otherwise fail closed and report).
- Investigate failed required `ci / gate` checks for the current PR head, correlate
  exact failing tests against open `flaky-test` issues, and report evidence-linked CI
  findings (posting a PR comment when both verified durable pending-create fencing and
  a verified stable cross-run trusted prior triage author set are available;
  same-attempt CI comment in-place edits are **report-only** on standard GitHub
  because GitHub lacks API-enforced conditional comment updates and verifiable
  all-editor exclusivity through transmission — never duplicating the comment).
- Evaluate draft PRs where a contributor pushed updates after a changes-requested
  review and may have forgotten to mark the PR ready for review (posting a gentle
  per-review-cycle reminder only when genuinely authoritative, sufficiently fresh,
  complete head-transition event evidence proves current terminal push timing across
  all relevant head transitions and the current review cycle, **and** both verified
  durable pending-create fencing and a verified stable cross-run trusted prior triage
  author set are available; reporting proven-eligible PRs when only fencing or the
  trusted author set is unavailable; and **abstaining on standard GitHub** because
  standard GitHub APIs cannot prove current terminal push timing or rule out newer
  same-SHA pushes or head deletion/restoration transitions).

This skill is **agent-agnostic** — use whatever GitHub access you have (CLI, REST,
GraphQL, or an MCP server). Four invariants hold regardless of transport:

1. **Single-writer serialization, durable fencing, verified identity, and fail-closed
   writes.** All mutating runs serialize through one shared single-writer path.
   GitHub's PR mutation APIs lack server-side idempotency keys and compare-and-swap
   (CAS), so any timed-out or dropped request can settle late after a run exits:
   - **Operations requiring verified durable cross-invocation fencing:** non-idempotent
     PR comment creations (Rules 2, 4, 6, 7), state-reversing automated blocker label
     removals (Rules 3 & 5), and any non-CAS comment edits (Rule 6 — which remain
     **report-only** on standard GitHub unless API-enforced conditional update or
     verified exclusive control over all possible editors through transmission can be
     established).
   - **Serialized additive label adds (Rules 1, 2, 4) and draft conversions (Rules 2,
     4):** because these converge idempotently toward the target state without
     creating duplicate objects, they are permitted under shared single-writer
     serialization in **explicitly configured stateless mode** (and in durable-fenced
     mode when no blocking active blocker fence exists, subject to pre-write
     revalidation and Rules 2 & 4 guards). They are **not** server-side CAS and
     return no request-specific transition proof: definitive successes prove only the
     settled end-state (never a proven new transition), and an ambiguous or timed-out
     call is never retried in-run and can still settle late against a concurrent
     external change (such as a maintainer removing the label or marking the PR ready
     for review) with no cross-invocation fence tracking it.
   - **Independent operation-specific identity and capability checks** (evaluated
     after run-wide startup checks verify serialization and deployment fencing mode):
     PR comment creation (Rules 2, 4, 6, 7) requires both verified durable
     pending-create fencing and a verified stable cross-run trusted prior triage
     author identity set (`trusted_triage_authors`) containing the current
     authenticated actor (an unverified `trusted_triage_authors` set also tightens
     Rules 2 & 4 draft guards in both explicit stateless and durable-fenced modes),
     Rule 7 reminders additionally require genuinely authoritative, sufficiently fresh,
     complete head-transition event evidence across all relevant head transitions and
     the current review cycle (absent on standard GitHub, so Rule 7 abstains on
     standard GitHub), and automated blocker clearance (Rules 3 & 5) independently
     requires both verified durable fencing and a positively verified dedicated
     non-human triage identity (clearance performs zero comment reads or edits and
     does not require `trusted_triage_authors`).
   Whenever required verification or fencing cannot be established, disable the unsafe
   write and report instead — never invent unavailable infrastructure and never
   silently downgrade durable-fenced runs to stateless mode. See
   [Execution modes and capability matrix](#3-execution-modes-and-capability-matrix)
   and [Durable cross-invocation fencing](#4-durable-cross-invocation-fencing).
2. **Safe, minimal writes.** Decide everything in memory before mutating. Never
   replace a PR's entire label list; use incremental add/remove operations only. If a
   PR needs no change, make zero write calls.
3. **Complete pagination and abstention on unknowns.** Paginate every list that affects
   a decision (PRs, commits, files, comments, reviews, timeline events, jobs, open
   `flaky-test` issues). When required data is unavailable, truncated, or `UNKNOWN`,
   abstain on the dependent rule rather than guessing.
4. **Epistemic discipline.** Link concrete evidence. Never present a `flaky-test`
   issue match as proof that a PR is unaffected, never claim an unmatched CI failure
   was caused by the PR, and never imply CI is green when it is not.

## Scope and invocation

Process **open** pull requests (including author-created **drafts**) in
`docker/docker-agent`. Always skip closed and merged PRs.

Choose the candidate set from the caller's request:

- **Default (time-windowed):** open PRs whose live `updatedAt` is within the past
  **1 hour** (`1h`). If the caller specifies another duration (for example `4h`,
  `24h`, or `7d`), use that updated-within window instead.
- **Explicit full sweep:** when the caller explicitly asks for **all open PRs** (e.g.
  "all open PRs", "full sweep", "no timeframe limit"), paginate and process every open
  PR regardless of `updatedAt`.

> ⚠️ **Never trust GitHub's search index for decisions.** `is:pr label:…` search
> filters (and the `search/issues` API behind them) can be **stale**: they may return
> PRs that no longer carry a label or miss PRs that do. List open PRs directly
> (sorted by `updated` descending so time-windowed runs can stop once `updatedAt`
> falls outside the cutoff) and always inspect each PR's **live, per-item** fields
> before deciding any mutation.

## Data collection and API hygiene

### 1. Live reads and mandatory pagination

Read live per-PR state before making any decision. **Paginate every dependent
collection** (`pageInfo { hasNextPage endCursor }` in GraphQL or `Link` headers with
`per_page=100` in REST) — never assume a single page of 100 items is complete:

- **Core PR fields:** `number`, `state` (`OPEN` / `CLOSED` / `MERGED`), `updatedAt`,
  `title`, `body`, `isDraft`, `mergeable` (`MERGEABLE` / `CONFLICTING` / `UNKNOWN`),
  `headRefOid`, `headRefName`, `headRepository` (`owner/name`), and live `labels`
  (paginated if >100).
- **Classification inputs (only needed if missing `area/*` or `kind/*`):**
  `closingIssuesReferences` (including each linked issue's native **issue type**) and
  paginated changed `files` paths.
- **Commit signature data (paginated across all commits):** GraphQL
  `commits(first: 100, after: $cursor) { nodes { commit { oid signature { isValid state } } } pageInfo { hasNextPage endCursor } }`.
  Prefer GraphQL over REST `/pulls/{n}/commits` because REST caps responses at 250
  commits. If you must use REST and a PR has 250 or more commits (so the response may
  be truncated), treat commit data as incomplete and **abstain** on Rules 4, 5, and 7.
- **Unified PR timeline, comments, reviews, and head-transition events (paginated
  when relevant):** prefer the unified paginated PR timeline — GraphQL `timelineItems`
  (`ISSUE_COMMENT`, `LABELED_EVENT`, `UNLABELED_EVENT`, `CONVERT_TO_DRAFT_EVENT`,
  `READY_FOR_REVIEW_EVENT`, `HEAD_REF_FORCE_PUSHED_EVENT`, `HEAD_REF_DELETED_EVENT`,
  `HEAD_REF_RESTORED_EVENT`) or REST
  `GET /repos/{owner}/{repo}/issues/{n}/timeline` — including `id` / `node_id`,
  `actor` / `author`, `label`, `performed_via_github_app` (REST), `createdAt` /
  `created_at`, and comment `body`, so comments and label/draft/head-ref events share
  one exact GitHub server-side order. Fetch live paginated `reviews` (`id`, `state`,
  `submittedAt`, `author`, `commit.oid`) for Rule 7 only when genuinely authoritative,
  sufficiently fresh, complete head-transition event evidence is available for the
  deployment. **Standard-GitHub Events API caveat:** GitHub's head-repository Events
  API (`GET /repos/{head_owner}/{head_repo}/events`) is delayed (eventually
  consistent) and capped at 300 repo-wide events / 90 days, while the PR timeline
  omits normal (non-force) push timestamps and carries no commit SHA on
  `HeadRefRestoredEvent`; **never** treat `GET /repos/{head_owner}/{head_repo}/events`
  (alone or paired with the PR timeline) as proving current terminal push timing or
  ruling out newer same-SHA pushes or head transitions for Rule 7. Fetch timeline data
  only for PRs where Rules 2, 4, or 7 apply, and abstain on Rule 7 on standard GitHub
  without inventing unavailable sources.
- **CI and flaky-test data (on demand):** only fetch workflow runs, attempt jobs,
  logs/artifacts, and the open `flaky-test` issue list if at least one in-scope PR
  has a non-passing or active `ci / gate` status (or needs CI state for Rule 7).
  Fetch open `flaky-test` issues **once per triage run** (paginated across all open
  issues with label `flaky-test`) and reuse them in memory across all PRs.

### 2. Shared single-writer serialization

GitHub's PR comment and label APIs have no atomic check-and-post primitive. Pre-write
revalidation narrows race windows against external PR activity, **but cannot prevent
duplicate comments when two triage invocations overlap** (for example, an ad-hoc full
sweep overlapping a scheduled run that is waiting on CI).

- **Require one shared single-writer path across all mutating invocations:** every
  mutating run targeting `docker/docker-agent` — scheduled time-windowed runs and
  ad-hoc full sweeps alike — must serialize through the same single-writer mechanism
  covering mutation planning, final pre-write revalidation, and all writes so no two
  mutating runs overlap in their check-and-write critical section.
- **Match the mechanism to the deployment (never invent unavailable locking
  infrastructure):**
  - *GitHub Actions / CI automation:* route both `schedule` and `workflow_dispatch`
    triggers through **one shared workflow** with a repository-scoped `concurrency`
    group (for example `group: triage-prs` with `cancel-in-progress: false`), and do
    not run uncoordinated mutating sweeps outside that workflow while it is enabled.
  - *Single-host scheduler / local invocations:* when every mutating run executes on
    the same host and no remote/CI workflow mutates the repo concurrently, serialize
    them with an OS-level atomic mutex (`flock` or atomic `mkdir` lock directory).
    Never assume a local lockfile protects against a second host or a GitHub Actions
    workflow.
  - *Multi-runner / custom orchestrator:* dispatch all mutating invocations (or the
    per-PR revalidate-and-write critical section) through one shared serialized
    worker/queue or an already-configured orchestrator lease. Do **not** invent
    ad-hoc GitHub lock issues, comments, labels, or branches, and do not assume
    non-existent GitHub API locks.
- **Critical section across CI waits:** with a run-level serializer (such as a GitHub
  Actions `concurrency` group), keep Rule 6's bounded wait short enough to avoid
  starving queued runs. If a critical-section mutex is released during a bounded Rule
  6 CI wait, **re-acquire it, perform a fresh verified fence read (when durable
  fencing is enabled or unverified), and re-read, re-plan, and revalidate live PR
  state** before executing any write or classifying any blocker as clearable for
  manual removal.
- **Fail closed if exclusivity cannot be established or is lost:**
  - *Run-wide startup infrastructure failure:* if exclusivity cannot be
    acquired/verified at startup (contended by another active run, lock error, or an
    uncoordinated mutating writer is active), keep the entire run read-only with
    **zero** GitHub writes.
  - *Mid-run loss:* if exclusivity is lost at any point **after startup infrastructure
    verification succeeds (including before any GitHub write)**, **halt all remaining
    GitHub writes immediately** and report the mid-run halt using
    [Write outcome classification](#5-write-outcome-classification) (never classifying
    any blocker as clearable for manual removal in any mode; report **Exclusivity /
    fence state unverified (not clearable)**).

### 3. Execution modes and capability matrix

Perform **two distinct checks at startup** (before any write) — never confuse
run-wide startup infrastructure failures with operation-specific identity or
capability gating, never invent unavailable infrastructure, and never enable an unsafe
write when its preconditions cannot be verified:

1. **Run-wide startup infrastructure checks** (shared single-writer exclusivity,
   deployment fencing mode, and — when durable fencing is enabled or fencing mode
   cannot be positively verified — qualifying ABA-free backend guarantees and an
   initial verified fence read): any failure here is a **run-wide startup
   infrastructure failure** that keeps the entire run strictly read-only with **zero**
   GitHub writes across Rules 1–7 (and never classifies any blocker as clearable for
   manual removal).
2. **Operation-specific startup identity and capability classification** (confirming
   whether conditional comment updates apply for Rule 6, confirming whether genuinely
   authoritative, sufficiently fresh, complete head-transition event evidence is
   available for Rule 7 — absent on standard GitHub REST/GraphQL APIs alone — and
   independently evaluating two orthogonal identity capabilities: (a) **comment-author
   trust** — positively resolving the authenticated actor and verifying a stable
   cross-run `trusted_triage_authors` set containing it — and (b) **dedicated
   clearance identity** — verifying whether the authenticated actor is a positively
   verified dedicated non-human triage identity): failing an operation-specific
   identity or capability check is **not** a run-wide startup infrastructure failure.
   It gates **only** the dependent operations in the matrix below:
   - Unverified/missing `trusted_triage_authors` (or an unresolvable/non-member actor)
     disables PR comment creation across Rules 2, 4, 6, and 7 and activates
     fail-closed draft guards in Rules 2 & 4, **without** suppressing otherwise
     permitted Rule 1, 2, or 4 additive label mutations, unguarded Rules 2 & 4 draft
     conversions, or — when the authenticated actor is a positively verified dedicated
     non-human triage identity in durable-fenced mode — Rules 3 & 5 automated blocker
     clearances (clearance does not use comments and does not require
     `trusted_triage_authors`).
   - Separately, an absent, shared, personal, or unproven dedicated non-human triage
     identity disables **only** Rules 3 & 5 automated blocker clearances (reporting
     **Clearable for manual removal** only when continuous serialization and a fresh
     verified fence read confirm no active blocker fences).

| Operation | Run-wide startup infrastructure failure (read-only) | Explicit stateless mode (serialized, no durable fence store) | Durable-fenced: unverified trusted author set + non-dedicated / unverified actor | Durable-fenced: verified trusted author set + non-dedicated / unverified actor | Durable-fenced: unverified trusted author set + verified dedicated non-human actor | Durable-fenced: verified trusted author set + verified dedicated non-human actor |
|---|---|---|---|---|---|---|
| **Rule 1** incremental `area/*` / `kind/*` / `status/needs-triage` label add | Disabled (0 writes) | **Enabled**† | **Enabled**† | **Enabled**† | **Enabled**† | **Enabled**† |
| **Rules 2 & 4** incremental status label add & draft conversion | Disabled (0 writes) | **Enabled**† *(draft guards fail closed if trusted author set unverified)* | **Enabled**† *(if no active blocker fence; draft guards fail closed)* | **Enabled**† *(if no active blocker fence)* | **Enabled**† *(if no active blocker fence; draft guards fail closed)* | **Enabled**† *(if no active blocker fence)* |
| **Rules 2 & 4** blocker comment creation | Disabled (0 writes) | **Report-only** (no durable fence) | **Report-only** (trusted author set unverified) | **Enabled** (fenced) | **Report-only** (trusted author set unverified) | **Enabled** (fenced) |
| **Rules 3 & 5** automated blocker label removal | Disabled (0 writes; not clearable) | **Report-only** (report clearable while serialized) | **Report-only** (report clearable after fresh verified fence read while serialized) | **Report-only** (report clearable after fresh verified fence read while serialized) | **Enabled** (fenced, 0 comment edits) | **Enabled** (fenced, 0 comment edits) |
| **Rule 6** initial / rerun CI findings comment creation | Disabled (0 writes) | **Report-only** (no durable fence) | **Report-only** (trusted author set unverified) | **Enabled** (fenced) | **Report-only** (trusted author set unverified) | **Enabled** (fenced) |
| **Rule 6** same-attempt CI comment in-place edit | Disabled (0 writes) | **Report-only** (disabled on standard GitHub\*) | **Report-only** (disabled on standard GitHub\*) | **Report-only** (disabled on standard GitHub\*) | **Report-only** (disabled on standard GitHub\*) | **Report-only** (disabled on standard GitHub\*) |
| **Rule 7** draft ready-for-review reminder creation | Disabled (0 writes) | **Abstain on standard GitHub‡** *(report-only only if authoritative push timing proven; no durable fence)* | **Abstain on standard GitHub‡** *(report-only only if authoritative push timing proven; trusted author set unverified)* | **Abstain on standard GitHub‡** *(enabled, fenced only with verified authoritative push-timing evidence‡)* | **Abstain on standard GitHub‡** *(report-only only if authoritative push timing proven; trusted author set unverified)* | **Abstain on standard GitHub‡** *(enabled, fenced only with verified authoritative push-timing evidence‡)* |

\* **Same-attempt CI comment in-place edits are report-only on standard GitHub:**
GitHub's comment-update APIs lack API-enforced conditional updates (CAS) and repository
collaborators/maintainers can edit a bot's comment between pre-write inspection and
transmission. Enable in-place edits **only** if a deployment/API verifies an
**API-enforced conditional update** or **actual exclusive control over all possible
editors through transmission** (not merely bot identity, pre-write `lastEditedAt`/
`editor` checks, or a triage-side fence — plus durable pending-edit fencing if
non-CAS); otherwise fail closed to report-only without duplicating the comment.

† **Additive label adds and draft conversions are idempotent convergence mutations,
not server-side CAS:** they are permitted under shared single-writer serialization in
explicit stateless mode (and in durable-fenced mode when no blocking active blocker
fence exists) because repeating them against an unchanged target does not create
duplicate objects. However, GitHub provides no server-side CAS or request-specific
transition proof: definitive successes prove only the settled end-state (Section 5,
category 2), and ambiguous or timed-out calls are never retried in-run and can still
settle late against a concurrent external change (such as a maintainer removing a
label or marking a PR ready for review) with no cross-invocation fence tracking them
(disclose under **Ambiguous / unconfirmed outcomes**).

‡ **Rule 7 draft ready-for-review reminders abstain on standard GitHub:** standard
GitHub REST and GraphQL APIs do not provide genuinely authoritative, sufficiently
fresh, complete event evidence proving current terminal push timing: GraphQL
`Commit.pushedDate` is `null`, `PullRequestCommit` and REST timeline `committed`
expose no push timestamp, PR timeline omits normal (non-force) pushes and carries no
commit SHA on `HeadRefRestoredEvent`, and `GET /repos/{head_owner}/{head_repo}/events`
is delayed (eventually consistent) and capped at 300 repo-wide events / 90 days — so
it **never proves** the absence of a newer same-SHA push, force-push, or head
deletion/restoration transition. Do **not** invent unavailable sources or
infrastructure and do **not** claim unproven PRs as eligible. Enable Rule 7 evaluation
(and fenced reminder posting when durable fencing and verified
`trusted_triage_authors` also hold) **only** if a deployment actually provides
genuinely authoritative, sufficiently fresh, complete event evidence covering all
relevant head transitions (normal pushes, force-pushes, head deletions, and head
restorations) and the current review cycle; otherwise **abstain from Rule 7
reminders** (0 writes; disclose the standard-GitHub restriction in the run report).

- **Explicitly configured stateless mode** applies **only** when a deployment is
  explicitly configured without durable fencing and has no unreconciled durable fence
  store (for example, stateless GitHub Actions using workflow `concurrency` alone,
  where durable fencing has never been enabled or was explicitly decommissioned by an
  operator). Because GitHub provides no server-side idempotency key for comment
  creation and no CAS for label removals or comment edits, stateless runs **disable**
  all PR comment creations, all same-attempt CI comment edits, and all automated
  blocker clearances, surfacing those notes/findings/candidates in the run report
  instead. Only serialized additive label mutations (Rules 1, 2, 4) and draft
  conversions (Rules 2, 4) run in explicit stateless mode under single-writer
  exclusivity — subject to Rules 2 & 4 guards and the non-CAS end-state and
  late-settlement uncertainty noted above (†).
- **Durable-fenced mode** applies **only** when an operator has pre-configured a
  qualifying anti-rollback fence store coupled to the shared single-writer serializer.
  Two independent operation-specific identity checks govern writes in durable-fenced
  mode:
  - **PR comment creation (Rules 2, 4, 6, 7)** requires a **positively verified stable
    cross-run `trusted_triage_authors` set** containing the positively resolved
    current authenticated actor. If `trusted_triage_authors` is unverified or the
    current actor cannot be resolved or is outside it, PR comment creation fails
    closed to report-only (and Rules 2 & 4 draft guards fail closed), while permitted
    Rule 1, 2, and 4 additive label mutations, unguarded Rules 2 & 4 draft
    conversions, and — when a dedicated non-human triage identity is verified — Rules
    3 & 5 automated blocker clearances remain enabled under verified single-writer
    serialization and fence checks.
  - **Automated blocker clearance (Rules 3 & 5)** independently requires a
    **positively verified dedicated non-human triage identity** (and does **not**
    require `trusted_triage_authors`, because clearance performs zero comment reads or
    edits). When a dedicated non-human triage identity is unavailable or unproven,
    automated clearance fails closed to report-only (reporting **Clearable for manual
    removal** only when continuous single-writer exclusivity and a fresh verified
    fence read confirm no active blocker fences).
- **Never silently downgrade:** if durable fencing is configured or fencing mode
  cannot be positively verified, any backend/verification failure is a run-wide
  infrastructure failure that keeps the run read-only (startup) or halts all
  remaining writes immediately (mid-run).

### 4. Durable cross-invocation fencing

Single-writer serialization prevents overlapping runs, but GitHub's PR comment
creation, comment edit, and label removal APIs have no server-side idempotency key or
CAS: if a request times out, drops, or returns `5xx`, it may still settle late on
GitHub after the run exits and cause duplicate comments, clobbered edits, or stale
label removals on later runs.

#### Qualifying pre-configured backends

Enable durable-fenced mode **only** when an operator has pre-configured one of two
qualifying backends — **never assume either exists**, and never accept
non-linearizable replicas, ephemeral runner storage, GitHub Actions caches, invisible
GitHub comment markers, or a standalone local file/database where backup/snapshot
restore, rollback, or unflushed write loss cannot be ruled out:

1. **Linearizable anti-rollback store:** an already-configured linearizable or
   consensus-backed store whose infrastructure natively rules out rollback, stale
   reads, and lost commits, and whose conditional writes check and advance a
   **non-reusable version/generation/nonce** on **every** transition (both persists
   and clears — or an equivalent verified ABA-free linearizable precondition).
2. **Atomic snapshot-consistent store + qualifying independent durable witness:** an
   already-configured durable store supporting single-transaction atomic snapshot
   reads and conditional writes, paired with an **independent durable witness**
   outside the store's rollback/backup/VM/storage domain providing **authoritative
   linearizable witness reads** and **rollback-safe conditional/CAS witness updates**
   (or an equivalent verified ABA-free linearizable anti-rollback guarantee). To
   **prevent ABA on repeated fence state** (such as `empty → {F} → empty`), **every**
   committed store snapshot — baseline and every transition, **including clears** —
   must atomically bind `store_id` and the complete fence state to a **fresh,
   non-reusable generation/nonce** (e.g., high-entropy cryptographic random
   nonce/UUID or hash-chained nonce, optionally paired with a cryptographic content
   digest over `store_id`, that nonce, and canonical fence state). **Never rely on** a
   bare revision counter, matching `store_id`/epoch alone, a content-only digest
   without a fresh nonce, non-linearizable/stale witness reads, rollbackable
   witnesses, or unconditional witness overwrites.

Absent these verified ABA-free guarantees, durable fencing does **not** qualify — fail
closed to read-only.

#### Fence keys and blocking scope

| Operation | Fence key (exact lookup key) | Blocking scope while active |
|---|---|---|
| Blocker clearance removal (Rules 3 & 5) | `(pr, remove-label, blocker)` | Active **across all heads**; blocks all Rules 2–5 writes for `(pr, blocker)` and skips Rule 7; never clearable for manual removal. |
| Blocker comment creation (Rules 2 & 4) | `(pr, create-comment, blocker)` *(combined Rules 2+4 comment atomically persists & clears both keys in one verified fence write)* | Active **across all heads**; blocks all Rules 2–5 writes for `(pr, blocker)` and skips Rule 7; never clearable for manual removal. |
| CI findings comment creation (Rule 6) | `(pr, create-comment, ci-failure, head_sha)` *(stores `run_id`/`run_attempt` as metadata)* | Blocks Rule 6 comment creates for `(pr, head_sha)`. *(Same-attempt CI comment edits are report-only on standard GitHub; if a non-standard deployment ever enables non-CAS in-place edits under verified all-editor exclusivity, fence `(pr, edit-comment, comment_id)` and block both edits on that `comment_id` and creates on `(pr, head_sha)`.)* |
| Draft reminder comment creation (Rule 7) | `(pr, create-comment, draft-ready-reminder)` *(stores `review_id` as metadata)* | Active across review cycles on that PR; blocks Rule 7 reminder creates for that PR. |

Diagnostic metadata (`head_sha`, `run_id`, `run_attempt`, `review_id`, timestamp) may
be stored inside a fence entry, but key lookup and blocking strictly follow the table
above.

#### Canonical fence operations (always under the shared single-writer serializer)

- **Verified fence read:** read store identity (`store_id`), complete fence entries,
  and the snapshot's non-reusable generation/nonce (plus canonical state to verify
  any bound digest) from one consistent snapshot — either one linearizable store
  read, or one atomic snapshot-consistent store transaction checked for **exact
  equality** of the full attestation (including the non-reusable generation/nonce)
  against an **authoritative linearizable read** of the independent witness. Never
  split freshness verification and fence lookup across separate unbound reads.
- **Verified fence write (persist or clear):** immediately after a fresh verified
  fence read capturing prior verified snapshot `S_prev` (including attestation/nonce
  `N_prev`), update **only** the targeted key(s) (**preserving all unchanged
  out-of-scope keys**) and bind a **fresh, non-reusable generation/nonce `N_next`**
  on **every** transition (**both persists and clears**):
  - on a linearizable store: one linearizable conditional write conditioned on
    `N_prev` advancing to `N_next`; or
  - on a witness-verified store: (1) atomically commit updated fence state + `N_next`
    (and any recomputed bound digest) conditioned on the store still holding the prior
    attestation including `N_prev`, then (2) durably advance the independent witness
    to exact equality with that new attestation (including `N_next`) via a
    rollback-safe conditional/CAS update conditioned on `N_prev`.
- **Persist-before-transmit protocol:**
  1. **Pre-persist revalidation & verified fence persist (no existing blocking
     fence):** immediately before persisting, confirm continuous single-writer
     exclusivity, perform a fresh verified fence read capturing the complete
     pre-persist snapshot `S_prev` (at attestation/nonce `N_prev`) and confirming
     **no existing blocking active fence in scope** (neither this mutation's key(s)
     nor any other blocking fence in scope), and revalidate live PR state and
     predicates. Then complete the verified fence write persisting **only** this
     mutation's key(s) with a fresh non-reusable generation/nonce `N_persist`
     (conditioned on `N_prev`, **preserving all unchanged out-of-scope keys** from
     `S_prev`) **before** transmitting the fenced GitHub mutation. This defines the
     **exact expected post-persist snapshot `S_expected`**: exact `store_id`, exact
     attestation/nonce `N_persist`, this mutation's exact just-persisted key(s) and
     entries, **zero unexpected in-scope fences**, and **all out-of-scope keys
     unchanged from `S_prev`**. If the pre-persist verified fence read finds an
     existing blocking fence in scope, abstain without persisting or transmitting
     (**Untransmitted / skipped mutations** + **Pending operator reconciliation**).
     If reading or persisting the fence fails or is ambiguous, do **not** transmit,
     **halt all remaining GitHub writes immediately**, classify the planned mutation
     under **Untransmitted / skipped mutations** (pre-write fence-persist failed),
     and list the target under **Pending operator reconciliation**.
  2. **Post-persist, immediately-before-transmit revalidation (exact expected
     snapshot check):** immediately after persisting (`N_persist`) and **before**
     initiating transmission of the fenced GitHub mutation, re-verify continuous
     single-writer exclusivity, perform a fresh **post-persist verified fence read**
     comparing the **complete post-persist fence snapshot** against `S_expected`,
     and re-read live PR state (`state == OPEN`, `headRefOid`) and the mutation's
     exact live non-fence predicates (`labels`, `isDraft`, `mergeable`, `title`,
     complete paginated commit signatures, timeline, comments, reviews, authoritative
     sufficiently fresh complete head-transition event evidence and settling window,
     and CI run/attempt state, as applicable):
     - **Halt path (any exclusivity, read, or snapshot mismatch):** if continuous
       single-writer exclusivity is lost (or cannot be positively verified), the
       post-persist verified fence read fails, or the complete post-persist snapshot
       differs from `S_expected` in **any** way — including any attestation/nonce
       mismatch with `N_persist`, missing or altered persisted key(s), **any
       unexpected in-scope fence**, or any altered/added/removed out-of-scope key —
       do **not** transmit and do **not** clear/release the fence; **halt all
       remaining GitHub writes immediately**, classify the planned mutation under
       **Untransmitted / skipped mutations**, and list the target/fence under
       **Pending operator reconciliation**.
     - **Safe verified fence release (allowed ONLY when exact `S_expected` is
       confirmed and a live non-fence predicate fails, changed, or is unverified):**
       if continuous single-writer exclusivity holds **and** the complete post-persist
       snapshot matches `S_expected` exactly (never treating this own verified
       `N_persist` fence as a blocking existing fence), and a **live non-fence
       predicate** changed, failed, or could not be verified (including `UNKNOWN`
       mergeability, a failed/incomplete post-persist live read, or one half of a
       combined Rules 2+4 blocker comment no longer applying — zero GitHub request
       initiated): do **not** transmit, classify the planned mutation strictly under
       **Untransmitted / skipped mutations**, and execute a **safe verified fence
       release** — while continuously holding single-writer exclusivity, confirm via
       a fresh verified fence read that the complete snapshot still equals
       `S_expected` (at `N_persist`), and clear **only** this mutation's
       just-persisted key(s) via a **verified fence write** conditioned on
       `N_persist` advancing to a fresh non-reusable `N_next` (**preserving all
       unchanged out-of-scope keys**). If exclusivity cannot be verified, the
       snapshot mismatches `S_expected`, or the verified fence release fails or is
       ambiguous, do **not** force-clear; **halt all remaining GitHub writes
       immediately** and list the un-cleared fence under **Pending operator
       reconciliation** (keeping the planned GitHub mutation strictly under
       **Untransmitted / skipped mutations**). Only after a clean verified fence
       release may a recomputed narrower mutation (such as a standalone blocker
       comment) start a fresh Step 1–5 cycle.
  3. **Transmit:** only when Step 2 confirms continuous single-writer exclusivity,
     complete snapshot equality with `S_expected`, and all live non-fence predicates
     still hold, transmit the single fenced GitHub mutation. Once transmission is
     initiated, never use Step 2's pre-transmit skip release path.
  4. **Release (clear) the fence on definitive post-transmit settlement:** definitive
     GitHub settlement alone does **not** authorize clearing the fence. While
     continuously holding single-writer exclusivity, confirm via a fresh verified
     fence read that the complete snapshot still equals `S_expected` (at `N_persist`),
     and only then clear **only** this mutation's persisted key(s) via a verified
     fence write binding a fresh `N_next` (conditioned on `N_persist`, **preserving
     all unchanged out-of-scope keys**) — specifically on a **confirmed attributable
     mutation**, a **settled idempotent / unverified-effect write** (such as GraphQL
     `removeLabelsFromLabelable` returning non-null
     `data.removeLabelsFromLabelable` without `errors`), or a **transmitted refusal /
     confirmed already-absent no-op** (see
     [Write outcome classification](#5-write-outcome-classification)). If exclusivity
     is lost (or cannot be positively verified), the fresh verified fence read fails,
     the complete snapshot mismatches `S_expected`, or clearing fails or is
     ambiguous, do **not** force-clear; **halt all remaining GitHub writes
     immediately** and list the un-cleared fence under **Pending operator
     reconciliation** while preserving the GitHub call's actual settled outcome
     classification.
  5. **Retain the fence on any ambiguous outcome** (timeout, network drop, `5xx`,
     transient/internal/partial-data GraphQL error, abnormal null/incomplete payload,
     or crash/interruption after transmission): **never retry** within the same run,
     keep the fence active across future invocations until operator reconciliation
     clears it, and report the call strictly under **Ambiguous / unconfirmed
     outcomes** + **Pending operator reconciliation**.

#### Startup vs. mid-run fail-closed continuity and operator decommissioning

- **Run-wide startup infrastructure failure** (missing exclusivity, unverified fencing
  mode, absent/unverifiable ABA-free backend guarantees, or failed initial verified
  fence read — missing store, unverified empty replacement, attestation/nonce
  mismatch, unreachable witness, split read, I/O, corruption, or DB error): keep the
  entire run strictly read-only with **zero** GitHub writes across Rules 1–7.
  *(Operation-specific identity/capability gating — such as unverified
  `trusted_triage_authors`, an unresolvable/non-member actor, or a non-dedicated
  identity — is governed by
  [Execution modes and capability matrix](#3-execution-modes-and-capability-matrix)
  and disables only dependent operations rather than forcing a run-wide read-only
  abort.)*
- **Mid-run infrastructure failure** (exclusivity loss, or any subsequent verified
  fence read or write failure occurring **after startup infrastructure verification
  succeeds, including before any GitHub write**): **halt all remaining GitHub writes
  immediately**, make zero further writes, and report the mid-run halt using
  [Write outcome classification](#5-write-outcome-classification).
- In **both** startup and mid-run failures: never auto-initialize a missing store
  path, never accept an unverified empty replacement store, never silently downgrade
  to stateless mode, and never classify any blocker as **clearable for manual
  removal** (report **Pending operator reconciliation** on fence/infrastructure
  failure, or **Exclusivity / fence state unverified (not clearable)** on missing or
  lost exclusivity in any mode).
- **Operator migration or decommissioning:** replacing a fence store or transitioning
  back to explicit stateless mode is permitted **only** after an operator pauses and
  drains the shared single-writer serializer, reconciles and clears every active fence
  (or durably migrates all active fences to the new verified store with a fresh
  non-reusable generation/nonce and witness baseline), and explicitly updates the
  deployment configuration.

### 5. Write outcome classification

Classify every planned and attempted GitHub mutation into **five strictly separate,
mutually exclusive categories** throughout execution and in the final
[Report](#report):

1. **Confirmed attributable mutations:** transmitted GitHub mutations whose API
   response itself proves a new state transition performed by this request (explicitly
   report `none` if none completed; for fenced mutations, definitive settlement does
   **not** by itself authorize clearing the fence — attempt post-transmit release
   only per [Section 4 Step 4](#4-durable-cross-invocation-fencing) after confirming
   continuous exclusivity and exact `S_expected` via a fresh verified fence read,
   halting remaining writes and listing the un-cleared fence under **Pending operator
   reconciliation** while preserving this confirmed GitHub outcome on lost
   exclusivity, read failure, snapshot mismatch, or failed/ambiguous clear):
   - Comment creation: REST `POST` `201` or GraphQL `addComment` data success without
     `errors` returning the newly created comment ID/node (each successful create
     produces a distinct comment object).
   - Targeted label removal: REST
     `DELETE /repos/{owner}/{repo}/issues/{n}/labels/{name}` returning `200`/`204`
     (since GitHub REST returns `404` when already absent).
   - *(If a non-standard deployment ever enables same-attempt CI comment edits under
     verified API-enforced conditional update or verified exclusive control over all
     possible editors through transmission: a definitive API response confirming the
     updated version/body.)*
2. **Settled idempotent / unverified-effect writes:** transmitted GitHub mutations
   that returned definitive API success confirming the settled end-state, **without**
   request-specific proof of whether *this* request caused a new transition versus an
   idempotent no-op (because another actor may have concurrently made the same change
   between pre-write read and execution). For fenced mutations, definitive settlement
   does **not** by itself authorize clearing the fence — attempt post-transmit
   release only per [Section 4 Step 4](#4-durable-cross-invocation-fencing)
   (requiring continuous single-writer exclusivity and a fresh verified fence read
   confirming exact `S_expected` before clearing; on lost exclusivity, read failure,
   snapshot mismatch, or failed/ambiguous clear, do **not** force-clear, **halt all
   remaining GitHub writes immediately**, and list the un-cleared fence under
   **Pending operator reconciliation** while preserving this settled GitHub outcome
   classification). These are **never** reported as proven new additions, proven new
   conversions, or **Cleared** blockers unless request-specific evidence exists:
   - *Settled additive label requests:* REST
     `POST /repos/{owner}/{repo}/issues/{n}/labels` (`2xx`) and GraphQL
     `addLabelsToLabelable` data success without `errors` confirming the requested
     label(s) are present in the returned label set (or via a paginated label read if
     the PR has >100 labels). Report as **settled additive label requests** (labels
     confirmed present), explicitly distinguishing them from proven new additions.
     (If a requested label is unexpectedly absent, treat as ambiguous/failed instead.)
   - *Settled draft-conversion requests:* GraphQL `convertPullRequestToDraft` data
     success without `errors` returning `isDraft == true` (confirmed in draft state;
     not proven newly converted if concurrently converted). Always use **neutral
     draft-state wording** in both PR comments and reports (e.g. *"This PR is in
     draft"* / *"settled draft-conversion request"*) and **never** claim this run
     moved or newly converted the PR to draft unless request-specific transition
     attribution is proven (which standard GitHub GraphQL `convertPullRequestToDraft`
     does not return).
   - *Settled GraphQL label removals:* GraphQL `removeLabelsFromLabelable` returning
     non-null `data.removeLabelsFromLabelable` without `errors`. Because GraphQL
     succeeds as a no-op when the label was already absent and returns no
     request-specific removal receipt, **do not attribute removal to this request
     from post-write timeline `UnlabeledEvent` visibility alone**; attempt
     post-transmit release of `(pr, remove-label, blocker)` only per
     [Section 4 Step 4](#4-durable-cross-invocation-fencing) (requiring continuous
     exclusivity and a fresh verified exact `S_expected` snapshot; halting remaining
     writes and listing the un-cleared fence under **Pending operator
     reconciliation** on lost exclusivity, read failure, snapshot mismatch, or
     failed/ambiguous clear while preserving this settled GitHub outcome) and report
     strictly as **Settled — already absent / unverified removal effect** (never
     **Cleared** unless request-specific evidence exists, which standard GitHub
     GraphQL does not return).
3. **Transmitted refusals and confirmed already-absent no-ops:** transmitted GitHub
   requests that settled definitively **without** applying a change (for fenced
   mutations, definitive settlement does **not** by itself authorize clearing the
   fence — attempt post-transmit release only per
   [Section 4 Step 4](#4-durable-cross-invocation-fencing), requiring continuous
   single-writer exclusivity and a fresh verified exact `S_expected` snapshot, and
   halting remaining writes + listing the un-cleared fence under **Pending operator
   reconciliation** while preserving this settled GitHub outcome on lost exclusivity,
   read failure, snapshot mismatch, or failed/ambiguous clear; these are **never**
   counted as confirmed mutations or cleared blockers, and **never** include
   untransmitted mutations):
   - *Actual API refusals:* deterministic non-retryable `4xx` client refusals (other
     than REST `DELETE` `404`), or deterministic GraphQL pre-execution
     client/permission/validation errors (e.g., `FORBIDDEN`, `INSUFFICIENT_SCOPES`,
     `UNPROCESSABLE`, `NOT_FOUND`) with `data.<mutation> == null` and no partial
     mutation.
   - *Confirmed already-absent no-ops:* REST `DELETE` `404` (label or target
     confirmed already absent at execution time).
4. **Ambiguous / unconfirmed outcomes:** transmitted GitHub requests whose settlement
   is unknown — timeout, network drop, `5xx`, rate-limit/timeout or `INTERNAL` /
   `SERVICE_UNAVAILABLE` / unknown / partial-data GraphQL errors (including an
   abnormal null/incomplete mutation payload without `errors`, such as `addComment`
   lacking a created comment ID or `data.removeLabelsFromLabelable == null`), or
   crash/interruption after transmission. **Never retry** within the same run; fenced
   targets **retain** their fence and are also listed under **Pending operator
   reconciliation**. Unfenced additive label or draft-conversion calls have no
   cross-invocation fence to retain and may still settle late against concurrent
   external changes — disclose that uncertainty here (and for Rules 2 & 4 in the same
   run, stop further Rules 2–5 writes for that `(pr, blocker)` and skip Rule 7). Never
   count these as confirmed mutations, settled writes, refusals, or no-ops.
5. **Untransmitted / skipped mutations:** planned writes **never transmitted** to
   GitHub for any reason — pre-write revalidation changes, pre-persist active fences,
   post-persist live non-fence predicate changes/failures (with only this mutation's
   just-persisted key(s) cleanly released via verified fence write once continuous
   exclusivity and exact expected snapshot `S_expected` are confirmed, preserving
   unchanged out-of-scope keys — or halted and listed under **Pending operator
   reconciliation** if exclusivity/snapshot verification or release failed/was
   ambiguous), post-persist halt-path failures (exclusivity lost, fence read failed,
   or **any** snapshot mismatch with `S_expected` — including nonce/attestation
   mismatch, any unexpected in-scope fence, missing/altered persisted key(s), or
   altered out-of-scope keys: never transmit, never clear, halt all remaining GitHub
   writes, and list under **Pending operator reconciliation**), pre-write
   fence-persist failure or ambiguity (also listed under **Pending operator
   reconciliation**), run-wide startup infrastructure read-only fallback, mid-run
   fail-closed halt, mode/capability/identity gating (e.g. stateless mode or
   unverified trusted author set disabling comment creation, non-dedicated identity
   disabling automated clearances, report-only same-attempt CI comment edits, or Rule
   7 abstention when genuinely authoritative, sufficiently fresh, complete
   head-transition event evidence is unavailable — including on standard GitHub),
   guards, or abstentions. **Never** mix untransmitted mutations into transmitted
   categories.

### 6. Decide in memory & incremental label mutations only

Compute the complete set of planned mutations for a PR across Rules 1–7 in memory
before issuing any write. If nothing is needed, make **zero** write calls for that PR.

**Never** overwrite a PR's full label list (never use REST
`PUT /repos/{owner}/{repo}/issues/{n}/labels`). Always use incremental operations:

- Batch all label **additions** for a PR (from Rules 1, 2, 4) into a **single**
  additive call (`POST /repos/{owner}/{repo}/issues/{n}/labels` or GraphQL
  `addLabelsToLabelable`), issued after revalidating its predicates. Classify its
  success strictly as a **settled additive label request** (not a proven new
  addition).
- Issue targeted **removals** only for cleared labels (Rules 3, 5) as a separate
  fenced mutation (see [Blocker episode tracking](#blocker-episode-tracking)).
  **Prefer REST `DELETE /repos/{owner}/{repo}/issues/{n}/labels/{name}`** whenever
  REST is available because it returns request-specific proof (`200`/`204` vs. `404`);
  GraphQL `removeLabelsFromLabelable` settles without proving removal vs. no-op.
- **Never** combine add and remove mutations (or multiple dependent PR mutations) into
  one aliased GraphQL request, because per-mutation revalidation and ordering must
  hold between writes.

### 7. Triage identity, trusted prior author set, and idempotency markers

Classify four startup operation-specific identity and capability properties at
**startup** (before any write). These checks perform **operation-specific capability
gating** per
[Execution modes and capability matrix](#3-execution-modes-and-capability-matrix) —
not a run-wide startup infrastructure read-only abort:

- **Verified stable cross-run trusted prior triage author identity set
  (`trusted_triage_authors`) — required whenever PR comment creation is allowed
  (Rules 2, 4, 6, 7):**
  - An explicit, operator-configured, stable cross-run set of exact GitHub identities
    authorized to author triage comments (and triage `ConvertToDraftEvent`s) on
    `docker/docker-agent` across invocations — including the current triage identity
    and any historical triage identities whose prior comments must remain recognized
    for deduplication. **Never synthesize or default `trusted_triage_authors` to the
    current run's transient authenticated actor alone** (for example, a runner's
    `viewer` / `GET /user` login).
  - Match authors/actors strictly on GitHub server-side identity fields: for bot
    identities in the set, require exact `<app>[bot]` login + `type == "Bot"` +
    matching `performed_via_github_app` on REST endpoints that expose it (or
    `__typename == "Bot"` + exact `<app>[bot]` login on GraphQL); for non-bot
    accounts in the set, require exact login/node ID. Never accept wildcards,
    `null`/ghost actors, or untrusted users quoting a `<!-- triage-prs:... -->`
    marker.
  - Positively resolve the current authenticated actor via live GitHub API (e.g.
    GraphQL `viewer`, `GET /user` for user/PAT/OAuth tokens, or verified GitHub App
    installation identity) and verify that it is a member of `trusted_triage_authors`
    (so subsequent runs will reliably recognize comments created by this run).
  - **Fail closed on dependent operations when unverified (do not suppress permitted
    label/draft operations):** if `trusted_triage_authors` is not explicitly
    configured/verified, or if the current authenticated actor cannot be positively
    resolved or is not in `trusted_triage_authors`, **disable all PR comment creation
    across Rules 2, 4, 6, and 7** (report-only; classify under **Untransmitted /
    skipped mutations**). In addition, when evaluating Rules 2 & 4 draft conversion
    without a verified `trusted_triage_authors` set, fail closed on draft conversion
    if any prior `ReadyForReviewEvent` occurred after `U_last` or (Rule 4) any prior
    comment carries a signed-commits marker, legacy signed-commits text, or any
    currently unverified SHA. Otherwise permitted Rule 1, 2, and 4 additive label
    mutations, unguarded Rules 2 & 4 draft conversions, and — when the current actor
    is a positively verified dedicated non-human triage identity in durable-fenced
    mode — Rules 3 & 5 automated blocker clearances remain **enabled** when run-wide
    startup infrastructure checks succeeded.
- **Positively verified dedicated non-human triage identity — independently required
  for automated blocker clearance (Rules 3 & 5) and `verified-triage-cleared`
  `UnlabeledEvent` provenance (does not require `trusted_triage_authors`):**
  - *Preferred:* a dedicated GitHub App installation (`<triage-app>[bot]`) configured
    **exclusively** for this serialized triage automation (never used for manual
    UI/CLI edits and never shared with other workflows/automations that remove
    `status/needs-rebase` or `status/needs-signed-commits`). Verify on GitHub's
    server-side events: on **REST**, require `actor.type == "Bot"`, exact login
    `<triage-app>[bot]`, **and** `performed_via_github_app` matching that exact
    dedicated GitHub App (`id` or `slug`); on **GraphQL**, require `actor != null`,
    `__typename == "Bot"`, and exact login matching that dedicated App's bot node.
  - *Alternative:* a dedicated non-human automation account **positively verified** to
    be used **exclusively** by this serialized triage automation (never used manually
    and never shared with other workflows — require exact actor match and, on REST,
    `performed_via_github_app == null` or matching the dedicated triage App, never an
    unrelated app).
  - *Explicitly excluded:* never treat generic `github-actions[bot]` as dedicated
    unless positively verified that no other workflow in the repository can remove
    those status labels.
  - Because automated blocker clearance performs zero comment reads or edits, a
    positively verified dedicated non-human triage identity enables Rules 3 & 5
    automated clearance in durable-fenced mode even when `trusted_triage_authors` is
    unverified. Conversely, when a dedicated non-human triage identity is absent or
    unproven (personal, shared, non-exclusive, or unproven identity), **automated
    blocker clearance (Rules 3 & 5) is disabled** (fail closed with zero writes;
    report using Step 2's exact clearability buckets — reporting **Clearable for
    manual removal** only when continuous single-writer exclusivity and, in
    durable-fenced mode, a fresh verified fence read confirm no active blocker
    fences).
- **Same-attempt CI comment in-place edits (Rule 6) — report-only on standard GitHub:**
  GitHub's comment-update APIs (`PATCH /repos/{owner}/{repo}/issues/comments/{id}` and
  GraphQL `updateIssueComment`) provide **no API-enforced conditional update (CAS)**,
  and repository maintainers/collaborators with edit permissions can edit a bot's
  comment concurrently between pre-write inspection and transmission. Neither a
  dedicated bot identity, pre-write `lastEditedAt`/`editor` inspection, nor a
  triage-side fence establishes exclusive control over all possible editors through
  transmission. Therefore, **same-attempt CI comment in-place edits are disabled
  (report-only) on standard GitHub**; enable them **only** if a deployment/API
  verifies an **API-enforced conditional update** or **actual exclusive control over
  all possible editors through transmission** (plus durable pending-edit fencing if
  non-CAS).
- **Authoritative terminal push-timing evidence (Rule 7) — abstains on standard
  GitHub:** standard GitHub REST and GraphQL APIs do not provide genuinely
  authoritative, sufficiently fresh, complete server-side event evidence proving
  current terminal push timing across all relevant head transitions (normal pushes,
  force-pushes, head deletions, and head restorations) and the current review cycle
  — `GET /repos/{head_owner}/{head_repo}/events` is delayed and capped at 300
  repo-wide events / 90 days (never proving no newer same-SHA push or transition),
  and the PR timeline omits normal push timestamps and restoration SHAs. Do **not**
  invent unavailable sources or infrastructure. On standard GitHub (and whenever
  genuinely authoritative, sufficiently fresh, complete head-transition event
  evidence cannot be verified), **abstain from Rule 7 reminders** with zero writes
  and disclose the restriction in the run report.

**Only comments authored by a member of the verified `trusted_triage_authors` set**
count for marker deduplication and legacy triage-comment recognition — never allow
another user quoting a `<!-- triage-prs:... -->` marker to suppress a triage
notification.

Every comment created embeds machine-readable HTML markers:

| Purpose | Marker |
|---|---|
| Merge-conflict blocker | `<!-- triage-prs:needs-rebase -->` |
| Unsigned/invalid-signature blocker | `<!-- triage-prs:needs-signed-commits -->` |
| CI gate failure investigation | `<!-- triage-prs:ci-failure head=<head_sha> run=<run_id> attempt=<run_attempt> -->` |
| Draft ready-for-review reminder | `<!-- triage-prs:draft-ready-reminder review=<review_id> -->` |

**Zero clearance comment edits:** automated blocker clearance (Rules 3 & 5) performs
**zero** comment edits and uses no invisible clearance markers on comments; it relies
exclusively on GitHub's atomic server-side `UnlabeledEvent` actor/app provenance under
a positively verified dedicated non-human triage identity.

A combined blocker comment (when Rules 2 & 4 fire together) embeds **both**
`<!-- triage-prs:needs-rebase -->` and `<!-- triage-prs:needs-signed-commits -->`.

#### Blocker episode tracking

Evaluate each blocker (`needs-rebase` and `needs-signed-commits`, Rules 2–5)
independently. Rules 2 & 4 use the PR's **complete paginated unified timeline** in
GitHub's server-side order — **never** use the runner's local clock to bound episodes
(if comments are fetched separately, match each comment to its `IssueComment` /
`commented` timeline entry). Rules 3 & 5 clearances rely on complete live `labels`,
resolved trigger state, serialization, verified dedicated identity, and verified
fence state — they perform zero comment reads or edits. If complete live `labels` (or
the complete paginated timeline for Rules 2 & 4) cannot be fetched, **abstain** on the
affected blocker rule.

- **Trusted blocker comment:** any PR comment authored by a member of the verified
  stable cross-run `trusted_triage_authors` set carrying that blocker's HTML marker or
  a recognized pre-marker legacy triage comment referencing that exact status label.
- **Latest removal (`U_last`) and current episode:** let `U_last` be the **latest**
  `UnlabeledEvent` on the paginated timeline removing that blocker's status label,
  regardless of actor (or absent if never removed). The **current episode** is all
  timeline events **strictly after `U_last`** (or the entire timeline if `U_last` is
  absent).
- **Verified-triage-cleared `UnlabeledEvent`:** an `UnlabeledEvent` `U` is
  **verified-triage-cleared** iff `U` was authored by a **positively verified
  dedicated non-human triage identity** (passing the exact REST/GraphQL actor and
  `performed_via_github_app` checks above; fail closed if `actor` is `null` or
  provenance cannot be verified). Any `UnlabeledEvent` by a human, personal login,
  shared login, non-exclusive bot, or unproven identity is **unverified**.

Follow this exact fail-closed sequence for each blocker:

1. **Gate on serialization, verified fence state, and complete live data (shared by
   Rules 2–5):**
   - Confirm shared single-writer exclusivity (run-wide startup infrastructure failure
     → 0 writes; mid-run loss → halt remaining writes immediately; never classify any
     blocker as clearable — report **Exclusivity / fence state unverified (not
     clearable)** when exclusivity is unavailable or lost in any mode).
   - When durable fencing is enabled or unverified, perform a fresh **verified fence
     read** checking both `(pr, remove-label, blocker)` and `(pr, create-comment,
     blocker)` across all heads. If verification fails, fail closed (run-wide startup
     infrastructure failure → 0 writes; mid-run → halt remaining writes immediately)
     and report **Pending operator reconciliation** (never clearable). If either fence
     is active (or an ambiguous outcome occurred for that blocker in this run), fail
     closed with zero Rules 2–5 writes for that `(pr, blocker)`, skip Rule 7, and
     report **Pending operator reconciliation** (never clearable).
   - In explicitly configured stateless mode, no durable fence lookup applies; Rules
     2 & 4 label/draft actions proceed (Step 3), while Rules 2 & 4 blocker comment
     creation and Rules 3 & 5 automated clearance are disabled.
   - Confirm complete live data (`state == OPEN`, complete live `labels`, complete
     paginated timeline/comments for Rules 2 & 4, and complete rule trigger data:
     `mergeable != UNKNOWN` for Rules 2–3; complete paginated commit signatures for
     Rules 4–5). Abstain on incomplete data.
2. **Execute automated blocker clearance safely (Rules 3 & 5 only):**
   Rules 2 & 4 flagging never inherit these clearance-only preconditions.
   - **Preconditions (fail closed if any is unmet):**
     1. Durable-fenced mode is enabled and verified, and a fresh verified fence read
        confirms no active `(pr, remove-label, blocker)` or
        `(pr, create-comment, blocker)` fence across all heads.
     2. Authenticated actor is a **positively verified dedicated non-human triage
        identity** *(independent of `trusted_triage_authors`; automated clearance
        performs zero comment reads or edits and does not require comment-author
        trust)*.
     3. The status label is currently present and the live clearance predicate holds
        (`mergeable == MERGEABLE` for Rule 3; every paginated commit verified for
        Rule 5).
   - **Single-write fenced removal (zero comment edits):**
     1. **Pre-persist revalidation (no existing fence):** immediately before
        persisting the fence, revalidate single-writer exclusivity, perform a fresh
        verified fence read capturing complete snapshot `S_prev` (`N_prev`) and
        confirming **no existing** `(pr, remove-label, blocker)` or
        `(pr, create-comment, blocker)` fence across all heads, and revalidate live
        `state == OPEN`, `headRefOid`, live clearance predicate, and complete live
        `labels` (status label still present).
     2. Persist `(pr, remove-label, blocker)` via a **verified fence write**
        (`N_prev → N_persist`, preserving unchanged out-of-scope keys from `S_prev`,
        defining exact expected snapshot `S_expected`) before transmitting. On
        persist failure/ambiguity: do **not** transmit, **halt all remaining GitHub
        writes immediately**, classify under **Untransmitted / skipped mutations** +
        **Pending operator reconciliation**.
     3. **Post-persist, immediately-before-transmit revalidation (exact `S_expected`
        check):** immediately after persisting `(pr, remove-label, blocker)` and
        before transmitting, re-verify continuous single-writer exclusivity, compare
        the complete post-persist verified fence snapshot against `S_expected`, and
        revalidate live `state == OPEN`, `headRefOid`, live clearance predicate
        (`mergeable == MERGEABLE` for Rule 3; every paginated commit verified for
        Rule 5), and complete live `labels` (status label still present):
        - **Halt path:** if exclusivity is lost, the post-persist verified fence read
          fails, or the complete snapshot differs from `S_expected` in **any** way
          (nonce/attestation mismatch, missing/altered `(pr, remove-label, blocker)`
          key, any unexpected in-scope fence such as `(pr, create-comment, blocker)`,
          or altered out-of-scope keys): do **not** transmit and do **not** clear the
          fence; **halt all remaining GitHub writes immediately**, classify under
          **Untransmitted / skipped mutations**, and report under **Pending operator
          reconciliation**.
        - **Safe verified fence release (only on exact `S_expected` + failed/changed/
          unverified live non-fence predicate):** if continuous exclusivity and exact
          `S_expected` hold, and a live non-fence predicate changed, failed, or could
          not be verified (including a failed/incomplete live read): do **not**
          transmit, classify strictly under **Untransmitted / skipped mutations**,
          and execute Section 4's **safe verified fence release** (clearing **only**
          `(pr, remove-label, blocker)` via `N_persist → N_next`, preserving
          unchanged out-of-scope keys; halting remaining writes and reporting
          **Pending operator reconciliation** if exclusivity, exact `S_expected`, or
          release fails/is ambiguous).
     4. Only when Step 3 confirms continuous exclusivity, complete snapshot equality
        with `S_expected`, and all live non-fence predicates still hold, transmit one
        targeted removal — **prefer REST
        `DELETE /repos/{owner}/{repo}/issues/{n}/labels/{name}`** whenever REST is
        available (or GraphQL `removeLabelsFromLabelable` if REST is unavailable) —
        **never** edit any comment.
     5. Settle and classify (definitive GitHub settlement alone does **not** authorize
        clearing the fence — every definitive outcome below defers to
        [Section 4 Step 4](#4-durable-cross-invocation-fencing), requiring continuous
        single-writer exclusivity and a fresh verified fence read confirming exact
        `S_expected` before clearing only `(pr, remove-label, blocker)` with fresh
        `N_next` while preserving unchanged out-of-scope keys):
        - **REST `DELETE` `200`/`204`:** definitive attributable removal → attempt
          post-transmit release of `(pr, remove-label, blocker)` per Section 4 Step
          4; report under **Confirmed attributable mutations** and blocker bucket
          **Cleared**.
        - **REST `DELETE` `404`:** definitive already-absent no-op (or target absent)
          → attempt post-transmit release per Section 4 Step 4; report under
          **Transmitted refusals and confirmed already-absent no-ops** and blocker
          bucket **Settled — already absent / unverified removal effect** (never
          **Cleared**).
        - **GraphQL `removeLabelsFromLabelable` returning non-null
          `data.removeLabelsFromLabelable` without errors:** definitive settlement,
          **but** GraphQL succeeds as a no-op when the label was already absent and
          returns no request-specific removal receipt. Attempt post-transmit release
          of `(pr, remove-label, blocker)` only per Section 4 Step 4. **Do not
          attribute removal to this request from post-write timeline `UnlabeledEvent`
          visibility alone**; unless request-specific evidence exists (which standard
          GitHub GraphQL does not return), report strictly under **Settled idempotent
          / unverified-effect writes** and blocker bucket **Settled — already absent
          / unverified removal effect** (never **Confirmed attributable mutations**
          and never **Cleared**).
        - **Deterministic pre-execution API refusal** (`4xx` other than REST `404`, or
          deterministic GraphQL client error with
          `data.removeLabelsFromLabelable == null`): attempt post-transmit release
          per Section 4 Step 4; report under **Transmitted refusals and confirmed
          already-absent no-ops** (never **Cleared**).
        - If exclusivity is lost (or cannot be positively verified), the fresh
          verified fence read fails, the complete snapshot mismatches `S_expected`,
          or clearing the fence fails or is ambiguous in any definitive case above,
          do **not** force-clear; **halt all remaining GitHub writes immediately**,
          list the un-cleared fence under **Pending operator reconciliation**, and
          preserve the exact settled GitHub outcome classification above.
        - **Ambiguous outcome** (timeout, network drop, `5xx`, transient/internal/
          partial-data GraphQL error, abnormal null `data.removeLabelsFromLabelable`
          without errors, or crash): **never retry**, retain
          `(pr, remove-label, blocker)` across all heads until operator reconciliation
          clears it, abstain from further Rules 2–5 writes for `(pr, blocker)` (and
          skip Rule 7) in this run, and report under **Ambiguous / unconfirmed
          outcomes** + **Pending operator reconciliation**.
   - **Reporting buckets when automated clearance abstains (strictly separate):**
     - **Clearable for manual removal:** *only* when complete live data establishes
       `state == OPEN`, complete live `labels` (status label present), and the
       resolved live clearance condition, **shared single-writer exclusivity is
       continuously held through evaluation and the classification decision**, **and**
       either: (a) durable-fenced mode while continuously holding single-writer
       exclusivity through a fresh verified fence read confirming no active
       `(pr, remove-label, blocker)` or `(pr, create-comment, blocker)` fence and
       through the classification decision, gated solely by lack of a positively
       verified dedicated non-human triage identity (regardless of whether
       `trusted_triage_authors` is verified); or (b) explicitly configured stateless
       mode with no unreconciled durable fencing, no startup read-only fallback, and
       no mid-run halt (disclose exact gating reason — stateless mode disables
       automated clearance, plus whether a dedicated non-human triage identity is also
       unverified).
     - **Exclusivity / fence state unverified (not clearable):** any mode
       (durable-fenced, unverified, or explicit stateless) when continuous
       single-writer exclusivity is unavailable at startup (read-only fallback) or
       lost mid-run before/during evaluation, the fresh verified fence read, or the
       classification decision.
     - **Pending operator reconciliation:** active `(pr, remove-label, blocker)` or
       `(pr, create-comment, blocker)` fence, ambiguous outcome in this run, fences
       left un-cleared when Section 4 Step 4 post-transmit release halted (listed
       alongside the preserved settled GitHub outcome), or durable-fence
       infrastructure / backend-qualification / read / write failure (startup or
       mid-run).
     - **Abstained due to incomplete / unverified evidence:** `mergeable == UNKNOWN`,
       incomplete/truncated commit pagination (including REST 250-commit ceiling),
       incomplete live `labels`, or failed live read.
3. **Apply flagging guards and evaluate write targets independently (Rules 2 & 4
   only):**
   - **Unverified-removal guard:** if `U_last` is present and **not**
     verified-triage-cleared (e.g., manual maintainer removal, or removal by a shared/
     personal/unproven actor), do not re-add the label, convert to draft, or post a
     comment; report the discrepancy.
   - **Draft-override guard (no draft/ready loops):** if any `ReadyForReviewEvent`
     occurred strictly after `U_last` **and** after a current-episode blocker signal
     for that blocker (`LabeledEvent` for its status label, trusted blocker comment
     for it, or `ConvertToDraftEvent` authored by a member of the verified
     `trusted_triage_authors` set not solely attributable to the other blocker), do
     not convert back to draft, keep any existing status label in place, and do not
     post/repost a blocker comment. If `trusted_triage_authors` is unverified and any
     `ReadyForReviewEvent` occurred strictly after `U_last`, fail closed on draft
     conversion.
   - **Rule 4 same-SHA duplicate guard (`needs-signed-commits` only):** using the
     **complete** paginated commit list, if **any** currently unverified/invalid
     commit SHA was already listed (7-char prefix or full SHA) in any prior trusted
     signed-commits blocker comment (marked or recognized legacy) on the PR, do not
     convert to draft and do not post a new signed-commits comment. If
     `trusted_triage_authors` is unverified and any prior comment on the PR contains a
     signed-commits blocker marker, legacy signed-commits text, or any currently
     unverified SHA, fail closed on draft conversion.
   - **Independent write targets** (when blocker is confirmed, Step 1 holds, and
     unverified-removal guard does not apply):
     - **Label:** add if missing (enabled in both explicit stateless mode and
       durable-fenced mode; report success as a settled additive label request, not a
       proven new addition; never retry ambiguous outcomes in-run, and note that
       without server-side CAS an ambiguous call may still settle late).
     - **Draft conversion:** convert if `isDraft == false`, draft-override guard does
       not apply, and (Rule 4) same-SHA duplicate guard does not apply (enabled in
       both explicit stateless mode and durable-fenced mode, subject to the fail-closed
       unverified-author-set guard above; never retry ambiguous outcomes in-run, and
       note that without server-side CAS an ambiguous call may still settle late).
     - **Comment:** eligible if no trusted blocker comment for that blocker exists
       strictly after `U_last`, draft-override guard does not apply, and (Rule 4)
       same-SHA duplicate guard does not apply. **Posting requires both verified
       durable pending-create fencing** (`(pr, create-comment, blocker)`, or both keys
       atomically for a combined Rules 2+4 comment) **and a positively verified stable
       cross-run `trusted_triage_authors` set containing the current authenticated
       actor**; whenever either is unavailable (explicit stateless mode or unverified
       trusted author set), **do not post** — classify under **Untransmitted / skipped
       mutations** and include the blocker note in the run report.
4. **Per-mutation pre-write revalidation & safe write order:**
   Immediately before **each** dependent mutation (while holding single-writer
   exclusivity), perform any required fresh verified fence read and refresh live
   `state == OPEN` (abort remaining writes for that PR if closed/merged),
   `headRefOid`, and that mutation's live predicates (`labels`, `isDraft`, `mergeable`,
   `title`, complete paginated commit signatures, timeline, reviews, comments,
   authoritative sufficiently fresh complete head-transition event evidence and
   settling window, and CI run/attempt state, as applicable). For every **fenced**
   mutation, also run the mandatory **post-persist, immediately-before-transmit
   revalidation** defined in
   [Durable cross-invocation fencing](#4-durable-cross-invocation-fencing) (comparing
   the complete post-persist fence snapshot with `S_expected` — taking the halt path
   without transmitting or clearing on any exclusivity loss, fence-read failure, or
   snapshot mismatch including any unexpected in-scope fence, nonce/attestation
   mismatch, or altered out-of-scope key — and executing safe verified fence release,
   preserving unchanged out-of-scope keys, **only** when exact `S_expected` is
   confirmed and a live non-fence predicate fails, changed, or is unverified). If
   exclusivity or verified fence state fails mid-run (including before any GitHub
   write), **halt all remaining GitHub writes across the run immediately**. If a PR
   predicate changed, skip or recompute that write (recording untransmitted skipped
   writes under **Untransmitted / skipped mutations**).

   Apply writes in this order:
   1. Blocker clearances (Rules 3 & 5 — fenced single targeted removal, zero comment
      edits).
   2. Incremental label additions (Rules 1, 2, 4 — one additive call).
   3. Draft conversion (Rules 2 & 4 only, if applicable — never for CI).
   4. Fenced PR comment creates (combined blocker comment, Rule 6 initial/rerun CI
      comment, and — only when authoritative head-transition event evidence is
      verified — Rule 7 draft reminder; Rule 7 abstains on standard GitHub, and
      same-attempt CI comment edits are report-only on standard GitHub).

### 8. Abstain on unknowns or incomplete data

Distinguish **unverified trigger/state** from **missing diagnostic detail for a
confirmed CI gate failure**:

- **Unverified trigger or state → abstain from mutating or clearing:** if an API call
  fails, a collection is truncated/unpaginated, `mergeable` is `UNKNOWN`, commit
  verification is missing, timeline evidence is unavailable for Rules 2 or 4,
  genuinely authoritative, sufficiently fresh, complete head-transition event evidence
  is unavailable for Rule 7 (including on standard GitHub), or `ci / gate` status for
  the current head and latest attempt cannot be confirmed, **abstain** on the affected
  rule and record it in the run report.
- **Confirmed `ci / gate` failure with unavailable/incomplete logs or artifacts
  (Rule 6) → abstain from attribution, still surface findings:** once `ci / gate` is
  confirmed failed on the current head and latest completed attempt, do not withhold
  Rule 6 findings solely because logs or artifacts are expired, unreadable, truncated,
  or lack parseable test identifiers. Abstain from flaky-test attribution (never guess
  a match or blame the PR), link the confirmed failed run/job URL(s), and state what
  evidence was unavailable — posting the PR comment when both verified durable
  pending-create fencing and a verified stable cross-run `trusted_triage_authors` set
  containing the current actor are available (or recording it in the run report when
  comment creation is disabled).

## Label taxonomy

Use **only labels that already exist in the repository.** Never invent or create a
label. If the appropriate label does not exist or the correct value is genuinely
ambiguous, leave that dimension alone (optionally apply `status/needs-triage`) rather
than guessing.

### `kind/*` — the change type (exactly one on a PR)

- `kind/feat` — adds a new feature (Conventional-Commit `feat:`).
- `kind/fix` — fixes a bug (Conventional-Commit `fix:`).
- `kind/docs` — documentation-only change.
- `kind/chore` — maintenance, deps, CI, tooling (`chore:`).
- `kind/refactor` — refactor with no behavior change (`refactor:`).
- `kind/test` — test-only change (`test:`).
- `kind/security` — security fix or hardening.

> **`kind/feat` and `kind/fix` are the canonical labels** — they map to the repo's
> `feat:` / `fix:` commit convention. The older `kind/feature` and `kind/bug` labels
> have been **deleted**; never apply them.
>
> **`kind/*` is for pull requests only.** Issues use GitHub's native **issue type**
> field (`Task`, `Bug`, `Enhancement`, `Epic`, `Initiative`) and must never carry a
> `kind/*` label. When a linked issue informs a PR's kind (see Rule 1), read its
> native issue type, not a `kind/*` label.

### `area/*` — the part of the codebase touched (one or more on a PR)

Infer from the changed paths. Valid values (do not invent others):

`area/a2a`, `area/agent`, `area/api`, `area/ci`, `area/cli`, `area/config`,
`area/core`, `area/deps`, `area/distribution`, `area/docs`, `area/gateway`,
`area/mcp`, `area/models`, `area/providers`, `area/providers/anthropic`,
`area/providers/bedrock`, `area/providers/docker-model-runner`,
`area/providers/gemini`, `area/providers/openai`, `area/rag`, `area/registry`,
`area/runtime`, `area/security`, `area/sessions`, `area/skills`, `area/telemetry`,
`area/testing`, `area/tools`, `area/tui`.

> For Docker Model Runner work, use `area/providers/docker-model-runner`. The legacy
> top-level `area/docker-model-runner` has been **deleted**; never apply it.

Path-hint examples: `pkg/config/**` → `area/config`; TUI code → `area/tui`;
`.github/workflows/**` → `area/ci`; MCP server/tooling → `area/mcp` or `area/tools`;
provider integrations → the matching `area/providers/*`; docs/markdown → `area/docs`;
`.agents/skills/**` or skill tooling → `area/skills`.

### `status/*`

Managed by this skill:

- `status/needs-rebase` — the PR has confirmed merge conflicts with its base branch.
  Added and removed by Rules 2 and 3.
- `status/needs-signed-commits` — the PR contains one or more commits without a valid
  GitHub-verified signature. Added and removed by Rules 4 and 5.
- `status/needs-triage` — optional add-only fallback when a PR's `kind/*` or `area/*`
  cannot be determined with confidence (Rule 1).

Read-only repository status labels (honored by this skill, never added or removed):

- `status/blocked`, `status/in-progress`, `status/needs-design` — signal active WIP or
  deliberate hold; suppress draft ready-for-review reminders (Rule 7).
- `status/ready-for-review`, `status/stale` — managed by maintainers or
  `.github/workflows/stale-prs.yml`; never modify them.

### Issue-only labels (read-only)

- `flaky-test` — queried on **open issues** to correlate CI test failures (Rule 6).
  Never apply `flaky-test` to pull requests.

## Rule 1 — Apply `area/*` and `kind/*`

**Trigger:** an in-scope PR missing an `area/*` label and/or a `kind/*` label.

**Skip if:** the PR already has at least one `area/*` *and* one `kind/*` label.

**Action — add only the missing dimension:**

- **`kind/*`** (exactly one), inferred in priority order:
  1. If the PR closes/links an issue, use that **issue's native issue type** (`Bug` →
     `kind/fix`; `Enhancement` → `kind/feat`), refined by the PR's own signals when
     clear (e.g. a docs-only PR closing an Enhancement is `kind/docs`; a security
     hardening fix is `kind/security`).
  2. Otherwise infer from the **Conventional-Commit prefix** in the PR title
     (`feat:` → `kind/feat`, `fix:` → `kind/fix`, `docs:` → `kind/docs`,
     `chore:` → `kind/chore`, `refactor:` → `kind/refactor`, `test:` → `kind/test`),
     PR title/body intent, and changed files.
- **`area/*`** — infer one or more from the paginated changed file paths.

**Guard rails:**

- Add only the **missing** dimension; never remove or overwrite existing human labels.
- Use only existing repository labels ([Label taxonomy](#label-taxonomy)).
- If changed files are truncated or unavailable, abstain on `area/*`.
- If `kind/*` or `area/*` is genuinely ambiguous, leave that dimension unset
  (optionally add `status/needs-triage`).
- Fold additions into the PR's single incremental additive label call (classified as
  a settled additive label request, not a proven new addition).

## Rule 2 — Flag merge conflicts

**Trigger:** an in-scope PR whose live `mergeable` state is **`CONFLICTING`**.

**Abstain if:** `mergeable` is `UNKNOWN`, or the PR's paginated timeline/comments
cannot be fetched completely.

**Action:** follow **Step 1** and **Step 3** of
[Blocker episode tracking](#blocker-episode-tracking) for `status/needs-rebase`
(never inheriting Step 2's clearance-only dedicated-identity precondition):

1. **Label:** if `status/needs-rebase` is missing, add it (folded into the PR's single
   additive label call; report success as a settled additive label request).
2. **Draft:** if `isDraft == false` and the draft-override guard does not apply
   (failing closed if `trusted_triage_authors` is unverified and any
   `ReadyForReviewEvent` occurred after `U_last`), convert to **draft**.
3. **Comment (requires both verified durable pending-create fencing and a verified
   stable cross-run `trusted_triage_authors` set containing the current actor):** if
   eligible under Step 3, follow Section 4's persist-before-transmit protocol:
   persist `(pr, create-comment, needs-rebase)` (or both blocker comment keys
   atomically when combined with Rule 4) via a verified fence write (`N_prev →
   N_persist`, preserving unchanged out-of-scope keys) before transmitting;
   immediately after persisting and before transmitting, re-verify continuous
   single-writer exclusivity, compare the complete post-persist verified fence
   snapshot against `S_expected` (taking Section 4's halt path — do not transmit, do
   not clear, halt all remaining writes, report **Pending operator reconciliation** —
   on any exclusivity loss, fence-read failure, unexpected in-scope fence,
   nonce/attestation mismatch, or other snapshot mismatch), and revalidate live PR
   non-fence predicates (`state == OPEN`, `headRefOid`, `mergeable == CONFLICTING`,
   live `isDraft`, live `labels`, and complete timeline/comments for guards and
   deduplication — executing Section 4's safe verified fence release preserving
   unchanged out-of-scope keys **only** when exact `S_expected` is confirmed and a
   live non-fence predicate changed, failed, or could not be verified); then post
   **one** actionable comment and clear or retain the fence strictly per
   [Section 4 Steps 4–5](#4-durable-cross-invocation-fencing) (never assuming
   definitive settlement alone authorizes release without continuous exclusivity and
   a fresh verified exact `S_expected` snapshot). Use
   **neutral draft-state wording** (e.g. *"This PR is in draft"*) only when the
   post-persist fresh live read confirms `isDraft == true` (omitting draft-state
   wording if `isDraft == false`), and only state that `status/needs-rebase` is
   applied/present (and can be cleared once resolved) when that fresh live `labels`
   read confirms `status/needs-rebase` is present (omitting label-applied wording if
   absent); **never** claim *"I've moved it to draft"* or *"I've added
   `status/needs-rebase`"* unless request-specific transition attribution is proven
   (standard GitHub GraphQL `convertPullRequestToDraft` returns settled
   `isDraft == true` without request-specific transition proof). When comment creation
   is disabled (explicit stateless mode or unverified trusted author set), abstain
   from commenting and surface the blocker note in the run report.

Example standalone comment (when the post-persist fresh live read confirms
`isDraft == true` and `status/needs-rebase` is present):

> 👋 This PR has merge conflicts with the base branch. Please rebase or merge the
> latest base branch and resolve them, then mark the PR ready for review when you're
> set. This PR is in draft and `status/needs-rebase` is applied; once the conflicts
> are resolved, the label can be cleared on a subsequent triage run or by a
> maintainer.
>
> <!-- triage-prs:needs-rebase -->

If the post-persist fresh live read has `isDraft == false` (for example, draft
conversion was skipped by a guard), omit `"then mark the PR ready for review when
you're set."` and `"This PR is in draft and "`. Only state that `status/needs-rebase`
is applied (and can be cleared once resolved) when that fresh live `labels` read
confirms `status/needs-rebase` is present; otherwise omit label-applied wording. Never
claim *"I've moved it to draft"* or *"I've added `status/needs-rebase`"* unless
request-specific transition attribution is proven.

## Rule 3 — Clear resolved conflicts

**Trigger:** an in-scope PR carrying `status/needs-rebase` whose live `mergeable`
state is **`MERGEABLE`**.

**Abstain if:** `mergeable` is `UNKNOWN`, or the PR's complete live `labels` cannot be
fetched.

**Action:** follow **Step 1** and **Step 2** of
[Blocker episode tracking](#blocker-episode-tracking) for `status/needs-rebase` with
live clearance predicate `mergeable == MERGEABLE`. If any precondition is unmet,
abstain without removing the label or editing any comment, and report using Step 2's
exact categories.

**Do not:** trigger on `UNKNOWN`, mark the PR ready for review, edit any comment, or
post any comment.

## Rule 4 — Flag invalid or unverified commit signatures

**Trigger:** an in-scope PR where commits were fetched completely across all pages
and at least one commit lacks a valid GitHub-verified signature (`signature == null`
or `signature.isValid != true`, or REST `verification.verified != true`).

**Abstain if:** commit pagination failed or is truncated (including REST
`/pulls/{n}/commits` hitting the 250-commit ceiling), or the PR's paginated
timeline/comments cannot be fetched completely. Never evaluate Rule 4 on a partial
commit list.

**Action:** follow **Step 1** and **Step 3** of
[Blocker episode tracking](#blocker-episode-tracking) for
`status/needs-signed-commits` (never inheriting Step 2's clearance-only
dedicated-identity precondition):

1. **Label:** if `status/needs-signed-commits` is missing, add it (folded into the
   PR's single additive label call; report success as a settled additive label
   request).
2. **Draft:** if `isDraft == false`, neither the draft-override guard nor the Rule 4
   same-SHA duplicate guard applies (failing closed if `trusted_triage_authors` is
   unverified and any `ReadyForReviewEvent` occurred after `U_last` or any prior
   signed-commits marker/legacy comment/unverified SHA appears in prior comments),
   convert to **draft**.
3. **Comment (requires both verified durable pending-create fencing and a verified
   stable cross-run `trusted_triage_authors` set containing the current actor):** if
   eligible under Step 3, follow Section 4's persist-before-transmit protocol:
   persist `(pr, create-comment, needs-signed-commits)` (or both blocker comment keys
   atomically when combined with Rule 2) via a verified fence write (`N_prev →
   N_persist`, preserving unchanged out-of-scope keys) before transmitting;
   immediately after persisting and before transmitting, re-verify continuous
   single-writer exclusivity, compare the complete post-persist verified fence
   snapshot against `S_expected` (taking Section 4's halt path — do not transmit, do
   not clear, halt all remaining writes, report **Pending operator reconciliation** —
   on any exclusivity loss, fence-read failure, unexpected in-scope fence,
   nonce/attestation mismatch, or other snapshot mismatch), and revalidate live PR
   non-fence predicates (`state == OPEN`, `headRefOid`, complete paginated commit
   signatures, live `isDraft`, live `labels`, and complete timeline/comments for
   guards and deduplication — executing Section 4's safe verified fence release
   preserving unchanged out-of-scope keys **only** when exact `S_expected` is
   confirmed and a live non-fence predicate changed, failed, or could not be
   verified); then post **one** actionable comment and clear or retain the fence
   strictly per [Section 4 Steps 4–5](#4-durable-cross-invocation-fencing) (never
   assuming definitive settlement alone authorizes release without continuous
   exclusivity and a fresh verified exact `S_expected` snapshot). When comment
   creation is disabled (explicit stateless mode or unverified trusted author set),
   abstain from commenting and surface the blocker note and unverified SHAs in the
   run report.

   When posting, the comment must:
   - list short SHAs (7 chars) of unverified/invalid commits (cap at 20 with
     `… and N more`),
   - explain GitHub-verified GPG/SSH signing plus DCO sign-off (`git commit -S -s`),
   - link to
     <https://docs.github.com/en/authentication/managing-commit-signature-verification/signing-commits>,
   - use **neutral draft-state wording** (e.g. *"This PR is in draft"*) only when the
     post-persist fresh live read confirms `isDraft == true` (omitting draft-state
     wording if `isDraft == false`), and **never** claim *"I've moved this PR to
     draft"* unless request-specific transition attribution is proven (standard GitHub
     GraphQL `convertPullRequestToDraft` returns settled `isDraft == true` without
     request-specific transition proof), and
   - only state that `status/needs-signed-commits` is applied/present (and note that
     once every commit carries a valid GitHub-verified signature, it can be cleared on
     a subsequent triage run or by a maintainer — without promising unconditional
     automatic removal) when the post-persist fresh live `labels` read confirms
     `status/needs-signed-commits` is present; omit label-applied wording if absent.

Example standalone comment (when the post-persist fresh live read confirms
`isDraft == true` and `status/needs-signed-commits` is present):

> 👋 Some commits in this PR do not have a valid GitHub-verified signature. Please
> sign your commits with a GPG or SSH key registered in your GitHub account (using
> `git commit -S -s` to also include the DCO sign-off), then force-push and mark the
> PR ready for review when you're set.
>
> Commits without a verified signature: `abc1234`, `def5678`
>
> See [GitHub's guide on signing commits](https://docs.github.com/en/authentication/managing-commit-signature-verification/signing-commits)
> for setup instructions. This PR is in draft and `status/needs-signed-commits` is
> applied; once every commit in this PR carries a valid GitHub-verified signature,
> the label can be cleared on a subsequent triage run or by a maintainer.
>
> <!-- triage-prs:needs-signed-commits -->

If the post-persist fresh live read has `isDraft == false` (for example, draft
conversion was skipped by a guard), omit `"and mark the PR ready for review when
you're set"` and `"This PR is in draft and "`. Only state that
`status/needs-signed-commits` is applied (and can be cleared once resolved) when that
fresh live `labels` read confirms `status/needs-signed-commits` is present; otherwise
omit label-applied wording. Never claim *"I've moved this PR to draft"* or *"I've
added `status/needs-signed-commits`"* unless request-specific transition attribution
is proven.

### Combining blocker comments (Rules 2 and 4)

When **both** Rule 2 and Rule 4 need to post a comment on the same PR in the same run
(and both verified durable pending-create fencing and a verified stable cross-run
`trusted_triage_authors` set containing the current actor are available), follow
Section 4's persist-before-transmit protocol: persist **both**
`(pr, create-comment, needs-rebase)` and
`(pr, create-comment, needs-signed-commits)` atomically in one verified fence write
(`N_prev → N_persist`, preserving unchanged out-of-scope keys); immediately after
persisting and before transmitting, re-verify continuous single-writer exclusivity,
compare the complete post-persist verified fence snapshot against `S_expected`
(taking Section 4's halt path — do not transmit, do not clear, halt all remaining
writes, report **Pending operator reconciliation** — on any exclusivity loss,
fence-read failure, unexpected in-scope fence, nonce/attestation mismatch, or other
snapshot mismatch), and re-read live PR non-fence predicates for both blockers
(`state == OPEN`, `headRefOid`, `mergeable == CONFLICTING`, complete paginated commit
signatures, live `isDraft`, complete live `labels`, and complete timeline/comments for
guards and deduplication — **only** when exact `S_expected` is confirmed and either
blocker's live non-fence predicate changed/failed or the live read failed/was
incomplete, definitively skip transmitting the combined comment and release only both
keys atomically via Section 4's safe verified fence release, preserving unchanged
out-of-scope keys, before starting any fresh cycle for a narrower standalone
comment); then post **one combined comment** and clear or retain both keys atomically
strictly per [Section 4 Steps 4–5](#4-durable-cross-invocation-fencing) (never
assuming definitive settlement alone authorizes release without continuous exclusivity
and a fresh verified exact `S_expected` snapshot):

- Cover both blockers clearly (conflicts/rebase and unverified short SHAs + signing
  link).
- For each blocker label (`status/needs-rebase` and `status/needs-signed-commits`),
  only state that it is applied/present (and can be cleared on a subsequent triage run
  or by a maintainer once resolved) when that specific label is confirmed present by
  the post-persist fresh live `labels` read — state both are applied only if both are
  confirmed present, state only the confirmed one if only one is present, and omit
  label-applied wording altogether if neither is confirmed present. Likewise, mention
  draft status once using **neutral wording** (e.g. *"This PR is in draft"*) only
  when that fresh live read confirms `isDraft == true` (omitting draft-state wording
  if `isDraft == false`). Never claim this run moved the PR to draft or newly added
  any label unless request-specific transition attribution is proven.
- Embed **both** markers at the bottom:

```html
<!-- triage-prs:needs-rebase -->
<!-- triage-prs:needs-signed-commits -->
```

## Rule 5 — Clear resolved signed-commits flag

**Trigger:** an in-scope PR carrying `status/needs-signed-commits` where **every**
commit across all paginated pages has a valid GitHub-verified signature
(`signature.isValid == true` / `verification.verified == true`).

**Abstain if:** commit pagination is incomplete/truncated (including REST's 250-commit
ceiling), or the PR's complete live `labels` cannot be fetched.

**Action:** follow **Step 1** and **Step 2** of
[Blocker episode tracking](#blocker-episode-tracking) for
`status/needs-signed-commits` with live clearance predicate: every commit across all
paginated pages has a valid GitHub-verified signature. If any precondition is unmet,
abstain without removing the label or editing any comment, and report using Step 2's
exact categories.

**Do not:** mark the PR ready for review, edit any comment, or post any comment.

## Rule 6 — Investigate failed required CI gate and correlate flaky tests

The repository's single required status check is `ci / gate` (job `gate` in
`.github/workflows/ci.yml`), aggregating `gate.needs`:
`changes`, `lint`, `test-linux`, `test-windows`, `cross-compile`, `typescript`,
`licenses`, and `image`.

### 1. Target the current head and latest applicable attempt

1. Inspect workflow runs for `.github/workflows/ci.yml` (`name: ci`) matching the PR's
   live **`headRefOid`** (ignore older commits). Prefer `pull_request` runs and
   identify the **latest applicable run** and **latest attempt** (`run_attempt`).
2. **Wait for active reruns (bounded wait-and-recheck):** if any applicable `ci` run,
   attempt, or `gate.needs` job for `headRefOid` has status `queued`, `in_progress`,
   `waiting`, `pending`, or `requested`, do **not** comment on an earlier failed
   attempt. Process other non-waiting PRs first if helpful, then poll (e.g. every
   30–60s up to a bounded budget such as 10 minutes or a caller-specified cap). Once
   completed, re-read live `headRefOid` and the latest applicable run/attempt:
   - if `headRefOid` advanced, evaluate the new head within remaining budget;
   - if `gate` passed, take no Rule 6 action;
   - if `gate` failed, continue below;
   - if the wait budget expires while still active, defer Rule 6 and report it as
     deferred while active.
3. If the latest applicable `ci` run/attempt succeeded (`gate` passed), do nothing.
4. Proceed with investigation when the latest applicable run/attempt completed and
   `gate` concluded `failure`, `timed_out`, or `startup_failure`. If `gate` itself was
   `cancelled` with no active or newer passing run, or if the run is `action_required`
   (e.g., first-time fork contributor awaiting maintainer workflow approval), do not
   post a failure attribution comment — note conservatively in the run report only
   (and treat a `cancelled` `gate` as non-passing/inconclusive in Rule 7). If a
   completed non-`action_required` run has `gate` missing/unreported or concluding
   `neutral`, `stale`, or `action_required`, treat it as **unmatched / inconclusive**
   (report only; skip Rule 7).

### 2. Inspect `gate`, every non-passing `gate.needs` dependency, and available tests/logs

Paginate all jobs for the exact attempt
(`GET /repos/docker/docker-agent/actions/runs/{run_id}/attempts/{run_attempt}/jobs?per_page=100`).

First inspect the **`gate`** job record (`conclusion`, `steps`, job URL). Whenever
`gate` concluded `failure`, inspect **`gate`'s job log**
(`GET /repos/docker/docker-agent/actions/jobs/{gate_job_id}/logs`) to check for
**positive proof of `gate`'s dependency predicate**, requiring **all** of:

1. `gate` concluded **`failure`** (never `timed_out`, `startup_failure`, `cancelled`,
   `action_required`, `neutral`, `stale`, or missing), only its `Check results` step
   failed, and no other step in `gate` failed.
2. `gate`'s job log is available and complete (not expired, inaccessible, or
   truncated) and positively shows `Check results` ran the expected predicate ending
   with `jq -e '[.[] | .result] | all(. == "success" or . == "skipped")' <<< "$RESULTS"`
   (no altered or unrelated failing command), printed the complete `| job | result |`
   summary table (and/or `RESULTS` JSON) cleanly with no `jq`, `tee`, shell, or runner
   error output, and exited with **`exit code 1`**.
3. `Check results`'s recorded results account for **every** job in `gate.needs` with
   no unaccounted extra non-passing job, agree 1-to-1 with the attempt's recorded
   `gate.needs` job conclusions, and include **at least one** rejected
   non-`success`/non-`skipped` dependency.

If `gate` concluded `timed_out` or `startup_failure`, or **any** part of this positive
proof is missing, unavailable, truncated, contradictory, or inconclusive, classify
**`gate` itself** as **unmatched / inconclusive** (recording its conclusion, failed
step, missing-proof reason, and job URL) and **never** classify the run as
**known-flaky-only**.

Next account for **every** dependency in `gate.needs`. A dependency passes only when
its conclusion is `success` or `skipped`. Inspect **every** dependency whose
conclusion is **neither `success` nor `skipped`** (`failure`, `timed_out`,
`cancelled`, `startup_failure`, `action_required`, `neutral`, `stale`, or missing):

- **For `cancelled`, `timed_out`, `startup_failure`, `action_required`, `neutral`,
  `stale`, or missing/unknown dependencies:** always classify as **unmatched /
  inconclusive** with dependency name, exact conclusion (or missing), and job URL if
  present. Never omit a cancelled or inconclusive dependency when another job matched
  a flaky test. (For `timed_out` or `cancelled` Go test jobs, you may still inspect
  logs for clues like `panic: test timed out`, but keep the dependency **unmatched /
  inconclusive**.)
- **For Go test jobs with `conclusion == failure` (`test-linux`, `test-windows`):**
  - **Inspect and account for every step inside the job:** examine the job's complete
    `steps` list. If `steps` is missing, empty, has any step with
    `status != "completed"`, or contains zero non-`success`/non-`skipped` steps
    despite job `conclusion == failure`, classify the job as **unmatched /
    inconclusive**. Account for **every** step whose `conclusion` is neither `success`
    nor `skipped` (`failure`, `cancelled`, `timed_out`, `action_required`, `neutral`,
    `stale`, or missing):
    - Any non-`success`/non-`skipped` **non-`Test` step** (e.g., `actions/checkout`,
      `setup-go`, `Build`, `Upload test report`, `Test binary`, `Post ...`,
      `Complete job`, or any other step) is **always unmatched / inconclusive**
      (record the step name, exact conclusion, and job URL) and disqualifies
      `known-flaky-only` even if the `Test` step also failed on a known flaky test.
    - For the **`Test` step** (`name == "Test"`, running `task test-ci`) itself:
      require **exactly one** `Test` step with `conclusion == failure` (never
      `cancelled`, `timed_out`, or multiple failed `Test` steps). Fetch the job log
      (`GET /repos/docker/docker-agent/actions/jobs/{job_id}/logs`; with `gh api`,
      pass `--allow-escape-sequences`), strip ANSI codes and timestamp prefixes, and
      extract all failed **top-level** test names (`--- FAIL: TestName` with no `/`),
      failing subtests, package paths (`FAIL <pkg>`), and non-test failure clues
      (`WARNING: DATA RACE`, `panic: test timed out` / `test timed out after`,
      `[build failed]` / `[setup failed]`, compile errors, or runner/shell errors).
      If zero failing top-level test names are extracted or the `Test` step contains
      any failure signal not fully accounted for by exact extracted failing top-level
      test names (for example, a `FAIL <pkg>` line with no parsed failing test, a
      build/setup error, or an unattributed panic/timeout), classify that unaccounted
      failure as **unmatched / inconclusive**.
  - **Optional `go-test-<job>` artifact (`go-test.json`) — verify attempt provenance
    first:** GitHub's run artifacts API returns artifacts from **all attempts** with
    no `run_attempt` field. Use `go-test-<job>` **only** if not expired, its
    `created_at`/`updated_at` falls uniquely within the selected job's execution
    window (`started_at`..`completed_at`, matching its `Upload test report` step and
    overlapping no other attempt's job window for the same job name), and (when the
    log is available) failing test names agree with the selected job's log. Otherwise
    ignore the artifact and rely on the job log. The artifact supplements only the
    `Test` step and never excuses a failed non-`Test` step or unaccounted log failure.
- **For non-test jobs with `conclusion == failure` (`lint`, `cross-compile`,
  `typescript`, `licenses`, `image`, `changes`):** summarize the concrete failed
  step/check (e.g., `golangci-lint`, `Project cops`, `Check generated TypeScript SDK`,
  `Workflow invariants`) with its job URL.

### 3. Correlate exact test identifiers with open `flaky-test` issues

Fetch **all open issues** with the `flaky-test` label (paginated) and compare
extracted failed test identifiers against `scripts/ci-report-failures.sh`'s format:

1. **Automated test-level reporter keys (primary check):** compute lowercase hex
   SHA-256 of the **top-level Go test name alone** (no package path, no `/subtest`):
   `printf '%s' "$top_level_test_name" | shasum -a 256 | cut -d' ' -f1`, and match
   against `<!-- ci-main-failure-key: test:<sha256> -->`.
2. **Account for the reporter's three known limitations:**
   - **Test name hashed without package:** when package/file context is available on
     both sides, verify they refer to the same package/test. If the package clearly
     differs, do **not** match (classify as unmatched; optionally note the collision).
     If package context is missing on either side, qualify the match as **name-only
     (package unverified)**.
   - **Manual issues without reporter keys:** if no reporter key matches, check open
     `flaky-test` issues lacking a reporter key for an **exact** test identifier match
     (exact top-level test name or exact package + test name in title/body) with the
     same package-collision check. Never fuzzy-match on partial keywords.
   - **Job-level keys are too coarse:** never count
     `<!-- ci-main-failure-key: job:<job_name> -->` as a known-flaky match.
3. **Conservative handling of missing/inconclusive evidence:** if `gate` timed out,
   failed startup, or lacks positive dependency-predicate proof, if any `gate.needs`
   dependency is `cancelled`/`timed_out`/`startup_failure`/`action_required`/
   `neutral`/`stale`/missing, if a Go test job has missing/empty `steps`, any
   non-`success`/non-`skipped` non-`Test` step, or any unaccounted failure inside the
   `Test` step, or if logs/artifacts are expired, inaccessible, truncated, or have no
   parseable test identifiers (e.g., crash, build error, timeout without `--- FAIL:`,
   >10 failing tests without clear attribution), classify as **unmatched /
   inconclusive** and state what was missing. Never guess a flaky match.

### 4. Classify findings, preserve epistemic guardrails, and comment safely

Separate `gate` (when unmatched/inconclusive) and every non-passing `gate.needs`
dependency/step/test into clear buckets:

- **Matches open `flaky-test` issue(s):** failed test(s) from a completed Go test job
  (`conclusion == failure`, `Test` step `conclusion == failure`) matching an open
  `flaky-test` issue (link job URL and issue `#N`, noting package-verified vs.
  name-only / manual-issue match).
- **Unmatched / inconclusive failures:** `gate` itself when `timed_out`,
  `startup_failure`, or `failure` without positive `Check results` predicate proof;
  failed non-test jobs; any failed/non-`success`/non-`skipped` non-`Test` step inside
  `test-linux` or `test-windows` (or missing `steps` metadata); any unaccounted
  non-test failure inside the `Test` step; unmatched test failures; any
  non-`success`/non-`skipped` `gate.needs` dependency (`cancelled`, `timed_out`,
  `startup_failure`, `action_required`, `neutral`, `stale`, missing); and jobs with
  unavailable or incomplete evidence (link job URL, exact conclusion or failed step,
  and test names or missing-evidence note).
- **Mixed outcomes:** list both sections distinctly so neither hides the other.
- **Known-flaky-only classification bar (used by Rule 7):** classify a `ci / gate`
  failure as **known-flaky-only** *only* when **all four** conditions hold:
  1. `gate` itself is present in the completed latest attempt, concluded **`failure`**
     with only `Check results` failing (all other `gate` steps `success` or
     `skipped`), **and** `gate`'s complete job log provides **positive proof** (Step
     2) that `Check results`'s `jq -e` dependency predicate ran and rejected the
     relevant recorded `gate.needs` dependencies,
  2. **every** `gate.needs` dependency is accounted for in both the attempt jobs API
     and `Check results`'s recorded results with 1-to-1 agreement,
  3. **at least one** `gate.needs` dependency has a conclusion other than `success`
     or `skipped`, and
  4. **every** non-`success`/non-`skipped` `gate.needs` dependency is a completed Go
     test job (`test-linux` or `test-windows`, `conclusion == failure`) where:
     - `steps` metadata is non-empty and complete (`status == "completed"` for every
       step) and **every** non-`success`/non-`skipped` step inside the job is
       accounted for,
     - **exactly one** `Test` step (`name == "Test"`, running `task test-ci`)
       concluded `failure` and **every other step** in the job (`Build`, `Upload test
       report`, `Test binary`, setup/checkout/post steps, etc.) concluded `success` or
       `skipped` (zero other failed, cancelled, timed-out, or inconclusive steps),
     - **at least one** failing top-level test was extracted from the `Test` step's
       complete log, with zero unaccounted non-test failures (no build/setup errors,
       unattributed panics/timeouts, or `FAIL <pkg>` lines without parsed failing test
       names), and
     - **every** extracted failing test in that `Test` step has a verified open
       `flaky-test` match with complete evidence and no package collisions (zero
       cancelled/timed-out/startup-failed/missing/inconclusive dependencies and zero
       unmatched failures).

**Mandatory guardrails:**

- **Never** present a `flaky-test` match as proof the PR did not cause or worsen the
  failure (e.g., "matches open `flaky-test` issue #N; this may be a known flake, though
  it does not rule out a regression in this PR").
- **Never** claim an unmatched failure was caused by the PR (e.g., "no matching open
  `flaky-test` issue was found; needs investigation").
- **Never** convert a PR to draft based solely on CI failures, and **never** invent or
  add a CI-failure label.

**PR comment creation, deduplication, and same-attempt updates (report-only on standard GitHub):**

Embed this marker in every Rule 6 PR comment:

```html
<!-- triage-prs:ci-failure head=<head_sha> run=<run_id> attempt=<run_attempt> -->
```

- **Exact-attempt comment already exists (authored by a member of the verified
  `trusted_triage_authors` set with the same `head`, `run`, `attempt`):** **never post
  a second comment** for that attempt. Compare the newly computed substantive findings
  against the existing comment:
  - If substantive findings are unchanged (ignoring cosmetic wording/formatting), make
    **zero** writes.
  - **Never downgrade richer verified findings:** if previously parsed logs/artifacts
    later expired or transiently failed to load, do **not** replace verified test/job
    evidence with an "unavailable evidence" note.
  - **If substantive findings materially changed** (e.g. previously unavailable logs
    became readable, non-passing dependencies/steps/conclusions or failing tests
    changed, or flaky-test match / package-verification status changed): **abstain
    from editing in place (report-only on standard GitHub) and never post a duplicate
    comment.** Do **not** overwrite an existing comment unless the target
    API/deployment verifies an **API-enforced conditional update (CAS)** or **actual
    exclusive control over all possible editors through transmission** (not merely
    dedicated bot identity, pre-write `lastEditedAt`/`editor` checks, or a
    triage-side fence; plus durable pending-edit fencing `(pr, edit-comment,
    comment_id)` if non-CAS). Classify the skipped edit under **Untransmitted /
    skipped mutations** and report the updated substantive findings, existing comment
    URL/ID, and exact report-only reason in the run report.
- **No exact-attempt comment exists yet (initial or rerun create):**
  - **Same-head rerun deduplication:** if a prior comment authored by a member of the
    verified `trusted_triage_authors` set already carries `triage-prs:ci-failure` for
    the **same `head=<head_sha>`** (from an earlier run or attempt) and substantive
    findings are identical, skip posting.
  - **Required preconditions for creating a comment (fail closed):** requires **both**:
    1. Shared single-writer exclusivity in **durable-fenced mode** with a fresh
       **verified fence read** confirming no active
       `(pr, create-comment, ci-failure, head_sha)` fence, **and**
    2. A **positively verified stable cross-run `trusted_triage_authors` set**
       containing the positively resolved current authenticated actor.
    - Whenever either precondition is unmet (explicit stateless mode or unverified/
      missing `trusted_triage_authors` / current actor outside it), **abstain from
      posting**, classify under **Untransmitted / skipped mutations**, and include the
      full evidence-linked CI findings in the run report.
    - If an active `(pr, create-comment, ci-failure, head_sha)` fence exists (or fence
      verification fails), fail closed without posting and report **Pending operator
      reconciliation**.
    - When all preconditions hold, follow Section 4's persist-before-transmit
      protocol: revalidate live PR state (`state == OPEN`, `headRefOid`), CI attempt
      state (still latest completed applicable attempt, no active rerun or newer
      passing run), live comments (no duplicate appeared), and fresh verified fence
      state (`S_prev`, no existing blocking fence in scope); persist
      `(pr, create-comment, ci-failure, head_sha)` via a **verified fence write**
      (`N_prev → N_persist`, preserving unchanged out-of-scope keys) before
      transmitting; immediately after persisting and before transmitting, re-verify
      continuous single-writer exclusivity, compare the complete post-persist
      verified fence snapshot against `S_expected` (taking Section 4's halt path — do
      not transmit, do not clear, halt all remaining writes, report **Pending
      operator reconciliation** — on any exclusivity loss, fence-read failure,
      unexpected in-scope fence, nonce/attestation mismatch, or other snapshot
      mismatch), and revalidate those same live PR, CI attempt, and comment
      predicates (executing Section 4's safe verified fence release, preserving
      unchanged out-of-scope keys, **only** when exact `S_expected` is confirmed and
      a live non-fence predicate changed, failed, or could not be verified); then
      post **one** PR comment and clear or retain the fence strictly per
      [Section 4 Steps 4–5](#4-durable-cross-invocation-fencing) (never assuming
      definitive settlement alone authorizes release without continuous exclusivity
      and a fresh verified exact `S_expected` snapshot).

Example CI findings comment (mixed failure):

> 🔎 Required check `ci / gate` failed on [`abc1234`](<run_url>) (attempt 1):
>
> **Matches open `flaky-test` issue(s)** *(may be a known flake, not proof this PR is unaffected)*:
> - [`test-windows`](<job_url>): `TestExampleFlake` (`pkg/example`) — matches open issue #1234 (reporter key, package-verified)
>
> **Unmatched failure(s)** *(no matching open `flaky-test` issue found; needs investigation)*:
> - [`lint`](<job_url>): `golangci-lint` step failed
> - [`test-linux`](<job_url>): `TestOtherFailure` (`pkg/other`)
>
> <!-- triage-prs:ci-failure head=<head_sha> run=<run_id> attempt=1 -->

## Rule 7 — Gentle reminder on draft PRs after changes-requested review

Contributors sometimes move a PR to draft while addressing review feedback, push
fixes, and forget to click **Ready for review** afterward.

> **Standard-GitHub restriction (abstain when current terminal push timing cannot be
> proven):** on standard GitHub (using standard REST and GraphQL APIs alone),
> **abstain from Rule 7 reminders** (zero writes; do **not** claim unproven PRs as
> eligible). Standard GitHub does not provide genuinely authoritative, sufficiently
> fresh, complete event evidence proving current terminal push timing: GraphQL
> `Commit.pushedDate` is unsupported (`null`), `PullRequestCommit` and REST timeline
> `committed` expose no push timestamp, the PR timeline omits normal (non-force)
> pushes and carries no commit SHA on `HeadRefRestoredEvent`, and
> `GET /repos/{head_owner}/{head_repo}/events` is delayed (eventually consistent) and
> hard-capped at 300 repo-wide events / 90 days — so it **never proves** that no newer
> same-SHA push, force-push, or head deletion/restoration transition occurred. Do
> **not** invent unavailable sources or infrastructure and do **not** imply standard
> GitHub provides guarantees it lacks. Evaluate and act on Rule 7 **only** when a
> deployment actually provides genuinely authoritative, sufficiently fresh, complete
> event evidence meeting Condition 3 below.

**Trigger (all conditions must hold, using live review, complete paginated timeline,
and genuinely authoritative, sufficiently fresh, complete head-transition event
evidence):**

1. **Draft PR with live head branch:** live `state == OPEN`, live `isDraft == true`,
   and live `headRepository` / `headRefName` / `headRefOid` present (not deleted).
2. **Active changes-requested review cycle:** complete live paginated `reviews` show
   at least one reviewer whose latest decisive review state (`CHANGES_REQUESTED` /
   `APPROVED` / `DISMISSED`) is still **`CHANGES_REQUESTED`**. Apply Condition 3.4's
   conflict-first precedence rule to **both** per-reviewer decisive review ordering
   (every other decisive review by that reviewer strictly precedes their latest
   decisive review) **and** selection of the unique latest outstanding
   `CHANGES_REQUESTED` review `R_id` (every other outstanding `CHANGES_REQUESTED`
   review strictly precedes `R_id`). Confirm the authoritative event evidence spans
   the **entire current review cycle** cleanly from at or before `R_id` — proven
   either by an authoritative stream position at or before `R_id` without conflict,
   or by a verified comparable coverage-start upper bound `T_cov_latest <= T_review_earliest`
   (without conflict per Condition 3.4) — through its verified freshness
   watermark. Abstain if review pagination is incomplete, per-reviewer decisive
   review ordering or unique latest `R_id` cannot be proven without conflict per
   Condition 3.4, or event coverage has any gap or truncation across the current
   review cycle. *(Absent comparable timestamp bounds on `R_id` or other reviews do
   not independently disqualify when conflict-free verified authoritative ordering
   proves review ordering, coverage start, and every comparison involving `R_id`.)*
3. **Contributor pushed/updated the current head after the review (genuinely
   authoritative, sufficiently fresh, complete event evidence):**
   - **Disallowed / non-authoritative substitutes (never use):**
     - GraphQL `Commit.pushedDate` (`null`), `PullRequestCommit` (no push timestamp),
       REST timeline `committed` (`created_at: null`), ancestor push/force-push
       timestamps, Git commit `authoredDate`/`committedDate` (client-controlled; can
       be backdated or preserved across rebases/restores), PR `updatedAt` (changes on
       comments, labels, edits, or reviews), or CI workflow run timestamps.
     - **GitHub's delayed Repository Events API
       (`GET /repos/{head_owner}/{head_repo}/events`):** eventually consistent /
       delayed with no freshness watermark and capped at 300 repo-wide events / 90
       days. **Never** treat it — alone or combined with the PR timeline — as proving
       current terminal push timing or ruling out newer same-SHA pushes, force-pushes,
       or head deletions/restorations.
     - **Standard GitHub PR timeline alone:** omits normal (non-force) push
       timestamps, provides no commit SHA on `HeadRefRestoredEvent`, and lacks a
       cross-surface freshness guarantee against live `headRefOid` and all branch ref
       transitions.
   - **Required evidence bar (abstain if unmet; never invent sources or
     infrastructure):** require a genuinely authoritative, sufficiently fresh,
     complete server-side event source actually provided by the deployment that
     satisfies **all** of:
     1. **Complete coverage of all relevant head transitions and the current review
        cycle:** authoritatively records **every** head-branch ref transition for the
        exact `headRepository` and exact branch ref `refs/heads/<headRefName>` —
        **normal (fast-forward) pushes** and **force-pushes**
        (`HeadRefForcePushedEvent`) with exact resulting commit SHA, **head branch
        deletions** (`HeadRefDeletedEvent` / ref deletion) represented as verified
        **ref absence** (no resulting commit SHA), and **head branch
        restorations/recreations** (`HeadRefRestoredEvent` / ref creation or re-push)
        with exact resulting commit SHA — with untruncated history spanning from at
        or before `R_id` through the verified freshness watermark, consistent with
        the PR's complete paginated timeline (`HeadRefForcePushedEvent`,
        `HeadRefDeletedEvent`, `HeadRefRestoredEvent`, `ConvertToDraftEvent`,
        `ReadyForReviewEvent`) and live `reviews`.
     2. **Verified sufficient freshness:** provides a verified server-side freshness
        guarantee/watermark proving that **no newer unrecorded push, force-push,
        same-SHA push/round-trip, or head deletion/restoration** occurred after the
        latest observed event up through evaluation/revalidation.
     3. **Explicit accounting for head deletion and restoration:**
        - Inspect both the authoritative head-transition stream and the complete
          paginated PR timeline for `HeadRefDeletedEvent` and `HeadRefRestoredEvent`
          (and corresponding ref deletion/creation transitions).
        - **Head deletions represent ref absence (no resulting commit SHA):** a
          verified head deletion records verified **ref absence** and can **never**
          qualify as `E_term`. If the head branch is currently deleted (latest
          transition is ref absence with no subsequent restoration, or
          `headRepository`/head ref is unavailable), **abstain**. Every historical
          head deletion must have verified ref absence, complete accounting of
          subsequent transitions, and strict precedence before `E_term` per
          Condition 3.4; **abstain** otherwise.
        - Any head deletion and subsequent restoration/recreation after an earlier
          push or force-push **supersedes** that earlier push as the terminal
          transition — never carry forward a pre-deletion push timestamp.
        - **Head restorations require exact resulting-SHA attribution:** because
          GitHub's `HeadRefRestoredEvent` carries no commit SHA, **every**
          restoration requires authoritative attribution of its **exact resulting
          commit SHA**. A restoration establishes `E_term` **only** when positively
          attributed with exact resulting commit SHA matching live `headRefOid` (with
          no subsequent transition, subject to Condition 3.5, and verified comparable
          bounds for Condition 4 settling). Every other `HeadRefRestoredEvent` (not
          positively proven to be `E_term` itself) must have authoritative exact
          resulting-SHA attribution and strictly precede `E_term` per Condition 3.4.
          **Abstain** if any restoration lacks exact resulting-SHA attribution,
          consistent ordering/bounds, or complete accounting of subsequent
          transitions.
     4. **Verified comparable timestamp bounds and conflict-first precedence
        (canonical rule for all Rule 7 ordering checks and `E_term`):**
        - **Record-level verified comparable intervals `I_r` (preserving open/closed
          endpoints):**
          - **Never collapse a timestamp to a point** (`[t, t]`) **absent positive
            verified evidence of exactness** (exact instant resolution, zero rounding
            error, and zero clock uncertainty on a common reference timeline).
          - A timestamped record `r` from source `S` yields a verified comparable
            interval `I_r` on a common comparable reference timeline — retaining its
            exact **open or closed endpoint status** (`[a, b]`, `[a, b)`, `(a, b]`,
            `(a, b)`) — **only** when all three are positively verified:
            1. `S`'s **timestamp precision / resolution** (e.g. 1s, 1ms, 1µs);
            2. `S`'s **rounding / truncation semantics** (e.g. floor/truncation
               `[t, t + unit)`, ceiling `(t - unit, t]`, nearest-unit rounding
               `[t - unit/2, t + unit/2]`, or conservative `[t - unit, t + unit]`
               only when precision is verified and rounding direction is unknown);
               and
            3. **verified bounded clock uncertainty** (intra-service sync tolerance
               and inter-source clock skew relative to the common reference timeline,
               preserving endpoint openness/closedness when combined with rounding
               bounds).
          - If precision, rounding, or clock uncertainty cannot be bounded comparably
            for record `r`, `r` yields **no** verified comparable timestamp interval.
            Absent comparable bounds are **not** by themselves a conflict and do
            **not** disqualify an ordering check that a conflict-free verified
            authoritative order proves; however, **Condition 4 settling always
            requires verified comparable timestamp bounds** on `E_term`, current
            server time, and the freshness watermark.
        - **Per-event record consistency (`I_X_inter`) vs. conservative envelope
          (`[T_X_earliest, T_X_latest]`):**
          - For every event `X` involved in Rule 7 (decisive reviews, `E_term`, every
            other head transition `E_other`, `ConvertToDraftEvent`,
            `ReadyForReviewEvent`, author WIP comment creation and latest edit, prior
            trusted reminders, and settling endpoints), collect all positively
            correlated authoritative records `{r}` (abstain if record correlation is
            ambiguous/unattributable), and let `R_ver(X)` be the subset yielding
            verified comparable intervals `{I_r}`.
          - **Every verified record constraint applies (never let an overbroad
            envelope mask conflicts):** when `R_ver(X)` is non-empty, the
            intersection **`I_X_inter = ⋂_{r ∈ R_ver(X)} I_r`** **must be
            non-empty**, respecting open and closed endpoints: letting
            `L_X = max_r inf(I_r)` and `U_X = min_r sup(I_r)`, `I_X_inter` is
            non-empty **only** when `L_X < U_X`, **or** `L_X == U_X` with **every**
            record attaining `L_X` having a closed lower endpoint (`[L_X, ...`)
            **and** **every** record attaining `U_X` having a closed upper endpoint
            (`..., U_X]`). If `I_X_inter` is empty (e.g. `L_X > U_X`, or `L_X == U_X`
            with any open attaining endpoint such as `[t, t+1s)` and `[t+1s, t+2s)`),
            the verified records conflict → **abstain**.
          - For **settling (Condition 4)** and **positive timestamp-only separation**
            (never to hide conflicts), define the conservative envelope
            **`T_X_earliest = min_{r ∈ R_ver(X)} inf(I_r)`** and
            **`T_X_latest = max_{r ∈ R_ver(X)} sup(I_r)`** (for `E_term`, written
            `[T_push_earliest, T_push_latest]`).
          - When `R_ver(X)` is empty, `X` has no verified comparable timestamp
            constraint (`t_X` is unconstrained on the timestamp axis).
        - **Conflict-first precedence rule (`A` strictly precedes `B`):** applies
          uniformly to every ordering check in Rule 7 (per-reviewer decisive review
          ordering, unique latest `R_id` selection, `R_id` vs. `E_term`, every other
          head transition `E_other` vs. `E_term`,
          `ConvertToDraftEvent`/`ReadyForReviewEvent` vs. `E_term`, author WIP
          comment creation vs. `E_term`, author WIP comment latest edit vs. `E_term`
          independently, and prior trusted reminders vs. `R_id`):
          1. **Mandatory pre-branch conflict check (evaluated BEFORE either proof
             branch across ALL verified record constraints and ALL verified
             authoritative ordering relations — abstain on any conflict):**
             - All verified authoritative ordering relations and all verified
               comparable record intervals `{I_r}` across the PR's Rule 7 event set
               (including every event connected by verified ordering relations —
               comment creation, WIP comment edits, reviews, timeline events, and
               head transitions) must be **jointly satisfiable** — admitting real
               instants `t_X ∈ I_X_inter` for every event `X` with non-empty
               `R_ver(X)` (and unconstrained `t_X` when `R_ver(X)` is empty) such
               that `t_U < t_V` whenever verified authoritative ordering places `U`
               strictly before `V`, and `t_U == t_V` for any simultaneous/tied
               ordering claim.
             - Specifically, **abstain immediately before evaluating either proof
               branch** if:
               - any two authoritative orders/records disagree on relative order or
                 form a cycle;
               - any event `X` has empty `I_X_inter = ⋂_r I_r` (accounting for open
                 and closed endpoints);
               - for **any** pair `(U, V)` where verified authoritative ordering
                 places `U` strictly before `V` (directly or transitively) and both
                 have verified timestamp records, **`inf(I_U_inter) >= sup(I_V_inter)`**
                 — equivalently, **any** verified record `r ∈ R_ver(U)` and verified
                 record `s ∈ R_ver(V)` satisfy **`inf(I_r) >= sup(I_s)`** (because
                 then no `(t_U, t_V) ∈ I_U_inter × I_V_inter` can satisfy
                 `t_U < t_V`, catching closed, half-open, and open touching
                 boundaries as well as narrower verified records that an overbroad
                 envelope would mask); or
               - an authoritative order claims `U` and `V` are simultaneous/tied
                 while `I_U_inter ∩ I_V_inter` is empty (accounting for open and
                 closed endpoints).
             - *WIP comment edits in conflict checks vs. positive proof:* timeline
               creation order covers comment creation only and never authoritatively
               orders a later comment edit. However, **every** verified ordering
               relation involving a WIP comment edit — direct or transitive,
               relative to `E_term` or any other event (such as its comment
               creation, reviews, timeline events, other head transitions, or other
               edits) — participates in this Step 1 conflict check. Requiring a
               single verified shared authoritative order **directly covering both
               the edit and `E_term`** applies **only** to Step 2's positive
               order-only proof branch below.
          2. **Proof branches (evaluated ONLY after Step 1 finds zero conflicts):**
             `A` is unambiguously proven to strictly precede `B` **only** when:
             - **Authoritative ordering branch (positive order-only proof):** a
               single verified shared authoritative server-side/causal total order
               directly covers both `A` and `B` (for a WIP comment edit, directly
               covering both that edit and `E_term`; timeline creation order covers
               creation only) and places `A` strictly before `B` *(valid without
               comparable timestamp bounds on `A`, `B`, or both, provided Step 1
               found no conflict across all verified records and all verified
               ordering relations)*; **or**
             - **Strict comparable timestamp separation branch:** verified comparable
               bounds exist for both `A` and `B` and their conservative envelopes
               satisfy **`T_A_latest < T_B_earliest`** strictly (conservatively
               abstaining on touching or overlapping envelopes without conflict-free
               authoritative ordering).
          Whenever Step 1 detects any conflict or neither Step 2 proof branch holds,
          precedence is **contradictory or unproven → abstain** (reporting observed
          bounds/order and exact abstention reason separately from standard-GitHub
          freshness inability).
        - **Required terminal-transition proofs for `E_term` (all three must hold):**
          - **`R_id` strictly precedes `E_term`** per the conflict-first precedence
            rule above.
          - **Every other relevant head transition `E_other` in the review cycle
            strictly precedes `E_term`** per the conflict-first precedence rule
            above.
          - **`E_term` positively establishes the exact live `headRefOid`** via
            authoritative exact resulting-SHA attribution matching live `headRefOid`
            (required for normal pushes, force-pushes, and restorations; never a
            different SHA, never a head deletion / ref absence, and never a SHA-less
            restoration).
          - This ensures a force-push away and back to the same SHA, a non-force push
            after a force-push, or a head deletion and restoration to the same SHA
            advances `E_term` (and its settling bound `T_push_latest`) to the latest
            return/restoration transition.
     5. **Change/re-establishment relative to reviewed commit:** confirm
        `headRefOid != review.commit.oid`, **or** a `HeadRefForcePushedEvent` with
        `afterCommit.oid == headRefOid` strictly after `R_id` (per Condition 3.4) is
        the verified terminal transition `E_term` (a bare head delete/restore of the
        unchanged reviewed commit `review.commit.oid` without a newer commit or
        force-push does not qualify).
4. **Short settling period elapsed (always requires proven comparable timestamp
   bounds):** derive verified comparable timestamp intervals per Condition 3.4 for
   `E_term`, current server time, and the freshness watermark on a common comparable
   reference timeline (each with non-empty record intersection `I_X_inter`, and using
   conservative envelope bounds `T_push_latest = max_r sup(I_r)`,
   `server_time_earliest = min_r inf(I_r)`, and
   `freshness_watermark_earliest = min_r inf(I_r)`). Confirm at least **15 minutes**
   have elapsed:
   **`min(server_time_earliest, freshness_watermark_earliest) - T_push_latest >= 15 minutes`**
   (with the freshness watermark current through evaluation/revalidation; **abstain**
   if any of these three settling-endpoint bounds cannot be verified comparably, has
   conflicting records, or yields `< 15 minutes`). Also confirm no `ci` workflow
   run/attempt for `headRefOid` is currently active (`queued`, `in_progress`,
   `waiting`, `pending`, `requested`; run-level `action_required` awaiting fork
   approval is handled in Condition 6).
5. **No blockers, WIP signals, active blocker/reminder fences, or post-push
   draft/ready/head transitions:**
   - **Skip** if the PR has any of `status/blocked`, `status/in-progress`,
     `status/needs-design`, `status/needs-rebase`, or `status/needs-signed-commits`
     (including labels being added in this run).
   - **Skip** if the PR has `CONFLICTING` or `UNKNOWN` mergeability, any
     unverified/invalid commits (or incomplete commit pagination, including REST's
     250-commit cap), an unresolved ambiguous outcome in this run, or — when durable
     fencing is enabled or unverified — a fence-store verification failure or a
     blocking active fence:
     - *Initial evaluation and Step 1 (pre-persist):* **no** existing active
       `(pr, remove-label, blocker)`, `(pr, create-comment, blocker)`, or
       `(pr, create-comment, draft-ready-reminder)` fence may exist.
     - *Step 2 (post-persist, immediately-before-transmit):* compare the complete
       post-persist verified fence snapshot against exact expected snapshot
       `S_expected` (exact `N_persist`, this reminder's exact persisted key, zero
       unexpected in-scope fences such as `(pr, remove-label, blocker)` or
       `(pr, create-comment, blocker)`, and unchanged out-of-scope keys); take
       Section 4's halt path (do not transmit, do not clear, halt all remaining
       writes, report **Pending operator reconciliation**) on any exclusivity loss,
       fence-read failure, or snapshot mismatch.
   - **Skip / abstain on WIP signals:** skip if the PR title signals intentional
     draft/WIP (`WIP`, `[WIP]`, `DO NOT MERGE`, `[DNM]`). For any author comment
     explicitly indicating work is still in progress (abstain if comments/timeline or
     comment edit status — whether the comment was edited — cannot be fetched
     completely), apply Condition 3.4's conflict-first precedence rule
     **independently** to **both**:
     1. **comment creation** strictly preceding `E_term`, **and**
     2. **(if edited) latest edit** strictly preceding `E_term`: timeline creation
        order covers creation only and never authoritatively orders a later edit;
        include **every** verified ordering relation involving the edit (direct or
        transitive, relative to `E_term` or any other event such as comment creation,
        reviews, timeline events, head transitions, or other edits) in Condition 3.4
        Step 1's conflict check, and restrict the requirement for a single verified
        shared authoritative order **directly covering both the edit and `E_term`**
        strictly to Condition 3.4 Step 2's positive order-only proof branch.
     Each of creation and (if edited) latest edit may independently pass via
     **either** proof branch of Condition 3.4 — including a conflict-free verified
     authoritative ordering proof **without comparable timestamp bounds** (provided
     Step 1 found no conflict across all verified records and all verified ordering
     relations; absent comparable bounds are **not** independently disqualifying when
     verified authoritative ordering suffices).
     **Skip / abstain** if either check fails (any conflict under Condition 3.4 Step
     1, proven at or after `E_term`, or neither proof branch proves strict
     precedence).
   - **Skip / abstain on post-push or order-ambiguous draft, ready, or head-transition
     events** (abstain if the complete paginated timeline cannot be fetched):
     - **Draft/ready events:** every `ConvertToDraftEvent` and `ReadyForReviewEvent`
       on the live timeline must be proven to strictly precede `E_term` per Condition
       3.4 (skip/abstain otherwise; earlier events proven strictly before `E_term` do
       not block).
     - **Head transitions:** represent every `HeadRefDeletedEvent` / ref deletion as
       verified **ref absence** (no resulting commit SHA; never `E_term`) and require
       authoritative **exact resulting-SHA** attribution for every
       `HeadRefRestoredEvent` and qualifying terminal transition `E_term`. Every
       `HeadRefDeletedEvent` (or ref deletion) and every `HeadRefRestoredEvent`,
       `HeadRefForcePushedEvent`, or other head-branch ref transition **not positively
       proven to be `E_term` itself** must be proven to strictly precede `E_term` per
       Condition 3.4 (skip/abstain otherwise, or if any deletion lacks verified
       ref-absence attribution or any restoration/terminal transition lacks
       authoritative exact resulting-SHA attribution; timeline
       `HeadRefForcePushedEvent` or `HeadRefRestoredEvent` records positively proven
       to describe `E_term` itself with exact resulting-SHA attribution matching live
       `headRefOid` do not self-suppress).
6. **CI state check:**
   Eligible **only** when live CI state for `headRefOid` matches one of:
   - `ci / gate` passed (`success`),
   - no `ci` workflow run has started yet, or the latest applicable run is at
     run-level `action_required` (fork workflow approval pending; `gate.needs` jobs
     have not executed), or
   - a completed `ci / gate` run failed **known-flaky-only**, meeting **all four**
     conditions of Rule 6's
     [known-flaky-only classification bar](#4-classify-findings-preserve-epistemic-guardrails-and-comment-safely)
     (including positive `gate` `Check results` dependency-predicate log proof and
     full step-level accounting inside failing Go test jobs).
   **Skip** in all other CI states (active run/rerun; `gate` `timed_out`,
   `startup_failure`, `cancelled`, `neutral`, `stale`, `action_required`, missing, or
   lacking positive `Check results` log proof; any failed non-`Test` step or
   unaccounted failure inside a Go test job; or any unmatched, mixed, cancelled,
   timed-out, startup-failed, missing, or inconclusive `gate.needs` dependency). Never
   imply CI is green unless `ci / gate` passed.
7. **Deduplicate per review cycle:**
   - **Skip / abstain** if a comment authored by a member of the verified
     `trusted_triage_authors` set with
     `<!-- triage-prs:draft-ready-reminder review=<R_id> -->` already exists, **or**
     if any comment authored by a member of `trusted_triage_authors` carrying
     `triage-prs:draft-ready-reminder` is **not** proven to strictly precede `R_id`
     per Condition 3.4 (allowing either proof branch of Condition 3.4, including a
     conflict-free verified authoritative ordering proof without comparable timestamp
     bounds). Additional pushes within the same review cycle do not trigger another
     reminder.
   - If `trusted_triage_authors` is unverified (and authoritative terminal push timing
     was otherwise proven), do not post (comment creation is disabled) and note in the
     run report if any prior `triage-prs:draft-ready-reminder` comment exists whose
     author could not be verified.

**Action (requires verified authoritative, sufficiently fresh, complete head-transition
event evidence, verified durable pending-create fencing, and a verified stable
cross-run `trusted_triage_authors` set containing the current actor):**

- **Standard-GitHub / no qualifying authoritative head-transition source (always true
  on standard GitHub REST/GraphQL APIs alone):** **abstain from Rule 7 reminders**
  with zero writes, classify under **Untransmitted / skipped mutations**, do **not**
  report unproven PRs as eligible candidates, and disclose the standard-GitHub
  freshness/completeness restriction in the run report **separately** from per-PR
  abstentions.
- **Qualifying authoritative source provided, but a specific PR abstains** (missing
  verified comparable bounds for Condition 4 settling endpoints or for an ordering
  check lacking a conflict-free verified authoritative ordering proof; conflicting
  records or empty `I_X_inter` accounting for open/closed endpoints; conflict between
  verified authoritative ordering and any verified record constraint; unproven
  precedence; `< 15 minutes` elapsed against `T_push_latest`; current head deletion /
  ref absence, unverified head deletion, or restoration / terminal transition lacking
  exact resulting-SHA attribution): **abstain** with zero writes, classify under
  **Untransmitted / skipped mutations**, and report the observed bounds/order
  evidence and exact abstention reason **separately** from standard-GitHub freshness
  inability.
- **Conditions 1–7 all proven, but durable pending-create fencing or verified
  `trusted_triage_authors` (containing the current actor) is unavailable:** **abstain
  from posting**, classify under **Untransmitted / skipped mutations**, and report
  those proven-eligible draft PRs (with `review=<R_id>`, derived
  `[T_push_earliest, T_push_latest]` / ordering basis, and any CI caveat) in the run
  report.
- **Durable-fenced mode with verified `trusted_triage_authors` and qualifying
  authoritative head-transition event evidence:** execute the **Rule 7 live
  revalidation checklist** below (all non-fence Conditions 1–7) paired with the
  **stage-specific verified fence check** in Step 1 (pre-persist: no existing
  blocking fence in scope) vs. Step 2 (post-persist: exact expected snapshot match
  against `S_expected`, halting without clearing on any mismatch including any
  unexpected in-scope fence):

  **Rule 7 live revalidation checklist** (re-verifies all non-fence Conditions 1–7
  against fresh live state; fence checks are stage-specific in Steps 1–2 below):
  - **Live PR fields (Conditions 1 & 5):** `state == OPEN`, `isDraft == true`, live
    `headRepository` / head branch present (not deleted), unchanged `headRefOid`
    matching the evaluated pushed head, live `title` free of WIP/DNM signals (`WIP`,
    `[WIP]`, `DO NOT MERGE`, `[DNM]`), live `mergeable == MERGEABLE` (neither
    `CONFLICTING` nor `UNKNOWN`), and complete live `labels` free of
    `status/blocked`, `status/in-progress`, `status/needs-design`,
    `status/needs-rebase`, and `status/needs-signed-commits`.
  - **Complete paginated commit signatures (Condition 5):** recheck every commit on
    the PR (do **not** skip because `headRefOid` is unchanged — catches key/signature
    changes, head deletion/restoration, and force-push away and back to the same SHA;
    abstain on failed or truncated pagination, including REST's 250-commit cap).
  - **Complete live `reviews` (Condition 2):** re-verify per-reviewer decisive review
    ordering and the same unique latest outstanding `CHANGES_REQUESTED` review `R_id`
    via Condition 3.4, and confirm untruncated event coverage spans cleanly from at
    or before `R_id` through the fresh freshness watermark.
  - **Refreshed authoritative head-transition event evidence & complete paginated
    `timeline` (Conditions 3, 4 & 5):** refresh the authoritative head-transition
    stream through a fresh verified freshness watermark (never using GitHub's delayed
    Events API or the PR timeline alone) and complete paginated `timeline`; confirm
    head is not deleted (deletions represented as verified ref absence, never
    `E_term`; exact resulting-SHA attribution for every push, force-push,
    restoration, and `E_term`); recompute `E_term` and its verified comparable bounds
    `[T_push_earliest, T_push_latest]`; re-verify via Condition 3.4 that `R_id`,
    every other head transition `E_other`, and every `ConvertToDraftEvent` /
    `ReadyForReviewEvent` strictly precede `E_term` (catching any newer push,
    same-SHA push/round-trip, force-push away/back, or delete/restore to the same
    SHA, while non-self-suppressing timeline records positively proven to describe
    `E_term` itself); re-verify Condition 3.5; and recompute Condition 4's 15-minute
    settling window conservatively on verified comparable bounds
    (`min(server_time_earliest, freshness_watermark_earliest) - T_push_latest >= 15 minutes`).
  - **Complete live `comments` (Conditions 5 & 7):** re-verify every author WIP
    comment (abstain if comments or edit status are unavailable) passes Condition 3.4
    **independently** for creation and (if edited) latest edit, and confirm no
    duplicate trusted reminder for `review=<R_id>` and every prior trusted reminder
    strictly precedes `R_id` per Condition 3.4.
  - **Live CI status (Conditions 4 & 6):** confirm no active `ci` run/attempt for
    `headRefOid` and Condition 6 still holds.
  - **Bounds vs. ordering rule across both revalidation stages:** for every ordering
    check above, a conflict-free verified authoritative ordering proof satisfies
    Condition 3.4 **without requiring comparable timestamp bounds** (unless existing
    verified evidence conflicts under Condition 3.4 Step 1). Absent comparable
    timestamp bounds disqualify **only** Condition 4 settling endpoints (`E_term`'s
    `T_push_latest`, `server_time_earliest`, `freshness_watermark_earliest`) or an
    ordering check that lacks a conflict-free verified authoritative ordering proof.

  Follow these three steps:
  1. **Pre-persist revalidation & fence persist (no existing blocking fence):**
     immediately before persisting (while holding continuous single-writer
     exclusivity), perform a fresh **verified fence read** capturing complete
     snapshot `S_prev` (`N_prev`) and confirming **no existing** active
     `(pr, remove-label, blocker)`, `(pr, create-comment, blocker)`, or
     `(pr, create-comment, draft-ready-reminder)` fence (and no unresolved ambiguous
     outcome in this run), and run the complete **Rule 7 live revalidation checklist**
     above. If the verified fence read fails, **halt all remaining GitHub writes
     immediately** (**Untransmitted / skipped mutations** + **Pending operator
     reconciliation**). If any existing blocking fence is active, abstain without
     persisting or transmitting (**Untransmitted / skipped mutations** + **Pending
     operator reconciliation**). If any checklist check changed, failed, or could not
     be verified (for example: unavailable/stale/incomplete authoritative
     head-transition, timeline, review, comment/edit-status, or signature evidence;
     missing verified comparable bounds for settling endpoints or for an ordering
     check lacking a conflict-free verified authoritative ordering proof; any
     conflict under Condition 3.4 Step 1; unproven precedence; current head deletion
     or unattributed deletion/restoration; `mergeable == UNKNOWN`; WIP title/comment;
     or unmet 15-minute settling), abstain without persisting or transmitting
     (classify under **Untransmitted / skipped mutations**, reporting observed
     bounds/order and exact abstention reason separately from standard-GitHub
     freshness inability). Otherwise persist
     `(pr, create-comment, draft-ready-reminder)` via a **verified fence write**
     (`N_prev → N_persist`, preserving unchanged out-of-scope keys from `S_prev`,
     defining exact expected snapshot `S_expected`) before transmitting (on persist
     failure/ambiguity: halt remaining writes + **Pending operator reconciliation**).
  2. **Post-persist, immediately-before-transmit final revalidation (exact
     `S_expected` check):** immediately after persisting
     `(pr, create-comment, draft-ready-reminder)` at `N_persist` and before
     initiating transmission, re-verify continuous single-writer exclusivity, perform
     a fresh **post-persist verified fence read** comparing the complete post-persist
     fence snapshot against `S_expected`, and re-run the complete **Rule 7 live
     revalidation checklist** above (non-fence Conditions 1–7):
     - **Halt path:** if continuous single-writer exclusivity is lost (or cannot be
       positively verified), the post-persist verified fence read fails, or the
       complete post-persist snapshot differs from `S_expected` in **any** way —
       including any attestation/nonce mismatch with `N_persist`, missing or altered
       `(pr, create-comment, draft-ready-reminder)` fence, **any unexpected in-scope
       fence** (such as `(pr, remove-label, blocker)` or
       `(pr, create-comment, blocker)`), or any altered/added/removed out-of-scope
       key — do **not** transmit and do **not** clear/release the fence; **halt all
       remaining GitHub writes immediately**, classify the planned reminder under
       **Untransmitted / skipped mutations**, and report under **Pending operator
       reconciliation**.
     - **Safe verified fence release (allowed ONLY when exact `S_expected` is
       confirmed and a live non-fence predicate fails, changed, or is unverified):**
       if continuous single-writer exclusivity and complete snapshot equality with
       `S_expected` hold (never treating this own verified `N_persist` reminder fence
       as a blocking existing fence), and any check in the Rule 7 live revalidation
       checklist changed, failed, or could not be verified (including missing
       verified comparable bounds for settling endpoints or for an ordering check
       lacking a conflict-free verified authoritative ordering proof, any conflict
       under Condition 3.4 Step 1, unproven precedence, unmet 15-minute settling,
       stale/incomplete refreshed reads, `mergeable == UNKNOWN`, or live `title`
       gaining a WIP/DNM signal): definitively skip transmitting (classify under
       **Untransmitted / skipped mutations**, reporting observed bounds/order and
       exact abstention reason separately from standard-GitHub freshness inability)
       and execute Section 4's **safe verified fence release** (confirming exact
       `S_expected` at `N_persist`, then clearing **only**
       `(pr, create-comment, draft-ready-reminder)` via a verified fence write with
       fresh `N_next` while **preserving unchanged out-of-scope keys**; on
       exclusivity loss, snapshot mismatch, or release failure/ambiguity, do not
       force-clear, halt all remaining writes, and report **Pending operator
       reconciliation**).
  3. **Transmit & settle:** only when Step 2 confirms continuous exclusivity,
     complete snapshot equality with `S_expected`, and every check in the checklist
     still holds, post **one** gentle reminder embedding
     `<!-- triage-prs:draft-ready-reminder review=<R_id> -->` and clear or retain the
     fence strictly per [Section 4 Steps 4–5](#4-durable-cross-invocation-fencing)
     (never assuming definitive settlement alone authorizes release without
     continuous exclusivity and a fresh verified exact `S_expected` snapshot).
- **Never automatically mark the PR ready for review.**

Example reminder (when `ci / gate` passed):

> 👋 It looks like you pushed updates since the last review requesting changes, and
> this PR is still in draft. Whenever you're ready for another look, feel free to
> click **Ready for review** — or ignore this note if you're still working on it.
>
> <!-- triage-prs:draft-ready-reminder review=<review_id> -->

If `ci / gate` failed only on test(s) matching open `flaky-test` issue(s), add a brief
caveat so the comment never implies CI is green — for example: *"Note: `ci / gate` is
not green on the current head (the failure matches open `flaky-test` issue #1234)."*
(Append *"— see the CI note for details"* only when a confirmed Rule 6 CI comment
exists on the PR.)

## Execution order

At **startup**, separate **run-wide infrastructure verification** from
**operation-specific identity/capability gating**
([Execution modes and capability matrix](#3-execution-modes-and-capability-matrix) and
[Durable cross-invocation fencing](#4-durable-cross-invocation-fencing)):

- **Run-wide startup infrastructure checks:** acquire **shared single-writer
  serialization** and verify deployment fencing mode; when durable fencing is enabled
  or fencing mode cannot be positively verified, verify qualifying ABA-free backend
  guarantees and perform an initial **verified fence read** while holding the
  serializer. Any failure in these run-wide startup infrastructure checks keeps the
  entire run strictly read-only with **zero** GitHub writes across Rules 1–7.
- **Operation-specific startup identity and capability classification:** independently
  evaluate (a) comment-author trust (positively resolving the authenticated triage
  actor and verifying the stable cross-run `trusted_triage_authors` set containing
  it), (b) dedicated clearance identity (whether the authenticated actor is a
  positively verified dedicated non-human triage identity), (c) Rule 6 same-attempt
  comment-edit capability (report-only on standard GitHub), and (d) Rule 7
  authoritative, sufficiently fresh, complete head-transition event evidence
  availability (absent on standard GitHub REST/GraphQL APIs alone, causing Rule 7
  reminders to abstain). Failing these checks is **not** a run-wide startup
  infrastructure failure: each gates only its dependent operations per Section 3's
  capability matrix — unverified `trusted_triage_authors` disables PR comment creation
  and tightens Rules 2 & 4 draft guards without suppressing otherwise permitted Rule
  1, 2, and 4 additive label mutations, unguarded Rules 2 & 4 draft conversions, or
  (when a dedicated non-human triage identity is verified in durable-fenced mode)
  Rules 3 & 5 automated blocker clearances; separately, an absent or unproven
  dedicated non-human triage identity disables only Rules 3 & 5 automated blocker
  clearances; and unavailable authoritative head-transition event evidence disables
  only Rule 7 reminders.

Then execute:

1. **Read** live PR fields (paginating commits, files, labels, comments with authors,
   reviews, timeline events with actors — including `HeadRefForcePushedEvent`,
   `HeadRefDeletedEvent`, and `HeadRefRestoredEvent` — authoritative, sufficiently
   fresh, complete head-transition event evidence for Rule 7 only when provided by the
   deployment, and CI run/attempt jobs, step lists, and logs as needed; standard
   GitHub's delayed Events API does not qualify for Rule 7) plus the run-wide
   paginated list of open `flaky-test` issues if any PR needs CI correlation.
2. **Wait for active CI reruns (bounded):** process non-waiting PRs first if helpful,
   then poll active runs up to the bounded wait budget and re-read live `headRefOid`
   and the completed attempt (deferring Rule 6 if still active on expiry). If a
   critical-section mutex was released during CI polling, re-acquire it, perform a
   fresh **verified fence read** (when durable fencing is enabled or unverified), and
   re-read fresh live state before planning, writing, or classifying manual
   clearability.
3. **Decide** all planned mutations across Rules 1–7 in memory under shared
   single-writer exclusivity, honoring the capability matrix, both startup identity
   classifications (`trusted_triage_authors` and dedicated non-human triage
   identity), and active fences.
4. **Write with per-mutation revalidation and fail-closed fencing:**
   - Run-wide startup infrastructure failures permit **zero** GitHub writes
     (operation-specific identity/capability gating disables only dependent operations
     per Section 3).
   - Any mid-run exclusivity loss or verified fence read/write failure (at any point
     after startup infrastructure verification, **including before any GitHub write**)
     **halts all remaining GitHub writes immediately** without silently downgrading to
     stateless mode, accepting an empty replacement store, or claiming manual
     clearability.
   - Execute writes in the safe order defined in Step 4 of
     [Blocker episode tracking](#blocker-episode-tracking) (clearances → incremental
     label additions → draft conversion → fenced comment creates; Rule 7 draft
     reminders abstain on standard GitHub, and same-attempt CI comment edits are
     report-only on standard GitHub), revalidating live state and fences before each
     mutation (confirming no existing blocking fence in scope pre-persist) — and, for
     every fenced mutation, revalidating continuous exclusivity, comparing the
     complete post-persist fence snapshot with `S_expected` (halting without
     transmitting or clearing on any exclusivity loss, fence-read failure, unexpected
     in-scope fence, nonce/attestation mismatch, or other snapshot mismatch), and
     revalidating live PR non-fence predicates again immediately after persisting the
     fence and before transmitting (performing Section 4's safe verified fence
     release, preserving unchanged out-of-scope keys, **only** when exact `S_expected`
     is confirmed and a live non-fence predicate changed, failed, or could not be
     verified). After transmitting a fenced mutation, release or retain its fence
     strictly per [Section 4 Steps 4–5](#4-durable-cross-invocation-fencing) (never
     assuming definitive GitHub settlement alone authorizes release without
     continuous exclusivity and a fresh verified exact `S_expected` snapshot; halting
     remaining writes and reporting **Pending operator reconciliation** while
     preserving the settled GitHub outcome classification on lost exclusivity, read
     failure, snapshot mismatch, or failed/ambiguous clear). Skip every PR that needs
     nothing.

## Report

After the run, output a concise summary of what was evaluated and what changed:

- **Scope and execution mode:** scope used (`updated within <timeframe>` or
  `all open PRs`), execution mode (durable-fenced serialized writer, explicit
  stateless serialized writer with automated clearances and all comment creates
  disabled, **run-wide startup infrastructure read-only fallback with zero writes**,
  or **mid-run fail-closed halt** after startup infrastructure verification, including
  before any GitHub write), **both** independent startup identity classifications
  (comment-author trust: `trusted_triage_authors` verified with resolved actor in set
  vs. unverified/missing/actor outside it disabling PR comment creation and tightening
  Rules 2 & 4 draft guards; and clearance identity: positively verified dedicated
  non-human triage identity enabling Rules 3 & 5 automated clearance in durable-fenced
  mode even when `trusted_triage_authors` is unverified vs. non-dedicated/unverified
  actor disabling automated clearance), disclosure that same-attempt CI comment
  in-place edits are report-only on standard GitHub, disclosure that Rule 7 draft
  ready-for-review reminders abstain on standard GitHub because standard GitHub APIs
  cannot prove current terminal push timing (delayed/truncated Events API, missing
  normal-push timestamps and restoration SHAs), and count of open PRs inspected.
- **Write and attempt outcomes** (always keep all five categories from
  [Write outcome classification](#5-write-outcome-classification) strictly separate;
  for any fenced mutation in settled categories 1–3, post-transmit fence release
  defers strictly to [Section 4 Step 4](#4-durable-cross-invocation-fencing) —
  requiring continuous exclusivity and a fresh verified exact `S_expected` snapshot —
  and on lost exclusivity, read failure, snapshot mismatch, or failed/ambiguous clear,
  remaining writes halt and the un-cleared fence is also listed under **Pending
  operator reconciliation** while preserving the settled GitHub outcome category):
  - **Confirmed attributable mutations** (REST `201` / GraphQL `addComment` returning
    a newly created comment ID; REST `DELETE` `200`/`204` label removal — explicitly
    `none` if none completed).
  - **Settled idempotent / unverified-effect writes** (settled additive label requests
    confirming requested labels are present — explicitly distinguished from proven new
    additions; settled draft-conversion requests confirmed in draft state — always
    reported with neutral draft-state wording rather than proven new draft transitions
    unless request-specific attribution is proven; GraphQL `removeLabelsFromLabelable`
    successes reported strictly as settled/unverified without event-visibility
    attribution — never counted as confirmed attributable mutations or Cleared).
  - **Transmitted refusals and confirmed already-absent no-ops** (deterministic `4xx`
    / GraphQL pre-execution refusals; REST `DELETE` `404` — never including
    untransmitted mutations, and never counted as confirmed mutations or Cleared).
  - **Ambiguous / unconfirmed outcomes** (transmitted calls with unknown settlement;
    fenced targets retain their fence and appear under **Pending operator
    reconciliation**).
  - **Untransmitted / skipped mutations** (planned writes never transmitted to GitHub:
    pre-write revalidation changes, pre-persist active fences, post-persist live
    non-fence predicate changes/failures — noting safe verified fence release of only
    this mutation's key(s) after confirming exact expected snapshot `S_expected`
    while preserving unchanged out-of-scope keys, or halting + **Pending operator
    reconciliation** if exclusivity/snapshot check or release failed/was ambiguous —
    post-persist halt-path failures where exclusivity was lost, fence read failed, or
    the complete snapshot mismatched `S_expected` in any way including
    nonce/attestation mismatch, unexpected in-scope fence, missing/altered persisted
    key(s), or altered out-of-scope keys — never transmitting or clearing, halting
    all remaining writes, and reporting **Pending operator reconciliation** —
    pre-write fence-persist failures, run-wide startup infrastructure read-only
    fallback, mid-run halts, mode/capability/identity gating, report-only
    same-attempt CI comment edits, guards, or abstentions — never mixed into
    transmitted categories).
- **Rule 1:** PRs with settled additive `area/*` / `kind/*` (or `status/needs-triage`)
  label requests (reporting requested labels confirmed present — distinguishing
  settled additive responses from proven new additions).
- **Rules 2 & 4:** PRs with settled additive `status/needs-rebase` and/or
  `status/needs-signed-commits` label requests, settled draft-conversion requests
  (using neutral draft-state wording rather than claiming proven draft transitions
  unless request-specific attribution is proven), and confirmed posted blocker
  comments (noting skipped re-draft after author ready-for-review or unverified
  `trusted_triage_authors` guard, manually removed status labels left alone,
  unverified SHAs, and any blocker notes surfaced report-only when comment creation is
  disabled or blocked by active fences).
- **Rules 3 & 5 blocker clearance outcomes** (keep all GitHub outcome and clearability
  buckets strictly separate; if post-transmit fence release halts under
  [Section 4 Step 4](#4-durable-cross-invocation-fencing), preserve the settled GitHub
  outcome bucket and also list the un-cleared fence under **Pending operator
  reconciliation**):
  - **Cleared:** removals confirmed attributable to this run (REST `DELETE`
    `200`/`204` only; never GraphQL `removeLabelsFromLabelable` from event visibility
    alone; post-transmit fence release defers strictly to Section 4 Step 4, halting
    remaining writes and listing the un-cleared fence under **Pending operator
    reconciliation** while preserving **Cleared** on lost exclusivity, read failure,
    `S_expected` mismatch, or failed/ambiguous clear).
  - **Settled — already absent / unverified removal effect:** REST `DELETE` `404`
    already-absent no-ops, and GraphQL `removeLabelsFromLabelable` data successes
    without request-specific removal proof (eligible for post-transmit fence release
    only per Section 4 Step 4 — requiring continuous exclusivity and a fresh verified
    exact `S_expected` snapshot before clearing, and halting remaining writes +
    listing the un-cleared fence under **Pending operator reconciliation** while
    preserving this settled GitHub outcome on lost exclusivity, read failure,
    snapshot mismatch, or failed/ambiguous clear; never reported as Cleared).
  - **Clearable for manual removal:** *only* confirmed-resolved PRs meeting Step 2's
    strict reporting bar (complete live `state == OPEN`, complete live `labels` with
    status label present, resolved condition, and continuous single-writer exclusivity
    through evaluation and the classification decision — in durable-fenced mode after
    a fresh verified fence read confirming no active blocker fences, gated solely by
    lack of a positively verified dedicated non-human triage identity regardless of
    `trusted_triage_authors`; or in explicitly configured stateless mode with no
    unreconciled durable fencing, no startup read-only fallback, and no mid-run halt,
    disclosing the exact gating reason).
  - **Exclusivity / fence state unverified (not clearable):** any mode
    (durable-fenced, unverified, or explicit stateless) where continuous single-writer
    exclusivity was unavailable at startup (read-only fallback) or lost mid-run
    before/during evaluation, the fresh verified fence read, or the classification
    decision.
  - **Pending operator reconciliation:** active `(pr, remove-label, blocker)` or
    `(pr, create-comment, blocker)` fences, ambiguous outcomes in this run, fences
    left un-cleared when Section 4 Step 4 post-transmit release halted (listed
    alongside the preserved settled GitHub outcome), or durable-fence infrastructure
    / backend-qualification / read / write failures (startup or mid-run).
  - **Abstained due to incomplete / unverified evidence:** `UNKNOWN` mergeability,
    incomplete/truncated commits (including REST 250-commit cap), incomplete live
    `labels`, or failed live reads.
- **Rule 6 CI findings:** confirmed posted PR comments (excluding transmitted
  refusals, ambiguous outcomes, and untransmitted comments), grouping known-flaky
  matches with issue links, unmatched/cancelled/timed-out/startup-failed/inconclusive
  `gate` or `gate.needs` findings (including missing/inconclusive `gate` predicate
  proof, failed non-`Test` steps inside Go test jobs, missing job `steps` metadata, or
  unaccounted failures inside `Test`), mixed failures, unavailable/incomplete evidence,
  findings surfaced report-only because comment creation was disabled (explicit
  stateless mode or unverified `trusted_triage_authors`) or because same-attempt CI
  comment in-place edits are report-only on standard GitHub (including existing
  comment URL/ID), active `ci-failure` fences or fence failures awaiting operator
  reconciliation (including any un-cleared post-transmit fence halted under Section 4
  Step 4, listed alongside its preserved settled GitHub outcome), and PRs deferred
  while an active rerun exceeded the wait budget.
- **Rule 7 draft reminders** (keep these outcome and abstention buckets strictly
  separate; if post-transmit fence release halts under
  [Section 4 Step 4](#4-durable-cross-invocation-fencing), preserve the settled GitHub
  outcome and also list the un-cleared fence under **Active reminder fences awaiting
  operator reconciliation**):
  - **Confirmed posted reminders:** only when genuinely authoritative, sufficiently
    fresh, complete head-transition event evidence, verified comparable bounds /
    precedence, durable fencing, and verified `trusted_triage_authors` are all
    verified (include `review=<R_id>`, derived `[T_push_earliest, T_push_latest]` /
    ordering basis, and any CI caveat).
  - **Proven-eligible candidates (report-only):** PRs where authoritative evidence
    and verified comparable bounds/ordering prove Conditions 1–7, surfaced
    report-only solely because comment creation is disabled (explicit stateless mode
    or unverified `trusted_triage_authors`; include `review=<R_id>`, derived
    `[T_push_earliest, T_push_latest]` / ordering basis, gating reason, and any CI
    caveat).
  - **Active reminder fences awaiting operator reconciliation** (including any
    un-cleared post-transmit fence halted under Section 4 Step 4, listed alongside
    its preserved settled GitHub outcome).
  - **Standard-GitHub / source-capability abstention (inability to prove freshness or
    complete head transitions):** reported **separately** whenever no qualifying
    authoritative, sufficiently fresh, complete head-transition event source is
    provided (always true on standard GitHub REST/GraphQL APIs alone — delayed/capped
    Events API with no freshness watermark, missing normal-push timestamps, and
    SHA-less `HeadRefRestoredEvent`), with zero writes and never claiming unproven
    PRs as eligible.
  - **Per-PR timestamp-bound, ordering, and settling abstentions** *(reported
    **separately** from standard-GitHub inability to prove freshness/completeness
    when a deployment provides a qualifying authoritative head-transition source)*:
    for each abstained PR, report the derived verified comparable bounds
    (`[T_push_earliest, T_push_latest]`, and the compared event's bounds or settling
    bounds `server_time_earliest` / `freshness_watermark_earliest` where derivable)
    and/or authoritative ordering evidence observed, together with the specific
    reason for abstention (e.g. unverified/unbounded precision, rounding, or
    clock-skew uncertainty on settling endpoints or on an ordering check lacking a
    conflict-free verified authoritative ordering proof; empty multi-record
    intersection `I_X_inter` accounting for open/closed endpoints; conflict between
    verified authoritative ordering and any verified record constraint — including
    open/closed touching boundaries or narrower records masked by an envelope —
    abstained before either proof branch; unproven/ambiguous precedence relative to
    per-reviewer/latest review `R_id` selection, `R_id` vs. `E_term`, another head
    transition, `ConvertToDraftEvent`/`ReadyForReviewEvent`, author WIP comment
    creation or latest edit evaluated independently, or prior reminder; `< 15 minutes`
    elapsed between `T_push_latest` and
    `min(server_time_earliest, freshness_watermark_earliest)`; head currently
    deleted / ref absence, historical `HeadRefDeletedEvent` lacking verified
    ref-absence attribution, or `HeadRefRestoredEvent` / qualifying terminal
    transition lacking authoritative exact resulting-SHA attribution).
  - **Other Rule 7 skips:** intentionally re-drafted after `E_term`, WIP title or
    author WIP comment after `E_term`, active blockers, active CI, `gate` failure
    without positive predicate proof, Go test job with failed non-`Test` step or
    unaccounted `Test` failure, or already reminded in the current review cycle.
- **Skips / abstentions summary:** missing/lost exclusivity, fence verification
  failures, unverified `trusted_triage_authors`, `UNKNOWN` mergeability,
  truncated/unavailable data, pre-write freshness changes, standard-GitHub Rule 7
  source-capability abstention (reported separately from per-PR timestamp-bound,
  ordering, or settling abstentions), or ambiguous `kind/*` / `area/*`.

If nothing changed, say so explicitly — for an idempotent run over already-triaged
PRs, "no changes" is the expected and correct outcome.
