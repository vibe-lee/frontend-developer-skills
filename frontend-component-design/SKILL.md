---
name: frontend-component-design
description: Design or build a reusable frontend component with clear state, data flow, and interactions. Use when asked to create or reorganize a UI component in an existing application.
---

# Frontend component design

Fit the component into the existing design system and state architecture. Use frontend-accessibility for a focused accessibility audit.

## Inputs

Use the requested UI behavior, screenshots or design, component library, framework version, existing patterns, data source, and target devices. Ask for missing visual or interaction requirements only when they change implementation.

## Workflow

1. Identify the component's responsibility, public props or inputs, emitted events, and where state should live. Avoid coupling it to unrelated screens.
2. Define normal, loading, empty, error, disabled, and partial-data states that the feature actually needs.
3. Reuse existing tokens, primitives, and data-fetching conventions. Choose native controls before custom interaction code where possible.
4. Implement the smallest coherent component and verify keyboard behavior, responsive layout, and state transitions with the project's tools.
5. Document the public interface and show a representative usage example. Report visual checks actually performed and missing device coverage.

## Decision checks

- Define controlled versus internal state and who owns asynchronous loading, errors, and retries.
- Specify interaction states that a consumer can observe; do not create states the feature cannot reach.
- Verify layout and behavior at representative viewport sizes and with keyboard input before claiming completion.

## Output and connections

No external service is required for local code. A design file connection is optional when the user supplies one; configure it through the host app. In chat, provide a component contract and code based on supplied context, marking unverified framework details. Do not claim a visual match without rendering or screenshot evidence.
