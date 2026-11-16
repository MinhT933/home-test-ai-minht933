# Lessons Learned --- OptiBot Take-Home Project

> A technical retrospective on building a Zendesk-to-Gemini File Search
> synchronization pipeline.
>
> **Scope:** Engineering lessons and follow-up improvements. This
> document is not a claim that every production scenario has been fully
> validated.

## 1. Project Overview

The project implements a Python-based workflow to:

1.  Fetch OptiSigns Help Center articles from the Zendesk API.
2.  Convert article HTML into Markdown.
3.  Index documents in an existing Gemini File Search Store.
4.  Detect content changes using stable article IDs and SHA-256 hashes.
5.  Synchronize changes through a Dockerized worker scheduled with
    GitHub Actions.
6.  Demonstrate a documentation-grounded chatbot response.

The repository also includes a separate SCIO system-design proposal
covering multi-tenancy, permissions, asset management, screen pairing,
and delivery planning.

## 2. What Went Well

### Stable identity and incremental synchronization

-   Used Zendesk article IDs as stable identifiers rather than relying
    on titles or filenames.
-   Compared content hashes to distinguish unchanged articles from
    changed content.
-   Designed update flows to upload replacement content before removing
    the previous remote document.
-   Added safeguards for ambiguous remote documents and legacy
    checkpoint reconciliation.

### Defensive design and tests

-   Included unit tests for first-time uploads, unchanged content,
    updates, partial failures, and repeated runs.
-   Treated missing or unverified checkpoint state cautiously instead of
    silently assuming an empty remote store.
-   Kept API credentials in environment variables and GitHub Actions
    secrets.
-   Documented the worker's setup, execution, and operational
    assumptions.

### System-design thinking

-   Separated account-level tenancy from team-level workspaces.
-   Considered role-based permissions together with folder-level access
    control.
-   Addressed concurrency for invitation quotas and one-time screen
    pairing.
-   Identified assumptions, implementation risks, and delivery-capacity
    constraints.

## 3. Challenges and Gaps

### 3.1 Docker-to-host filesystem permissions

**Observed:** A GitHub Actions run processing 396 articles reported 31
skipped and 365 failed because the container could not write temporary
checkpoint files under the mounted `/state` directory.

**Root cause:** The worker ran as a non-root user while the bind-mounted
directory was created with host-side permissions that did not allow that
user to write.

**Lesson:** A passing unit test and a successful Docker image build do
not validate bind-mount permissions at runtime.

**Better approach:**

-   Add a preflight check that writes and removes a temporary file in
    the mounted state directory.
-   Validate container UID/GID and host directory ownership explicitly.
-   Run the exact Docker command used by CI in an integration test
    before submission.

### 3.2 Zendesk API rate limiting

**Observed:** A later workflow run received HTTP 429
(`Too Many Requests`) when requesting Zendesk articles.

**Lesson:** External API availability and rate limits are part of the
application's operational contract.

**Better approach:**

-   Respect `Retry-After` when present.
-   Use bounded exponential backoff with jitter for retryable responses.
-   Set request timeouts and retry limits.
-   Preserve the previous valid state when a scrape fails partway
    through.

### 3.3 Gemini upload failures and uncertain outcomes

**Observed:** During follow-up testing, one document upload encountered
Gemini HTTP 400 with the message `Upload has already been terminated`.

**Lesson:** Upload errors require careful classification. A failed or
timed-out client request does not always prove that no remote side
effect occurred.

**Better approach:**

-   Distinguish permanent failures from retryable failures.
-   Reconcile remote documents before retrying an upload whose outcome
    is uncertain.
-   Use stable metadata and content hashes to identify equivalent remote
    content.
-   Avoid deleting the previous valid document until the replacement is
    confirmed usable.
-   Verify that retries cannot silently create duplicate remote
    documents.

**Status:** These are proposed hardening steps, not a claim that the
Gemini failure has been fully resolved.

### 3.4 End-to-end validation was not strong enough

**Observed:** The repository demonstrated a successful workflow with
approximately 30 unchanged documents, but later full-corpus runs exposed
integration and operational issues.

**Lesson:** `skipped` means the content was considered unchanged; it
does **not** mean those documents were freshly uploaded during that run.

**Better approach:** Demonstrate and record the complete sequence:

