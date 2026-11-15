# PB Infra role architecture — revised plan

Planning only. No Cloud activation, resources, SQL execution, source changes or deployment are authorised by this revision. The complete revised technical blueprint is saved in Files as **Realtify_Backend_Blueprint_v2.md**; the original remains unchanged.

## PB Infra pilot
- Support Admin, Manager, Member and Owner in the role catalogue from the outset. Activate only Admin, Manager and Member for PB Infra; reject Owner assignments on the backend.
- Show only active roles. Apply current membership, role activation and project scope checks to every protected read and write; never rely on hidden controls or cached role claims.
- Proposed mapping: Admin handles organisation administration, Manager manages explicitly scoped projects and assignments, Member works on assigned projects/items/tasks. Confirm the detailed matrix before implementation.
- Keep documents, versions, storage objects and sensitive document activity assignment-only for every role. Admin and future Owner have no bypass. Explicit initial custodian assignment bootstraps access; subsequent grants require an authorised managing custodian.
- Protect role changes against self-elevation, inactive-role assignment, concurrent deactivation and loss of the last active Admin.
- Preserve existing project fields, Pre-Approval options/tasks, checklist generation, fictional-data labels and styling.

## Future architecture — not pilot features
- Owner activation uses the existing catalogue and a separately approved, audited activation-and-appointment transition. Owner gains organisation oversight, not automatic document access.
- Add branch/city units and separate branch management grants later through additive migrations. Manager scope remains distinct from organisation administration; Member and document restrictions remain intact.
- Keep tenant-keyed memberships ready for future multiple-organisation membership.

## Technical design
- Separate organisation_memberships, organisation_roles (activation configuration) and user_roles (assignments); never put roles on profiles/users.
- Checked transactions and database triggers validate active assignments; authorisation helpers join active configuration live. Serialize role-management changes on the organisation.
- Tenant-safe foreign keys, least-privilege grants, RLS and narrow checked mutation functions protect every collection. Document policies have no broad Admin/Owner/project-read alternative.
- Ship atomic audit enforcement with protected mutations, not as a later security retrofit.
- Integrate via the existing repository boundary, retaining the demo adapter. Database bundle logic must conform to existing TypeScript workflow rules.

## Implementation gates after explicit approval
1. Foundation/authentication and one-time trusted Admin onboarding.
2. Schema, four-role catalogue and PB Infra's three-role activation.
3. Membership, scope, role governance, RLS and audit safeguards.
4. Projects/checklists, scoped tasks and application tracking.
5. Private documents, explicit grants, versions and approved retention.
6. Existing UI integration, real authenticated negative tests and staged sign-off.

Owner activation and branch controls are outside these pilot gates. Publishing requires separate permission.

## Decisions still requiring approval
Detailed capability/governance matrix; strict document metadata visibility; initial custodian/recovery process; sign-in and invitations; file limits/types; retention; fictional versus supplied reference data; notifications; backup/residency needs. Role names, PB Infra activation and assignment-only file access are already settled.

No application tests or builds were run for this planning-only revision. Approval reviews the proposed design; no resources will be created until implementation is explicitly authorised and remaining blocking choices are settled.
