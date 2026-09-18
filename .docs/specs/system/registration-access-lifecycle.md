# System — registration-driven access lifecycle (who may log in)

> **owner:** System · **consumers:** all 6 personas (every login is gated by this) · **scope:** org (access derived from enrollment `status`; RLS-enforced) · **governing ADR:** _(pending `/architect`)_ · **covers:** GitHub #82; doc 1 §3 (member-system CSV seam) + doc 2 §Auth/onboarding (provisioned accounts, no minor self-registration); the "who may actually log in" deferral repeatedly punted by #77 and mislabelled `#58`

**Stage:** `/refine` ✓ → next is `/architect` (review — expected to record an ADR: the access-lifecycle model is architecturally significant).

**Related:** grant path = [csv-enrollment-import](csv-enrollment-import.md) (owns provisioning; lists withdrawal/de-enrollment as out-of-scope — **this item is that gap**). Sibling that *feeds* this = **per-session class configuration** (combined grade-bands — filed separately, not built here). Narrower sibling = **#58** (conversational-content access on withdrawal).

---

## Requirements (refined)

### User story
As the **System** (on behalf of BV coordinators/admins), I want portal access to follow the registration system's latest state — **granting** access when a person becomes `ACTIVE` and **revoking** it when they are no longer `ACTIVE` (mid-session withdrawal, or absent from the new-year registration) — so that only currently-enrolled participants can log in, and access **ends cleanly** ("access ended", not a broken screen) when enrollment ends.

### The rule that emerges (the model this item defines)
**Access follows the latest export's `ACTIVE` enrollment rows:**
- **≥ 1 `ACTIVE` row → access**, scoped to where the person is `ACTIVE` (center · session · class).
- **0 `ACTIVE` rows → no access** — a defined "access ended" state, never a broken chip or silent sign-in failure.

### Scope of this item (per refine decision — "define the model")
- **In scope now:** name the grant/revoke events, the access predicate, the annual-reset model, and the no-access experience — enough for `/architect` to record an ADR. The **Jan-2027 F3 pilot runs on a settled roster** (F3 registration settles ~mid-Sept 2026), so access is effectively static during the pilot: the pilot needs the *predicate* correctly gating provisioning + a clean no-access state.
- **Deferred (documented, built post-pilot):** the *automated* weekly-sync recompute job and the annual-reset job. Not needed for a settled Jan pilot; any removal during the pilot is a manual admin action.

### Grant / revoke events (the lifecycle)
| Event | Effect on access |
|---|---|
| New `ACTIVE` enrollment appears in a sync | Access live (grant path already implemented by `csv-enrollment-import`). |
| HS student (Gr9–Gr12) provisioned | Student login created (`students.user_id` set) — **grade-based today** (see open question 1). |
| Mid-session withdrawal → `CANCELLED`, no other `ACTIVE` row | Access **revoked** — "access ended". |
| `CANCELLED` here but `ACTIVE` in another session ("moved") | **Keeps** access, **re-scoped** to the new session. |
| Absent from the new-year registration (annual reset) | Access **revoked**. |
| Gr12 graduates out | Access **revoked**. |

### Annual reset (model only)
Each academic year all roles re-provision from the new registration: students roll up a grade, Gr12 graduates out, parents move with their child, teachers are reassigned (by Hari ji, ~mid-July). Access is recomputed wholesale from the new `ACTIVE` set. **Mechanism deferred** (no annual reset occurs during the Jan-2027 pilot).

### Acceptance criteria
1. **Access predicate is defined and documented:** access ⇔ the person has ≥ 1 `ACTIVE` enrollment row in the latest sync; scope of access = where they are `ACTIVE`. Zero `ACTIVE` → no access.
2. **`CANCELLED` is disambiguated** by whether an `ACTIVE` row exists elsewhere: *moved* (keeps access, re-scoped) vs *left/refund* (loses access). The predicate in AC-1 already yields this — this AC makes it explicit.
3. **No-access experience is defined:** a person with zero `ACTIVE` rows lands on a defined state (see open question 3), not the `Student · Org` broken chip and not a silent magic-link failure.
4. **#77's null-chip path is resolved:** a student with no active enrollment has **no access** under AC-1, so the `resolve_my_scope_labels()` `student`-branch-returns-null → "Org" fallback becomes unreachable in the normal case. (If a race can still leave an authenticated student with zero active enrollments, the chosen no-access state in AC-3 covers it.)
5. **Grade-scope of student access is stated** against the combined-class reality (open question 1): today only Gr9–Gr12 get logins; the brief records the current rule and flags the exception for a policy decision.
6. **Deferred mechanism is documented, not built:** the weekly-recompute and annual-reset jobs are described (trigger, cadence, revoke action) as post-pilot work, with the pilot's manual fallback named.

### Open questions for `/architect` → human (Pankaj ji, Thursday)
1. **Combined-class student eligibility** — in a combined class (e.g. `7,8,9`), is portal-login eligibility decided by **grade** (today: only Gr9–Gr12 get logins → the 7s/8s in that class get **no** login) or by **class placement** (all of `7,8,9` get logins because the class reaches high-school)? _Aruna's "highest-grade-in-session" instinct = the class-placement option. **Policy call.**_
2. **PENDING (registered, unpaid)** — access, or no access until `ACTIVE`? _**Open for Pankaj ji.**_
3. **No-access screen** — reuse the existing `/no-role` screen, or a dedicated "access ended" message (distinguishing "never had a role" from "enrollment ended")?
4. **Revoke timing** — on the next weekly sync (immediate) vs a grace period; and the *mechanism* (sync job vs manual admin action). Rule needs stating now; build deferred.
5. **HS access timing** (future annual cycles) — withhold student logins until registration settles (wk 5–6)? Not a pilot concern (Jan roster is settled), but part of the annual model.
6. **Dependency on class configuration** — `csv-enrollment-import` currently assumes **one grade = one class** (`(session, grade_band)` → exactly one class; >1 = error). Combined classes (F3 = 5 classes) break that assumption. Access scoping here must handle a student whose class spans grades — this is why **per-session class configuration** is the sibling feature that feeds this item.

### Priority
**POC-core to *define* (ADR-worthy); mechanism *deferred* post-pilot.** The Jan-2027 F3 pilot runs on a settled roster, so the automated grant/revoke jobs aren't needed to demo — but the *model* must exist so provisioning gates correctly and no-access is clean. Resolves the #77 null-chip deferral.

### Consumers (cross-persona)
All 6 personas — every login is gated by this predicate. Directly touches Student (login eligibility, the null-chip case) and Admin (the manual pilot removal path).

### Access scope
Org. Access is derived from enrollment `status` and enforced by RLS + the provisioning path; the service-role key stays server-side (`netlify/functions/`). Minors' data: the predicate governs whether a minor's guardians/teachers retain visibility after withdrawal — the revoke path must not orphan an audit trail (defer detail to `/architect`).

### Explicitly out of scope
- **Per-session class configuration** (combined grade-bands on the BV Portal) — the sibling feature that *feeds* this; filed separately, not built here.
- **The CSV import mechanism itself** — owned by `csv-enrollment-import` (the grant path).
- **Book distribution** — separate sibling (coordinator visibility; same `ACTIVE` source, different action).
- **Conversational-content access on withdrawal** — #58 (narrower).
- **Building the automated weekly-sync / annual-reset jobs** — deferred post-pilot (settled Jan-2027 roster).
