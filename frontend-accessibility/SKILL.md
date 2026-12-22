---
name: frontend-accessibility
description: Audit and improve accessibility of a frontend interaction or component. Use when asked to check keyboard navigation, focus, names, semantics, contrast, or assistive-technology behavior.
---

# Frontend accessibility

Find barriers users can encounter in the actual interaction. Automated checks help, but do not replace keyboard and assistive-technology review.

## Inputs

Use the component or page, intended interaction, browser or device target, screenshots if relevant, and existing accessibility requirements.

## Workflow

1. Trace the user's task through focus order, keyboard actions, visible feedback, and error recovery.
2. Check native semantics first, then accessible names, roles, states, and relationships. Use an established pattern for custom widgets only when native controls cannot provide the behavior.
3. Inspect contrast, zoom, reduced motion, and responsive behavior where they affect this component.
4. Run the project's accessibility tooling when available and manually exercise the critical path. Record tool findings separately from manually observed behavior.
5. Make focused fixes and rerun the affected checks. State which assistive technologies, browsers, or devices were not tested.

## Decision checks

- For each barrier, describe the user task, input method, observed failure, and expected behavior.
- Verify focus placement and restoration for overlays and dynamically inserted content where relevant.
- Report automated results, keyboard checks, and assistive-technology checks separately; absence of automated findings is not conformance.

## Safety rule

Do not claim whole-site or WCAG conformance from one component, one automated scan, or an unrendered snippet.

## Output and connections

Local code and a browser are sufficient; no external service is required. In plain chat, review supplied markup and interaction details, but do not claim WCAG conformance from a snippet. Use [W3C's ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/) for current pattern guidance.
