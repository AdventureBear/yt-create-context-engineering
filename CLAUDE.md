# 🚀 Unified Development Style Guide

## 📋 Project Overview & Context

This guide establishes consistent patterns for modern applications using TypeScript and best practices. Always review project documentation before starting tasks and maintain awareness of architecture decisions.

### Project Awareness & Context
- **Always read the requirements file specified in PROJECT-SPECIFIC CONFIGURATION** at the start of a new conversation to understand the project's architecture, goals, style, and constraints
- **Check `TASK.md`** before starting a new task. If the task isn't listed, add it with a brief description and today's date
- **Use consistent naming conventions, file structure, and architecture patterns** as described in the requirements file
- **Follow established project patterns** and existing code conventions rather than introducing new approaches

---

## 🎯 PROJECT-SPECIFIC CONFIGURATION

### Current Project: Idea-to-Video Workflow App
- **Requirements File**: `INITIAL.md` - Contains user stories, technical architecture, and implementation phases
- **Implementation Priority**: Phase 1 (Core Creation Workflow) → Phase 2 (Content Enhancement) → Phase 3 (Optimization & Analysis)
- **Tech Stack**: Next.js 15 App Router, Prisma + SQLite, Zod validation, Server Actions
- **Key Architecture**: Many-to-many relationships with junction tables, no JSON storage for normalized data, AI prompt-based style system
- **Development Flow**: Use specialized commands `/analyze-requirements`, `/design-schema`, `/generate-prp` for feature development
- **Project-Specific Patterns**: See `examples/api-integration-patterns/style-prompt-system.ts` for AI prompt patterns and `examples/api-integration-patterns/source-normalization.ts` for source management

*Note: Update this section for each new project by replacing the current project details with new project requirements.*

---

### Core Development Philosophy

#### KISS (Keep It Simple, Stupid)
Choose straightforward solutions over complex ones whenever possible. Simple solutions are easier to understand, maintain, and debug.

#### YAGNI (You Aren't Gonna Need It)
Avoid building functionality on speculation. Implement features only when they are needed, not when you anticipate they might be useful in the future.

#### Design Principles
- **Dependency Inversion**: High-level modules should not depend on low-level modules. Both should depend on abstractions
- **Open/Closed Principle**: Software entities should be open for extension but closed for modification
- **Single Responsibility**: Each function, class, and module should have one clear purpose
- **Fail Fast**: Check for potential errors early and throw exceptions immediately when issues occur

## 🏗️ Next.js 15 Architecture

### Server Component Pattern (REQUIRED)

Every `page.tsx` file MUST follow the server component pattern with data fetching and client component delegation. See `examples/api-integration-patterns/server_component_pattern.ts` for the complete implementation.

### Code Organization

```
app/route/
├── page.tsx              # Server Component (data fetching)
├── components/           # Client Components (interactivity)
│   ├── RouteHeader.tsx
│   ├── RouteFilters.tsx
│   ├── RouteTable.tsx
│   ├── RouteGrid.tsx
│   ├── RouteActions.tsx
│   ├── EmptyState.tsx
│   └── RouteContent.tsx  # Orchestrates all components
├── lib/
│   ├── types.ts         # Type definitions
│   ├── utils.ts         # Utility functions
│   └── constants.ts     # Constants and configuration
└── __tests__/           # Tests mirroring structure
    ├── page.test.tsx
    └── components/
        └── RouteContent.test.tsx
```

### Import Conventions
- Use **absolute imports** for cross-module references via tsconfig paths
- Use **relative imports** for intra-feature components
- Prefer **named exports** for utilities and reusable components
- Use **default exports** for page components and main module exports

### Architecture Principles

1. **NO useState/useEffect in page.tsx**
2. **NO 'use client' in page.tsx**
3. **Data flows: Server → Client via props**
4. **Keep page.tsx under 30 lines**
5. **Use Suspense for loading states**
6. **NO Sidebar imports in page.tsx or route components**
7. **NO layout wrapper divs in page.tsx or route components**

