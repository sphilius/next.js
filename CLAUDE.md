# CLAUDE.md - AI Assistant Guide for Next.js Development

**Last Updated:** November 17, 2025
**Repository:** Next.js - The React Framework
**Version:** v15.4.0-canary.50
**Primary Branch:** canary

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Workflows](#development-workflows)
4. [Testing Guidelines](#testing-guidelines)
5. [Code Conventions](#code-conventions)
6. [Common Tasks](#common-tasks)
7. [Important Patterns](#important-patterns)
8. [Gotchas & Pitfalls](#gotchas--pitfalls)
9. [Tools & Commands](#tools--commands)
10. [Decision-Making Framework](#decision-making-framework)

---

## Repository Overview

### What is Next.js?

Next.js is the official React framework for production web applications, developed by Vercel. It provides:

- **Server-Side Rendering (SSR)** - Dynamic page generation on each request
- **Static Site Generation (SSG)** - Pre-rendered pages at build time
- **Incremental Static Regeneration (ISR)** - Update static pages after deployment
- **App Router** - Modern routing with React Server Components
- **Pages Router** - Classic file-based routing
- **API Routes** - Serverless function endpoints
- **Middleware** - Edge runtime request/response manipulation
- **Built-in Optimizations** - Images, fonts, code splitting, and more

### Technology Stack

| Category | Technology | Version | Purpose |
|----------|-----------|---------|---------|
| **Frontend** | React | 19.0.0 | UI framework |
| **Language** | TypeScript | 5.8.2 | Type-safe development |
| **Bundlers** | Webpack | 5.98.0 | Primary bundler |
| | Turbopack | (canary) | Next-gen Rust bundler |
| | Rspack | 1.3.9 | Alternative Rust bundler |
| **Compiler** | SWC | 1.11.24 | Rust-based transpiler |
| **Package Manager** | pnpm | 9.6.0 | Required package manager |
| **Monorepo** | Turbo | 2.3.3 | Task orchestration |
| | Lerna | 4.0.0 | Workspace management |
| **Testing** | Jest | 29.7.0 | Unit/integration tests |
| | Playwright | 1.48.0 | E2E browser tests |
| **Linting** | ESLint | 9.12.0 | Code quality |
| | Prettier | 3.2.5 | Code formatting |
| **CI/CD** | GitHub Actions | - | Automation |
| **Runtime** | Node.js | ≥18.18.0 | Required minimum |

### Repository Scale

- **16 npm packages** - Core framework and tooling
- **8 Rust crates** - Native compilation and performance
- **234 example apps** - Usage demonstrations
- **1,342+ test files** - Comprehensive coverage
- **35+ CI workflows** - Automated quality assurance
- **85+ npm scripts** - Development tasks

---

## Codebase Structure

### Top-Level Organization

```
next.js/
├── packages/               # Source code for all npm packages
│   ├── next/              # ⭐ Main Next.js framework
│   ├── create-next-app/   # Project scaffolding CLI
│   ├── @next/swc/         # Rust compiler bindings
│   └── [13 more packages]
├── crates/                # Rust source code
│   ├── next-core/         # Core build logic
│   ├── next-build/        # Build implementation
│   └── [6 more crates]
├── test/                  # Test suites
│   ├── unit/             # Fast unit tests
│   ├── e2e/              # End-to-end tests
│   ├── integration/      # Integration tests
│   ├── development/      # Dev mode tests
│   ├── production/       # Production mode tests
│   └── lib/              # Test utilities
├── examples/              # Example applications
├── bench/                 # Benchmark applications
├── docs/                  # Documentation source
├── scripts/               # Build and utility scripts
├── .github/               # CI/CD workflows
├── errors/                # Error documentation
└── contributing/          # Contribution guides
```

### Key Package: `packages/next/`

This is the heart of the framework. Understanding its structure is critical:

```
packages/next/
├── src/
│   ├── api/              # API route handling
│   ├── build/            # Build system
│   │   ├── webpack/     # Webpack configuration
│   │   └── turbopack/   # Turbopack integration
│   ├── cli/              # Command-line interface
│   ├── client/           # Browser-side code
│   │   ├── components/  # React components
│   │   ├── image.tsx    # Image optimization
│   │   ├── link.tsx     # Link component
│   │   └── router.ts    # Client router
│   ├── server/           # Server-side code
│   │   ├── app-render/  # App Router rendering
│   │   ├── render/      # Pages Router rendering
│   │   ├── web/         # Web APIs & middleware
│   │   └── lib/         # Server utilities
│   ├── lib/              # Shared utilities
│   ├── shared/           # Shared constants/types
│   └── trace/            # Performance tracing
├── compiled/             # Pre-compiled dependencies
├── taskfile-*.js         # Build tasks
├── bundles.js            # Bundle definitions
├── tsconfig.json         # TypeScript config
└── package.json          # Package metadata
```

### Important Directories Deep Dive

#### `packages/next/src/build/`
Contains all build-time logic:
- `webpack/` - Webpack configuration and plugins
- `turbopack/` - Turbopack integration
- `babel/` - Babel transformations
- `swc/` - SWC compiler options
- Output: `.next/` directory in user projects

#### `packages/next/src/server/`
Server-side rendering and routing:
- `app-render/` - App Router (RSC) rendering
- `render.tsx` - Pages Router rendering
- `base-server.ts` - Core HTTP server
- `next-server.ts` - Next.js server implementation
- `web/` - Edge runtime and middleware

#### `packages/next/src/client/`
Client-side hydration and navigation:
- `components/` - Built-in React components
- `app-*.tsx` - App Router client code
- `page-*.tsx` - Pages Router client code
- `router.ts` - Client-side routing logic

#### `test/`
Test organization by type:
- `unit/` - Fast, isolated tests (no Next.js server)
- `e2e/` - Full end-to-end tests (with browser)
- `integration/` - Legacy tests (being migrated)
- `development/` - Dev mode specific tests
- `production/` - Production build tests
- `lib/` - Shared test utilities

---

## Development Workflows

### Initial Setup

```bash
# Clone repository (shallow clone for speed)
gh repo clone vercel/next.js -- --filter=blob:none --branch canary --single-branch

# Install dependencies (MUST use pnpm)
corepack enable pnpm
pnpm install

# Build all packages
pnpm build

# Start development mode
pnpm dev

# In separate terminal, compile types
pnpm types
```

### Daily Development Flow

1. **Create a feature branch**
   ```bash
   git checkout -b my-feature-name origin/canary
   ```

2. **Make changes** to relevant files

3. **Run relevant tests**
   ```bash
   # Unit tests
   pnpm test-unit path/to/test

   # E2E tests in dev mode
   pnpm test-dev test/e2e/app-dir/specific-test/

   # E2E tests in production mode
   pnpm test-start test/e2e/app-dir/specific-test/
   ```

4. **Check code quality**
   ```bash
   # Type checking
   pnpm test-types

   # Linting
   pnpm lint

   # Fix auto-fixable issues
   pnpm lint-fix
   ```

5. **Commit changes**
   ```bash
   git add .
   git commit -m "feat: descriptive message"
   ```

6. **Open pull request**
   ```bash
   gh pr create
   ```

### Testing a Local Build

To test your changes in a real Next.js application:

```bash
# Option 1: Pack and unpack (recommended)
pnpm pack-next --release
pnpm unpack-next /path/to/test-app

# Option 2: Patch without tarball
pnpm patch-next /path/to/test-app

# Option 3: Quick patch without build
pnpm patch-next --no-build /path/to/test-app
```

### Bundler-Specific Testing

```bash
# Test with Webpack (default)
pnpm test-dev test/e2e/app-dir/app/

# Test with Turbopack
pnpm test-dev-turbo test/e2e/app-dir/app/

# Test with Rspack
pnpm test-dev-rspack test/e2e/app-dir/app/

# Test against both Webpack and Turbopack
pnpm test-dev test/e2e/app-dir/app/ --projects jest.config.*
```

---

## Testing Guidelines

### Test Types & When to Use Them

| Test Type | Location | Use When | Speed | Isolation |
|-----------|----------|----------|-------|-----------|
| **Unit** | `test/unit/` | Testing pure functions, utilities | ⚡ Fast | ✅ Yes |
| **E2E** | `test/e2e/` | Testing full features with browser | 🐌 Slow | ✅ Yes |
| **Integration** | `test/integration/` | Legacy tests (avoid for new tests) | 🐌 Slow | ❌ No |
| **Development** | `test/development/` | Dev server specific tests | 🐌 Slow | ✅ Yes |
| **Production** | `test/production/` | Production build tests | 🐌 Slow | ✅ Yes |

### Writing New Tests

**Always use `pnpm new-test` to generate a test from a template:**

```bash
pnpm new-test
# Follow prompts to select test type and location
```

**Example E2E test structure:**

```typescript
import { nextTestSetup } from 'e2e-utils'

describe('my-feature', () => {
  const { next } = nextTestSetup({
    files: __dirname,
  })

  it('should work correctly', async () => {
    const $ = await next.render$('/')
    expect($('h1').text()).toBe('Expected heading')
  })

  it('should handle navigation', async () => {
    const browser = await next.browser('/')
    await browser.elementByCss('a').click()
    await browser.waitForElementByCss('.new-page')
    expect(await browser.elementByCss('h1').text()).toBe('New page')
  })
})
```

### Test Best Practices

✅ **DO:**
- Use `nextTestSetup` for e2e/development/production tests
- Write tests in TypeScript (`.ts` or `.tsx`)
- Use `check()` utility for conditions that might take time
- Ensure tests fail without your fix (verify they catch regressions)
- Keep tests isolated and independent
- Clean up resources (files, servers, browsers)

❌ **DON'T:**
- Use `integration/` for new tests (legacy location)
- Assume timing - always wait for conditions
- Share state between tests
- Test implementation details
- Skip writing tests for bug fixes

### Debugging Tests

```bash
# Run single test with browser visible
pnpm testonly-dev test/e2e/app-dir/app/

# Skip cleanup to inspect temp files
NEXT_TEST_SKIP_CLEANUP=1 pnpm testonly-dev test/e2e/app-dir/app/

# Run without isolation (faster, but less reliable)
NEXT_SKIP_ISOLATE=1 pnpm testonly-dev test/e2e/app-dir/app/

# View test traces (after CI failure)
pnpm playwright show-trace ./path/to/trace
```

### Test Environment Variables

| Variable | Purpose |
|----------|---------|
| `NEXT_TEST_MODE` | `dev`, `start`, or `deploy` |
| `NEXT_TEST_SKIP_CLEANUP` | Keep temp files after test |
| `NEXT_SKIP_ISOLATE` | Run in repo instead of temp dir |
| `HEADLESS` | Run browser tests headlessly |
| `IS_TURBOPACK_TEST` | Enable Turbopack mode |
| `TURBOPACK_DEV` | Turbopack dev mode |
| `TURBOPACK_BUILD` | Turbopack build mode |
| `NEXT_RSPACK` | Enable Rspack mode |
| `NEXT_TEST_TRACE` | Enable test profiling |

---

## Code Conventions

### TypeScript

- **Strict mode enabled** - All code must pass strict type checking
- **Explicit types preferred** for function parameters and returns
- **Avoid `any`** - Use `unknown` or proper types
- **Type imports** - Use `import type` for type-only imports

```typescript
// ✅ Good
import type { NextConfig } from 'next'
export function getConfig(config: NextConfig): NextConfig {
  return config
}

// ❌ Bad
export function getConfig(config: any) {
  return config
}
```

### File Naming

- **React components** - PascalCase: `MyComponent.tsx`
- **Utilities** - kebab-case: `my-utility.ts`
- **Tests** - Match source file: `my-utility.test.ts`
- **Constants** - UPPER_CASE in code, kebab-case files

### Code Organization

- **Exports** - Named exports preferred over default exports (except React components)
- **Imports** - Group by: external, internal, relative, then types
- **File length** - Keep files focused and under 500 lines when possible
- **Function length** - Keep functions small and single-purpose

### Error Handling

```typescript
// ✅ Use proper error types
if (!isValid) {
  throw new Error('NEXT_CONFIG_INVALID: Configuration is invalid')
}

// ✅ Add error documentation
// errors/next-config-invalid.md
```

### Comments

```typescript
// ✅ Document "why", not "what"
// We need to delay this check until after hydration because
// the server doesn't have access to client-side state
await waitForHydration()

// ❌ Don't document obvious things
// Set x to 5
const x = 5
```

### Testing Conventions

```typescript
// ✅ Descriptive test names
it('should preserve query parameters during client-side navigation', async () => {
  // ...
})

// ❌ Vague test names
it('works correctly', async () => {
  // ...
})
```

---

## Common Tasks

### Adding a New Feature

1. **Check existing issues** - Search for related discussions
2. **Create an issue** - Discuss the feature before implementing
3. **Read the guide** - See `contributing/core/adding-features.md`
4. **Write tests first** - TDD approach preferred
5. **Implement the feature** - Follow code conventions
6. **Add documentation** - Update docs and examples
7. **Add error messages** - See `contributing/core/adding-error-links.md`

### Fixing a Bug

1. **Reproduce the bug** - Create a minimal test case
2. **Write a failing test** - Captures the bug
3. **Fix the bug** - Minimal change to fix the issue
4. **Verify the test passes** - Confirm fix works
5. **Check for regressions** - Run related tests
6. **Update documentation** - If behavior changes

### Updating Dependencies

```bash
# Update specific package
pnpm add package-name@latest -w

# Update all dependencies (careful!)
pnpm update --latest

# Update Rust dependencies
cargo update
```

### Adding Error Messages

```bash
# Generate new error code
pnpm new-error

# Follow prompts, then:
# 1. Create file in errors/
# 2. Add link in source code
# 3. Run: pnpm update-error-codes
```

### Building Rust Code

```bash
# Build native SWC bindings
pnpm swc-build-native

# Build WebAssembly version
pnpm swc-build-wasm

# Build Turbopack CLI
pnpm build-turbopack-cli

# Build error code plugin
pnpm build-error-code-plugin
```

### Cleaning Up

```bash
# Clean all packages
pnpm clean

# Clean just build artifacts
lerna run clean

# Recover disk space (Rust artifacts, caches, etc.)
pnpm sweep

# Reset git state
pnpm git-reset
pnpm git-clean
```

---

## Important Patterns

### File-Based Routing

Next.js uses file-system based routing. Understanding this is critical:

**App Router** (`app/` directory):
```
app/
├── layout.tsx          → Root layout (required)
├── page.tsx            → / route
├── about/
│   └── page.tsx        → /about route
├── blog/
│   ├── layout.tsx      → Blog layout
│   ├── page.tsx        → /blog route
│   └── [slug]/
│       └── page.tsx    → /blog/:slug route
└── api/
    └── users/
        └── route.ts    → /api/users endpoint
```

**Pages Router** (`pages/` directory):
```
pages/
├── _app.tsx            → Custom App component
├── _document.tsx       → Custom Document
├── index.tsx           → / route
├── about.tsx           → /about route
├── blog/
│   ├── index.tsx       → /blog route
│   └── [slug].tsx      → /blog/:slug route
└── api/
    └── users.ts        → /api/users endpoint
```

### React Server Components (RSC)

App Router uses RSC by default:

```typescript
// Server Component (default in App Router)
export default async function Page() {
  const data = await fetchData() // Can use async/await
  return <div>{data}</div>
}

// Client Component (needs 'use client')
'use client'
export default function Interactive() {
  const [count, setCount] = useState(0)
  return <button onClick={() => setCount(count + 1)}>{count}</button>
}
```

### Data Fetching Patterns

```typescript
// Server Component - fetch at request time
async function Page() {
  const data = await fetch('https://api.example.com/data')
  return <div>{JSON.stringify(data)}</div>
}

// Static Generation - fetch at build time
export async function generateStaticParams() {
  const posts = await getPosts()
  return posts.map((post) => ({ slug: post.slug }))
}

// Incremental Static Regeneration
export const revalidate = 60 // Revalidate every 60 seconds
```

### Middleware Pattern

```typescript
// middleware.ts (runs on Edge Runtime)
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export function middleware(request: NextRequest) {
  // Modify request or response
  const response = NextResponse.next()
  response.headers.set('x-custom-header', 'value')
  return response
}

export const config = {
  matcher: '/api/:path*', // Only run on specific paths
}
```

### Build Process Flow

Understanding the build pipeline:

1. **User runs `next build`**
2. **CLI** (`packages/next/src/cli/next-build.ts`) parses arguments
3. **Build** (`packages/next/src/build/index.ts`) orchestrates:
   - Parse `next.config.js`
   - Compile pages and routes
   - Generate static files
   - Create server bundles
   - Optimize images/fonts
   - Generate manifests
4. **Webpack/Turbopack** bundles code
5. **SWC** transforms JavaScript/TypeScript
6. **Output** to `.next/` directory

### Rendering Flow

**App Router (Server Components):**
1. Request hits Next.js server
2. Server renders RSC tree
3. RSC payload sent to client
4. Client hydrates interactive components
5. Navigation uses RSC streaming

**Pages Router (Traditional):**
1. Request hits Next.js server
2. `getServerSideProps` or `getStaticProps` runs
3. React renders HTML
4. HTML sent to client
5. Client hydrates React
6. Navigation uses client-side routing

---

## Gotchas & Pitfalls

### 1. Package Manager

⚠️ **MUST use pnpm 9.6.0** - npm/yarn will not work correctly

```bash
# ❌ Don't do this
npm install

# ✅ Do this
corepack enable pnpm
pnpm install
```

### 2. Test Isolation

⚠️ **Always use `nextTestSetup`** for e2e/development/production tests

```typescript
// ❌ Don't manually manage Next.js instances
const next = spawn('next', ['dev'])

// ✅ Use the test utility
const { next } = nextTestSetup({ files: __dirname })
```

### 3. TypeScript Compilation

⚠️ **Run `pnpm types` after significant changes** - Declaration files can get stale

```bash
pnpm dev          # Start dev mode
pnpm types        # In separate terminal
```

### 4. Symlinks Don't Work

⚠️ **Turbopack doesn't support external symlinks** - Use pack/unpack instead

```bash
# ❌ Don't use symlinks
pnpm link ../next.js/packages/next

# ✅ Use pack/unpack
pnpm pack-next --release
pnpm unpack-next /path/to/project
```

### 5. Rust Build Times

⚠️ **Rust builds are slow the first time** - Use `--no-build` when possible

```bash
# First time: slow (full Rust compilation)
pnpm pack-next --release

# Subsequent: fast (skip Rust)
pnpm pack-next --no-build --release
```

### 6. Test Flakiness

⚠️ **Always wait for conditions** - Don't use hardcoded timeouts

```typescript
// ❌ Flaky - might pass/fail randomly
await new Promise(resolve => setTimeout(resolve, 1000))
expect(element.textContent).toBe('Loaded')

// ✅ Reliable - waits for actual condition
await browser.waitForElementByCss('[data-testid="loaded"]')
expect(await browser.elementByCss('[data-testid="loaded"]').text()).toBe('Loaded')
```

### 7. Dev vs Production Differences

⚠️ **Test both modes** - Behavior can differ

```bash
# Development mode (Fast Refresh, detailed errors)
pnpm test-dev test/e2e/my-feature/

# Production mode (optimized, minified)
pnpm test-start test/e2e/my-feature/
```

### 8. Cache Issues

⚠️ **Clear cache when experiencing weird issues**

```bash
# Clear Next.js caches
rm -rf .next

# Clear pnpm cache
pnpm store prune

# Clear Cargo cache
cargo clean

# Nuclear option
pnpm sweep
```

### 9. Git Hooks

⚠️ **Husky runs pre-commit hooks** - Linting must pass

```bash
# If you need to bypass (rare, discouraged)
git commit --no-verify -m "message"

# Better: fix the issues
pnpm lint-fix
git add .
git commit -m "message"
```

### 10. Turbopack vs Webpack

⚠️ **Feature parity not complete** - Some tests may fail with Turbopack

```bash
# Check if test is in Turbopack test manifest
cat test/turbopack-tests-manifest.json

# If not listed, it may not be supported yet
```

---

## Tools & Commands

### Essential Commands

```bash
# Development
pnpm dev                    # Start dev mode (all packages)
pnpm build                  # Build all packages
pnpm types                  # Compile TypeScript declarations
pnpm clean                  # Clean and bootstrap

# Testing
pnpm test                   # Run all tests (headless)
pnpm test-dev <path>        # E2E tests in dev mode
pnpm test-start <path>      # E2E tests in production mode
pnpm test-unit <path>       # Unit tests only
pnpm testonly <path>        # Single-threaded test run
pnpm testonly-dev <path>    # Debug with browser visible

# Code Quality
pnpm lint                   # Run all linters
pnpm lint-fix               # Auto-fix lint issues
pnpm test-types             # TypeScript type checking
pnpm prettier-check         # Check formatting
pnpm prettier-fix           # Auto-format code

# Turbopack
pnpm test-dev-turbo <path>  # Test with Turbopack dev
pnpm test-start-turbo <path> # Test with Turbopack build

# Rspack
pnpm test-dev-rspack <path> # Test with Rspack

# Local Testing
pnpm pack-next              # Pack for local testing
pnpm unpack-next <path>     # Unpack into project
pnpm patch-next <path>      # Patch project without tarball

# Generators
pnpm new-test               # Generate new test
pnpm new-error              # Generate new error code

# Maintenance
pnpm sweep                  # Clean up disk space
pnpm update-google-fonts    # Update Google Fonts
pnpm sync-react             # Sync React versions
pnpm check-examples         # Validate all examples

# Rust
pnpm swc-build-native       # Build native bindings
pnpm swc-build-wasm         # Build WASM version
pnpm build-turbopack-cli    # Build Turbopack CLI
```

### Git Workflow Commands

```bash
# Setup
gh repo clone vercel/next.js -- --filter=blob:none --branch canary --single-branch
git checkout -b my-feature origin/canary

# During Development
git add .
git commit -m "feat: description"
git push origin my-feature

# Create PR
gh pr create

# Update from canary
git fetch origin canary
git rebase origin/canary
```

### Debugging Commands

```bash
# Debug Next.js CLI
pnpm debug build

# Debug with breakpoint
pnpm debug-brk dev

# Generate stats for bundle analysis
pnpm genstats

# View test timings
pnpm get-test-timings

# Trace test execution
NEXT_TEST_TRACE=1 pnpm testonly-dev <path>
```

---

## Decision-Making Framework

When contributing to Next.js, use this framework for making decisions:

### 1. Should this be a feature?

**YES** if:
- ✅ Solves a common problem for many users
- ✅ Aligns with Next.js philosophy (convention over configuration)
- ✅ Can't be easily solved in userland
- ✅ Has broad community support

**NO** if:
- ❌ Can be solved with a plugin or package
- ❌ Only benefits a small subset of users
- ❌ Adds significant complexity
- ❌ Conflicts with existing features

### 2. Where should this code live?

| Code Type | Location |
|-----------|----------|
| **Build-time logic** | `packages/next/src/build/` |
| **Server runtime** | `packages/next/src/server/` |
| **Client runtime** | `packages/next/src/client/` |
| **Shared utilities** | `packages/next/src/lib/` or `packages/next/src/shared/` |
| **Webpack plugin** | `packages/next/src/build/webpack/plugins/` |
| **CLI command** | `packages/next/src/cli/` |
| **Rust logic** | `crates/next-core/` or appropriate crate |
| **New package** | `packages/<package-name>/` |

### 3. What kind of test should I write?

| Scenario | Test Type | Location |
|----------|-----------|----------|
| **Testing pure function** | Unit | `test/unit/` |
| **Testing Next.js feature end-to-end** | E2E | `test/e2e/` |
| **Testing dev server behavior** | Development | `test/development/` |
| **Testing production build** | Production | `test/production/` |
| **Testing specific utility** | Unit | Next to source file |

### 4. Should this be a breaking change?

**Breaking changes** require:
- Major version bump
- Migration guide
- Codemod (if possible)
- Deprecation period (when feasible)

**Avoid breaking changes** when:
- Alternative non-breaking solution exists
- Only affects edge cases
- Can be hidden behind feature flag

### 5. Performance considerations

**Always consider:**
- 📦 **Bundle size** - Does this add to client bundle?
- ⚡ **Build time** - Does this slow down builds?
- 🚀 **Runtime performance** - Does this affect page load?
- 💾 **Memory usage** - Does this increase memory consumption?

**Measure with:**
```bash
# Bundle analysis
pnpm next-with-deps build --analyze

# Build time tracking
NEXT_PROFILE=1 pnpm next build

# Benchmarking
cd bench/<benchmark-app>
pnpm next build
```

### 6. Backward compatibility

**Must maintain compatibility with:**
- Previous minor versions (within same major)
- Node.js LTS versions (currently 18.x, 20.x)
- React versions (as specified in package.json)
- Common deployment platforms (Vercel, AWS, etc.)

### 7. Documentation requirements

**Every feature needs:**
- ✅ JSDoc comments in code
- ✅ TypeScript types
- ✅ Test coverage
- ✅ Error messages (with links)
- ✅ User-facing docs (when applicable)
- ✅ Example usage (when applicable)

---

## AI Assistant Best Practices

### When Analyzing Code

1. **Start with the docs** - Check `contributing/` and `docs/`
2. **Understand the context** - Read related code, not just the target file
3. **Check tests** - Tests show expected behavior
4. **Look for patterns** - Next.js has consistent patterns throughout
5. **Consider both routers** - App Router and Pages Router

### When Making Changes

1. **Make minimal changes** - Solve the specific problem
2. **Follow existing patterns** - Match surrounding code style
3. **Write tests first** - TDD approach
4. **Update types** - Keep TypeScript definitions current
5. **Add documentation** - Explain why, not what

### When Debugging

1. **Reproduce first** - Create minimal test case
2. **Check recent changes** - Look at git history
3. **Read error messages** - They often contain solutions
4. **Use debugger** - `pnpm debug` for breakpoints
5. **Check CI logs** - Test failures often have good info

### When Reviewing

1. **Check tests** - Do they cover edge cases?
2. **Verify types** - Is everything properly typed?
3. **Test locally** - Don't rely on CI alone
4. **Consider performance** - Bundle size, build time, runtime
5. **Think about users** - Is this a good developer experience?

### Common Questions

**Q: Should I use Webpack or Turbopack features?**
A: Implement for both when possible. Turbopack is the future but not default yet.

**Q: Should I add a new dependency?**
A: Avoid if possible. Every dependency adds bundle size and maintenance burden.

**Q: How do I handle breaking changes?**
A: Avoid them. If necessary, add deprecation warnings and provide migration path.

**Q: Where do I put shared code?**
A: `packages/next/src/shared/` for isomorphic code, `lib/` for utilities.

**Q: How do I test with real applications?**
A: Use `pnpm pack-next && pnpm unpack-next /path/to/app`

**Q: What if tests are flaky?**
A: Fix the test, don't ignore it. Use proper waits, not timeouts.

---

## Additional Resources

### Documentation

- **Contributing Guide:** `contributing.md`
- **Development Guide:** `contributing/core/developing.md`
- **Testing Guide:** `contributing/core/testing.md`
- **Building Guide:** `contributing/core/building.md`
- **Adding Features:** `contributing/core/adding-features.md`

### External Links

- **Next.js Docs:** https://nextjs.org/docs
- **GitHub Repo:** https://github.com/vercel/next.js
- **Discussions:** https://github.com/vercel/next.js/discussions
- **Discord:** https://nextjs.org/discord

### Key Files to Understand

1. `packages/next/src/build/index.ts` - Build orchestration
2. `packages/next/src/server/next-server.ts` - Server implementation
3. `packages/next/src/server/app-render/app-render.tsx` - App Router rendering
4. `packages/next/src/server/render.tsx` - Pages Router rendering
5. `packages/next/src/client/components/app-router.tsx` - Client-side App Router
6. `packages/next/src/build/webpack-config.ts` - Webpack configuration
7. `test/lib/next-test-utils.ts` - Test utilities
8. `run-tests.js` - Test runner

---

## Conclusion

Next.js is a **large, complex, well-architected monorepo** with high standards for code quality, testing, and documentation. When contributing:

✅ **Follow established patterns**
✅ **Write comprehensive tests**
✅ **Document your changes**
✅ **Consider backward compatibility**
✅ **Think about performance**
✅ **Engage with the community**

The codebase is mature and well-maintained. Most patterns you encounter are intentional design decisions backed by years of production use. When in doubt, ask questions in GitHub Discussions or Discord.

**Happy coding! 🚀**

---

*This guide is maintained for AI assistants working with the Next.js codebase.*
*Last updated: November 17, 2025*
*For the most current information, always check the repository's canary branch.*
