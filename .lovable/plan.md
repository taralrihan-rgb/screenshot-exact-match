# PB Infra multi-department approval workflow — implementation design

Assessment only. No application changes, Cloud activation, migrations, confidential document import or deployment are authorised. This extends the approved role architecture; new implementation requires approval and the source/security gates below.

## Assessment

Realtify is still an in-memory demo, not an implemented Cloud backend. Reuse its typed repository and store facade, project/requirement/task/application/document/activity models, validation and atomic bundle-generation behaviour. Preserve generic project type, location/Taluka/Village, stage, Pre-Approval selections and all four shared tasks. Existing work resets on reload today.

The current template selector uses generic project type, the repository is synchronous, and verification/document state is not sufficient for immutable authority-specific versions and audit. Extend these structures rather than introduce parallel models or services.

The complete assessment, proposed schema, migration/rollback approach, permission matrix and phase tests are in the accompanying v3 workflow design in Files.

## Pilot configuration

- **Town Planning:** Town Planning & Valuation Department, Assistant Director of Town Planning, Branch Sangli.
- **Mahanagarpalika:** Sangli-Miraj & Kupwad Municipal Corporation (Sangli); Kolhapur Urban Area Development Authority (Kolhapur).
- **Shared work types:** Building Planning; Revised Building Planning; Layout Tentative; Revised Layout Tentative; Layout Final; Part Occupancy; Full Occupancy; Compound Wall Permission.
- Exactly 2 departments, 3 authorities, 8 reusable work types and 24 authority/work-type links. No other authorities in the initial PB Infra configuration.
- Retain generic property type as a separate dimension. Department/authority are not location text; historical records receive no guessed selection.

## Source gate

The referenced **“PB Infra work” Word document with embedded screenshots is not present in available uploads**. Exact checklist transcription is blocked until it is supplied and visually inspected.

Preserve every visible source label and order; repeated numbering is not a ninth work type and pagination/count glitches do not justify fabricated or removed rows. Explicit additions: Fire NOC for Building Planning; Land record copy / part plan for Layout Tentative. Their authority scope and required/optional designation remain unconfirmed. Do not publish identical checklists for all authorities without confirmation.

## Proposed flow

1. Preserve existing creation fields; add department → filtered authority → applicable work type.
2. Clear only incompatible dependent selections and repeat dependency checks on the server.
3. Resolve an exact, published department/authority/work-type template binding; no generic-type or unconfirmed base fallback.
4. Create project, project scope, initial snapshot, copied requirements, existing Pre-Approval tasks and audit in one checked, idempotent transaction.
5. Start at Needs verification, Needs review, Not uploaded, no verification timestamp. Required designation can be unknown.
6. Return the committed bundle and refresh authorised details/checklist/task/dashboard reads together. Never generate on reads/reload/edit.
7. Missing template: proposed allow creation with explicit configuration-required state and zero invented rows. Later generation is an explicit previewed, audited, once-only action.
8. Master changes never alter existing work. Block authority/work-type changes until a safe preview-and-reconcile revision flow exists; preserve IDs, notes, assignments, completed work, evidence and history.

## Technical design

- Extend existing v2 projects and template tables. Add tenant-scoped department/authority/work-type catalogues and applicability joins; composite FKs prevent mismatched department/authority/work-type and cross-tenant links.
- Add immutable published template versions/items and exact version bindings. Explicit base reuse only after source confirmation; authority-specific drafts resolve to a frozen flattened version before publication.
- Add project checklist snapshots and status history; unique initial snapshot and item keys prevent duplicates. Stable requirement IDs survive future reconciliation through revision membership records; removed work is archived, never silently deleted.
- Add tenant/caller request UUID + payload-hash idempotency. Same-key retries return one committed project; changed payload conflicts. Concurrent template publication pins one complete immutable version.
- Separate document upload state, version-specific internal verification and application disposition. Registered metadata never creates uploaded_at. Replacement evidence starts unreviewed; official approval is never inferred.
- Evolve the existing repository to async scoped reads/mutations, preserve the demo adapter and useStore facade, and use existing TanStack Query/server functions. No parallel persistence contracts, new government integration, notifications or branch module.
- Keep tenant/project composite references, active assignee checks, optimistic row versions, narrow grants/RLS and atomic server-derived audit. Published templates/source lineage cannot be deleted underneath snapshots.