## 📁 File & Naming Conventions

### Directory & File Names
- **Directories**: `kebab-case` (e.g., `user-profile/`)
- **React Components**: `PascalCase.tsx` (e.g., `UserProfile.tsx`)
- **Utilities**: `camelCase.ts` (e.g., `formatDate.ts`)

### Component Naming
- **Page Components**: `page.tsx` (no 'use client')
- **Orchestrator**: `RouteContent.tsx` (manages all state)
- **Header**: `RouteHeader.tsx` (title, actions, view toggles)
- **Filters**: `RouteFilters.tsx` (search, filters, sorting)
- **Display**: `RouteTable.tsx` or `RouteGrid.tsx`
- **Actions**: `RouteActions.tsx` (CRUD operations)
- **Empty States**: `EmptyState.tsx`

### Export Conventions
Prefer named exports for utilities and components, use default exports for page components. See `examples/api-integration-patterns/export_conventions.ts` for examples.

## 🎯 TypeScript Rules

### Type Safety
Use explicit typing for all component props and interfaces. Align interfaces with database schema using null for nullable properties. See `examples/api-integration-patterns/typescript_patterns.ts` for comprehensive examples.

### Object Property Manipulation
Override properties with proper types instead of using delete operator on typed objects. Reference `examples/error-handling-patterns/object_manipulation.ts` for correct patterns.

## 📊 Data Flow Architecture

### Server Data Functions
Implement server-side data fetching in dedicated functions with proper error handling. See `examples/api-integration-patterns/server_data_functions.ts` for practical patterns and `examples/api-integration-patterns/server_fetch_purity.ts` for transformation architecture.

### Client State Management
Initialize client state with server data and use derived state patterns. Handle data updates with simple refresh strategy. Reference `examples/api-integration-patterns/client_state_management.ts`.

## 🛡️ Database Protection Rules (CRITICAL)

### Absolute Rules
1. **NEVER** run database migrations without explicit permission
2. **ALWAYS** use `--create-only` flag first
3. **ALWAYS** show the complete migration SQL before applying
4. **NEVER** proceed if migration shows warnings about data loss
5. **ALWAYS** check existing data before making changes
6. **ALWAYS** ask permission for any schema changes
7. **ALWAYS** suggest safer alternatives to preserve data
8. **ALWAYS** remind about backups before changes

### Migration Workflow
Follow the safe migration workflow in `examples/api-integration-patterns/database_migration_workflow.md`.

## 🎨 UI & Styling Guidelines

### Tailwind CSS Standards
Use Tailwind for all styling with consistent patterns and modern approaches. See `examples/cli-interface-examples/tailwind_patterns.ts`.

### Modal Design Patterns
Follow modern modal patterns with proper z-index layering and responsive design. Reference `examples/cli-interface-examples/modal_patterns.ts`.

### Accessibility Requirements
Maintain WCAG AA compliance with high contrast ratios (4.5:1 for normal text) and semantic HTML. See `examples/cli-interface-examples/accessibility_patterns.ts`.

## 🔧 Development Tools

### Tech Stack
- **Framework**: Next.js 15 with App Router
- **Language**: TypeScript (strict mode)
- **Styling**: Tailwind CSS
- **UI Components**: Shadcn/UI, Radix UI, Lucide React
- **Database**: Prisma ORM
- **Validation**: Zod schemas
- **State Management**: Zustand (global), React Hook Form (forms)
- **Testing**: Jest + React Testing Library

### Validation with Zod
Implement comprehensive validation schemas for all data types. See `examples/api-integration-patterns/zod_validation.ts`.

### Server Actions
Create server actions with proper validation, error handling, and revalidation. Reference `examples/api-integration-patterns/server_actions.ts`.

## 🧪 Testing & Quality

