---
name: student-perks
description: Help students, teachers, and schools find and claim verified free software licenses, cloud credits, and campus perks in the right order without wasting expiry windows or violating non-commercial rules.
---

# Student Perks Claim Helper

Use FreeStack's dedicated education catalog (`74` programs) to show students and educators what their school email or ID unlocks. Strictly read-only.

## How to query

1. **With MCP:** Call `freestack_list_student_perks` with `audience` (`student`, `teacher`, or `school`) and optional `query`. Call `freestack_get_offer` for exact eligibility, duration, and restrictions.
2. **Without MCP:** Fetch `/api/education.json` or `/offers/edu-<id>.md`.

## Claim-order rules

1. **Proof first:** Remind the user to keep their active school email, dated student ID or enrollment letter, and GitHub account linked to that school email ready.
2. **Renewable annual licenses first:** Prioritize long-running desktop software and developer tools (such as 1Password, Zed Student Pro, Autodesk, or Altium Designer Student Lab) that renew while enrolled.
3. **Hold fixed-clock credits:** Warn before activating 6-month or 12-month cloud credits if the project is not ready to deploy yet.
4. **Flag non-commercial limits:** Nearly all education perks forbid commercial production use. Suggest switching to `credit_card="no"` and `commercial_use="yes"` ongoing tiers if a school project turns into a paid product.
5. **Watch data retention:** Point out any restriction stating that expired organizations or student plans may disable or remove stored data.