## Permissions

Admin, Manager, Member active; Owner reserved/inactive and absent from pilot role selectors. Roles remain separate from profiles and are validated live, server-side.

Proposed: Admin organisation project/configuration management; Manager explicitly scoped project management; Member own assigned checklist/task work. Admin-only catalogue/template publication by default, pending detailed matrix approval. No self-elevation, inactive-role assignment or loss of last Admin.

**Every role needs explicit document assignment AND project membership** for document metadata, versions, files and sensitive activity. No Admin/Owner bypass. Creation names an initial custodian transactionally; later grants require a managing custodian with existing access. Recovery is verified reassignment, not an implicit download right. Internal verification authority requires approval; uploading never makes a user a verifier.

Private versioned storage, signed-URL expiry caveat, protected exports and audited deletion/retention remain mandatory. No confidential documents before authenticated negative tests and recovery verification.

## Migration and rollback

Inventory actual Cloud schema/migration history after approval; reuse equivalent structures. Start with backup and restore checkpoint, then additive catalogues/version/snapshot references with nullable legacy dimensions. Preserve real legacy IDs/progress/history and freeze their current checklist as legacy provenance; do not import demo fixtures into PB Infra production.

Validate count/hash/relationship backfills before constraining them. Keep missing data unknown and inconsistent records for review. New public tables require explicit least-privilege grants before RLS/policies. UI cutover happens only after transactions/security tests pass.

Rollback disables new approval creation and restores a compatible app version while retaining all additive data. No destructive DROP/CASCADE or silent deletion of new projects. Restore drills cover database AND private file objects; RPO/RTO, residency, retention and actual Cloud recovery capabilities must be agreed/verified.

## Small phases and tests

1. Source and permissions sign-off: inspect Word screenshots and confirm per-authority mappings/designations.
2. Cloud security foundation: existing role/tenant/project/document policy gates; test self-elevation, inactive Owner, last Admin, cross-tenant access, audit atomicity.
3. Catalogues/templates: assert exact 2/3/8/24 configuration; reject incompatible/cross-tenant references, draft bindings and published edits.
4. Atomic creation/snapshots: exact copied version/defaults; missing-template state; concurrent idempotency; failure rollback; publication race; no refresh duplicates.
5. UI integration: department filtering, valid work-type preservation, all existing stages/Pre-Approval/tasks; immediate dashboard/checklist consistency and persisted reload.
6. Documents/history: version-specific reviews; null upload time without file; failed uploads; cross-project references; unassigned Admin/Manager/Member direct metadata/file/API denial; revocation/expiry.
7. Safe reconciliation only after explicit approval: retained stable IDs, archived removed completed work, preserved evidence/history and stale-write rejection.
8. Security/recovery sign-off: full existing tests/lint/automatic build evidence, real authenticated end-to-end checks, direct API/storage negative tests, scoped export and isolated restore drill. Publishing remains separately authorised.

## Approval boundaries and unresolved choices

Approve this design before implementation. Blocking items: missing Word source/authority mappings, capability and verifier/publication matrix, sign-in/invitation/bootstrap, custodian recovery, file limits/retention and confidential-data security gates. Recommended default: preserve projects with an explicit configuration-required state when no template exists.

Confirm later: unique project names, business timezone, RPO/RTO/residency, immediate-revocation expectations, and whether simultaneous approval work types eventually need separate approval cases. No such new entity is introduced now.

No app tests or builds were executed for this assessment; no migration or source change was made. Approval does not waive source/security gates or permit automatic deployment.