### Test-Driven Development (TDD)
1. **Write the test first** - Define expected behavior before implementation
2. **Watch it fail** - Ensure the test actually tests something
3. **Write minimal code** - Just enough to make the test pass
4. **Refactor** - Improve code while keeping tests green
5. **Repeat** - One test at a time

### Testing Requirements
- **Minimum 80% coverage** on new code
- **Required test cases**: Expected case, edge case, error case
- **Testing tools**: Jest + React Testing Library
- **Test location**: `__tests__/` or colocated with features
- **Test organization**: Keep test files next to the code they test

### Testing Best Practices
- Use descriptive test names that explain the behavior being tested
- Test edge cases and error conditions, not just happy paths
- Use proper setup and teardown with beforeEach/afterEach
- Mock external dependencies appropriately
- Focus on testing behavior, not implementation details
- **Always create tests for new features** (components, functions, API routes, etc.)
- **After updating any logic**, check whether existing tests need updates and modify them accordingly

See `examples/testing-strategies/testing_patterns.ts` for comprehensive testing examples and `examples/testing-strategies/api_testing.ts` for API testing patterns.

### Error Handling
Implement comprehensive error handling with user feedback. Create custom error classes for different domains and use proper error boundaries. See `examples/error-handling-patterns/comprehensive_error_handling.ts`.


## ⚡ Performance & Best Practices

### React Optimization
Use memoization for expensive operations and callbacks. Reference `examples/api-integration-patterns/react_optimization.ts`.

### Component Size Guidelines
- **Small Components**: 20-50 lines (Header, Filters, Actions)
- **Medium Components**: 50-100 lines (Table, Grid, Card)
- **Large Components**: 100-200 lines (RouteContent orchestrator)
- **Maximum**: Never exceed 300-400 lines (break into smaller components)
- **Functions**: Keep individual functions under 50 lines with single responsibility

### File Organization Limits
- **Never create a file longer than 500 lines of code**
- **If approaching file limits, refactor by splitting into modules**
- **Organize code into clearly separated modules** grouped by feature or responsibility

### App Router Param Handling (Critical)
Use React's `use()` hook for params in Next.js 15, never destructure at top level. See `examples/api-integration-patterns/app_router_params.ts`.

## 🚀 Deployment & CI/CD

