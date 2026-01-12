# Baseplate Frontend Constitution

<!--
SYNC IMPACT REPORT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Version: 1.0.0 (NEW)
Status: Ratified 2026-01-12
Rationale: Initial constitution creation for Vue.js frontend with focus on code quality,
           testing standards, UX consistency, and performance requirements.

Principles Defined:
  1. I. Type Safety & Code Quality (TypeScript + linting)
  2. II. Test-First Development (Unit + Integration + E2E)
  3. III. Component Reusability (Composable, Documented Components)
  4. IV. Consistent User Experience (Design System + Accessibility)
  5. V. Performance & Observability (Metrics + Optimization)

Templates Updated:
  ✅ spec-template.md - aligned with Vue.js component-driven approach
  ✅ plan-template.md - updated technical context for frontend stack
  ✅ tasks-template.md - component-based task organization

Follow-up: None pending
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
-->

## Core Principles

### I. Type Safety & Code Quality

Type safety is non-negotiable. All code MUST be written in TypeScript with strict mode enabled. No `any` types allowed without explicit justification. All Vue.js components MUST:

- Define explicit prop types and emit events with TypeScript
- Use script setup with `<script setup lang="ts">`
- Maintain strict ESLint rules (configured by project)
- Pass pre-commit linting checks before committing code
- Include JSDoc comments for public APIs and complex logic

**Rationale**: Prevents runtime errors, improves IDE autocomplete, enables safe refactoring, and documents component contracts.

### II. Test-First Development (NON-NEGOTIABLE)

Tests MUST be written before implementation. Red-Green-Refactor cycle strictly enforced:

1. Write failing tests (unit, integration, or E2E as appropriate)
2. Get user approval on test expectations
3. Verify tests actually fail
4. Implement feature to make tests pass
5. Refactor while tests remain green

Test coverage MUST meet minimum thresholds: Components ≥80%, Services ≥85%, Utils ≥90%. Unit tests for logic, integration tests for component interactions, E2E tests for critical user journeys.

**Rationale**: Ensures code correctness, enables confident refactoring, catches regressions, and documents expected behavior.

### III. Component Reusability & Composability

Components are the foundation. All reusable logic MUST be extracted into:

- **Vue Components**: Presentational and container components in `src/components/`
- **Composables**: Stateful logic in `src/composables/` following Composition API patterns
- **Utilities**: Pure functions in `src/utils/`

Each component MUST include:
- Clear prop definitions with types
- Documented emit events
- Storybook stories demonstrating usage
- Unit tests for logic

Avoid prop drilling—use composables for cross-component state when possible. Document all public APIs in README blocks.

**Rationale**: Increases code reuse, reduces duplication, simplifies testing, enables parallel development.

### IV. Consistent User Experience & Accessibility

All UI MUST follow the established design system. Consistency across screens prevents user confusion and reduces support burden:

- Use only approved components from the design system library
- Validate color contrast meets WCAG AA standards (minimum 4.5:1 for text)
- All interactive elements MUST be keyboard accessible (tab order, enter/space triggers)
- Form inputs MUST have associated labels and clear error messages
- Loading, empty, and error states MUST be designed and implemented for every view

Accessibility is not optional—screen reader support, ARIA labels, and semantic HTML are required.

**Rationale**: Ensures product works for all users, meets legal compliance, reduces support volume, improves user satisfaction.

### V. Performance & Observability

Performance directly impacts user experience. All implementations MUST:

- Keep bundle size minimal: Component code + templates ≤50KB (gzipped)
- Lazy load routes and heavy components
- Use virtual scrolling for lists >100 items
- Monitor Core Web Vitals: LCP ≤2.5s, FID ≤100ms, CLS ≤0.1
- Log errors and key user actions for debugging and analytics
- Profile components during development (React DevTools/Vue DevTools)

Performance regressions trigger automatic blocking of PRs. Every feature MUST measure and report performance impact.

**Rationale**: Slow apps lose users. Observability enables fast debugging. Measurements prevent performance decay over time.

## Technology Stack Requirements

**Language & Framework**:
- Vue.js 3.x with Composition API (required)
- TypeScript 5.x+ with strict mode
- Recommended UI Framework: [TBD - e.g., PrimeVue, Vuetify, Headless UI]

**Development**:
- Vite for bundling (required)
- Vitest for unit testing
- Playwright or Cypress for E2E testing
- Storybook for component documentation

**Code Quality**:
- ESLint with strict configuration
- Prettier for formatting (non-negotiable)
- Pre-commit hooks enforce quality gates

**Deployment & Integration**:
- Backend: Baseplate API (../baseplate repository)
- API communication: Axios or Fetch with interceptor middleware for auth, errors, observability

## Development Workflow & Quality Gates

All code MUST pass these gates before merging:

**Pre-commit** (automatic):
- ESLint with no warnings
- Prettier formatting compliance
- TypeScript compilation (no errors)

**Before PR**:
- All tests passing locally
- New tests added for changed code
- Performance impact measured (if feature modifies bundle or rendering)

**During Review**:
- PR reviewer confirms tests exist and pass
- Accessibility checklist completed (contrast, keyboard nav, labels)
- No unexplained `any` types or `@ts-ignore` comments
- Bundle size impact documented

**CI/CD**:
- Tests run on all platforms (minimum: Linux)
- Bundle size report generated
- E2E tests run on critical paths
- PR blocked if any gate fails

**Release**:
- Changelog updated with user-facing changes
- Version bumped (semver)
- Performance baseline recorded

## Governance

The constitution supersedes all other practices. Violations require documented justification in code review with complexity tracking.

**Amendment Procedure**:
1. Open issue or PR proposing change
2. Document rationale and impact on templates
3. Update constitution.md
4. Regenerate all dependent templates
5. Merge with documentation of version bump

**Versioning Policy**:
- MAJOR: Principle removals or fundamental redefinitions (breaking change)
- MINOR: New principle or material expansion of existing principles
- PATCH: Clarifications, wording, typo fixes

**Compliance Review**:
All PR reviews MUST verify one or more principles were followed (not just code style). Maintainers link PRs to relevant principles in review comments.

**Version**: 1.0.0 | **Ratified**: 2026-01-12 | **Last Amended**: 2026-01-12