1.  Initial scrape and Markdown generation.
2.  First upload of a known small batch.
3.  Second run that correctly skips unchanged content.
4.  Change to one article and a successful delta update.
5.  Simulated upload failure with the previous document preserved.
6.  Successful checkpoint persistence and restoration across separate CI
    runs.

### 3.5 Requirement traceability

**Gap:** The assignment asked for counts of embedded files and chunks.
File-level counters were available, but a verified chunk count was not
demonstrated.

**Lesson:** Even when a managed service controls chunking internally, an
explicit requirement still needs an explicit answer.

**Better approach:**

-   Maintain a checklist mapping each assignment requirement to code,
    tests, and evidence.
-   Document API limitations precisely if a requested metric is
    unavailable.
-   Provide a clearly labeled alternative metric rather than implying
    full compliance.

### 3.6 Scope and time management

**Observed:** The implementation invested heavily in reconciliation,
checkpoint safety, and broader synchronization behavior, while full-path
integration validation remained incomplete.

**Lesson:** In a time-boxed take-home, a smaller, demonstrably reliable
solution is often stronger than a broader solution with unverified edge
cases.

**Better approach:**

-   Complete the minimum required happy path first.
-   Add one realistic failure-path test.
-   Freeze features before the deadline.
-   Reserve dedicated time for a clean-environment run and evidence
    capture.
-   Treat full-corpus scaling as an enhancement after the required
    smaller batch works reliably.

## 4. System-Design Lessons (SCIO)

The SCIO proposal explored multi-tenancy, membership, custom roles,
folder sharing, asset uploads, device pairing, and screen assignments.

**What to keep:**

-   Explicit tenant boundaries and server-side authorization.
-   Role permissions combined with resource-level grants.
-   Atomic operations for quota reservations and one-time pairing.
-   Clear separation between observed product behavior and design
    assumptions.

**What to improve:**

-   Map every requested product capability to **MVP**, **later phase**,
    or **out of scope**.
-   Call out less-developed functions explicitly, such as asset
    duplication, search, and detailed screen/file settings.
-   Define a concrete descoping plan if delivery estimates slip.
-   Leave realistic frontend capacity for integration, feedback, and
    rework.
-   Prioritize a thin end-to-end vertical slice over designing every
    subsystem at once.

## 5. Pre-Submission Checklist for Future Projects

-   [ ] Every mandatory requirement has a code location or a documented
    limitation.
-   [ ] Unit tests pass on the exact commit being submitted.
-   [ ] The application starts from a clean checkout using only
    documented steps.
-   [ ] Docker bind mounts and runtime permissions have been tested.
-   [ ] At least one end-to-end happy path succeeds with real
    integrations.
-   [ ] At least one meaningful failure/recovery path has been verified.
-   [ ] CI logs and exit codes match the actual application outcome.
-   [ ] Counters distinguish **added**, **updated**, **skipped**, and
    **failed**.
-   [ ] README links to evidence that demonstrates the stated behavior.
-   [ ] Unresolved limitations are disclosed rather than presented as
    completed features.
-   [ ] Features are frozen early enough to leave time for final
    validation.

## 6. Next Improvements (Not Yet Verified)

  -----------------------------------------------------------------------
  Priority                Improvement             Evidence of completion
  ----------------------- ----------------------- -----------------------
  P0                      Fix bind-mount write    CI worker can write and
                          permissions             persist checkpoint
                                                  files

  P0                      Add full-path           Clean run shows initial
                          integration smoke test  upload, skip, and one
                                                  update

  P1                      Add Zendesk 429         Controlled test
                          retry/backoff           recovers from
                                                  `Retry-After` response

  P1                      Reconcile uncertain     Repeated retries do not
                          Gemini upload outcomes  produce duplicate
                                                  documents

  P1                      Improve per-run         Logs show counts,
                          observability           failure categories, and
                                                  run status

  P2                      Clarify chunk-count     README explicitly
                          reporting limitations   addresses the requested
                                                  metric

  P2                      Tighten SCIO MVP and    Every requested feature
                          estimates               has a scope decision
  -----------------------------------------------------------------------

## 7. Key Takeaway

> **Build the smallest complete solution, prove that it works end to
> end, then expand its reliability and scope.**

The main lesson is not to avoid ambitious architecture. It is to balance
architectural safeguards with measurable delivery evidence---especially
when time is limited.

------------------------------------------------------------------------

*This retrospective distinguishes observed failures from proposed
improvements. It does not attribute any hiring decision to a specific
technical issue.*