### Git Workflow & Branch Strategy
- **main** - Production-ready code (protected)
- **develop** - Integration branch for features  
- **feature/** - New features
- **fix/** - Bug fixes
- **docs/** - Documentation updates
- **refactor/** - Code refactoring

### Commit Message Format
```
<type>(<scope>): <subject>

<body>

<footer>
```

Types: feat, fix, docs, style, refactor, test, chore

Example:
```
feat(auth): add two-factor authentication

- Implement TOTP generation and validation
- Add user settings for 2FA preferences
- Update login flow to handle 2FA

Closes #123
```

### Pre-commit Requirements
- Run `eslint --fix` and `prettier --write`
- Run `npm test -- --bail`
- Type check with `tsc --noEmit`

### GitHub Actions Workflow
Reference the complete CI/CD workflow in `examples/cli-interface-examples/github_actions_workflow.yml`.

### Package.json Scripts
See recommended scripts in `examples/cli-interface-examples/package_scripts.json`.

## 📝 Task Management & Workflow

### Before Starting Work
1. **Review the requirements file specified in PROJECT-SPECIFIC CONFIGURATION** for architecture and goals
2. **Check TASK.md** for current tasks - add new tasks with date if not listed
3. **Follow consistent patterns** from existing codebase
4. **Understand project context** before making changes

### During Development
- **Never assume missing context** - ask questions if uncertain
- **Never delete or overwrite existing code** unless explicitly instructed or part of a task from `TASK.md`
- **Always confirm file paths and module names** exist before referencing them
- **Comment non-obvious code** and ensure everything is understandable to a mid-level developer

### After Completing Work
1. **Mark completed tasks** in TASK.md immediately after finishing
2. **Add discovered sub-tasks** or TODOs to TASK.md under "Discovered During Work" section
3. **Update tests** if logic changed
4. **Update README.md** when new features are added, dependencies change, or setup steps are modified
5. **Run full test suite** before committing


## 🔒 Security Guidelines

### Environment Variables
- Use `.env.local` for development secrets
- Prefix client variables with `NEXT_PUBLIC_`
- Never commit secrets to version control
- Validate all inputs with Zod schemas

### API Security
Always validate API inputs with proper error responses. See `examples/api-integration-patterns/api_security.ts`.

## 📚 Documentation Standards

### Code Comments
Focus on explaining why, not what. Use JSDoc for exported functions. Reference `examples/cli-interface-examples/documentation_standards.ts`.

### Documentation Principles
- Every module should have a clear purpose statement
- Public functions must have complete JSDoc documentation  
- Complex logic should have inline comments with reasoning
- **When writing complex logic**, add an inline comment explaining the why, not just the what
- Keep README.md updated with setup instructions
- Document architectural decisions and trade-offs
- **Update README.md** when new features are added, dependencies change, or setup steps are modified

### JSDoc Standards
```typescript
/**
 * Calculates user permissions based on role and context
 * 
 * @param user - User object with role information
 * @param context - Permission context (e.g., 'edit', 'delete', 'create')
 * @param resourceId - Optional resource ID for resource-specific permissions
 * @returns boolean indicating if user has permission
 * 
 * @example
 * ```typescript
 * const canEdit = hasPermission(currentUser, 'edit', 'post-123');
 * if (canEdit) {
 *   // Allow editing
 * }
 * ```
 */

---

## 🎯 Quick Reference Checklist

### Project Workflow
- [ ] Read the requirements file specified in PROJECT-SPECIFIC CONFIGURATION at start of new conversation
- [ ] Check TASK.md before starting work, add new tasks with date
- [ ] Follow consistent patterns from existing codebase
- [ ] Mark completed tasks in TASK.md immediately after finishing
- [ ] Add discovered sub-tasks to "Discovered During Work" section

### Architecture & Structure
- [ ] Server components for data fetching, client components for interactivity
- [ ] Follow directory structure: `page.tsx` + `components/` folder
- [ ] Keep functions under 50 lines, files under 500 lines
- [ ] Apply KISS and YAGNI principles - choose simple solutions

### Code Quality & Types  
- [ ] Use TypeScript with explicit types and null for database fields
- [ ] Validate all data with Zod schemas
- [ ] Handle errors gracefully with try/catch and user feedback
- [ ] Write tests first (TDD) - expected case, edge case, error case
- [ ] Update existing tests when logic changes

### UI & Accessibility
- [ ] Ensure WCAG AA contrast ratios (4.5:1 for normal text)
- [ ] Use semantic HTML with proper ARIA attributes
- [ ] Test keyboard navigation and screen reader compatibility

### Database & Security
- [ ] Never run database migrations without permission
- [ ] Always revalidate paths after data mutations
- [ ] Validate all inputs and sanitize outputs
- [ ] Use environment variables for sensitive data

### Performance & Optimization
- [ ] Use `use()` hook for App Router params, don't destructure
- [ ] Memoize expensive operations with useMemo/useCallback
- [ ] Implement proper loading states and error boundaries

### Development Workflow
- [ ] Run lint, typecheck, and tests before committing
- [ ] Write meaningful commit messages with proper format
- [ ] Document complex logic and architectural decisions
- [ ] Keep components focused on single responsibility
- [ ] Update README.md when features/dependencies/setup changes

### AI Behavior Rules
- [ ] Never assume missing context - ask questions if uncertain
- [ ] Never delete/overwrite existing code unless explicitly instructed
- [ ] Always confirm file paths and component names exist before referencing
- [ ] Only use known, verified packages and APIs