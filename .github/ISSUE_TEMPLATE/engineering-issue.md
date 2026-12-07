---
name: Engineering issue
about: Report a bug, propose an improvement, or track engineering research with evidence and acceptance criteria.
title: "[P?] "
---

<!-- Search existing issues first. Update a matching issue rather than duplicating it.
Priority: P0 critical, P1 high, P2 medium, P3 low, P4 future/research.
Use P? until assessed. Never include secrets, private trade/account data, or proprietary logs in public issues. -->

## 1. Problem description
<!-- Describe actual vs expected behavior, impact, and priority. -->

## 2. Verified evidence
<!-- Include reproducible steps, sanitized logs, relevant records, pinned code/commit links and dates. Separate verified facts from hypotheses; state missing evidence. -->

## 3. Root cause
<!-- Explain the confirmed cause with references, or explicitly mark it unknown/hypothesized. -->

## 4. Proposed solution
<!-- Recommend an approach and alternatives where useful. This is guidance, not a mandatory design. -->

## 5. Implementation scope
<!-- Affected components, dependencies, in-scope and out-of-scope work. -->

## 6. Acceptance criteria
- [ ] Expected behavior is measurable and verified.
- [ ] No unrelated regressions or scope changes.
- [ ] Review and runtime verification completed where applicable.

## 7. Testing requirements
- [ ] Add focused regression tests covering the reported behavior and relevant edge cases.
- [ ] Run applicable integration and full-suite tests; record results and commit SHA.

## 8. Implementation constraints
<!-- Security/privacy, compatibility, data migration, deployment or other restrictions. -->
- Work in an isolated branch and obtain review before merging.
- Issue creation is not implementation or deployment authorization.
- Do not modify unrelated behavior or historical data without approval.
- Distinguish code merged from runtime resolution.
