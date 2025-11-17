# Next.js Repository Status Report

**Date:** November 17, 2025
**Current Version:** v15.4.0-canary.50
**Branch:** canary (main development branch)
**Status:** Active Development

---

## Executive Summary

This is the **Next.js** repository - the official React framework for production-grade full-stack web applications. Developed and maintained by Vercel, Next.js is used by some of the world's largest companies and provides server-side rendering (SSR), static site generation (SSG), incremental static regeneration (ISR), and comprehensive full-stack capabilities powered by Rust-based JavaScript tooling.

---

## 1. Repository Purpose & Overview

### Primary Purpose
Next.js is a comprehensive React framework that enables developers to build:
- Full-stack web applications with React
- Server-rendered applications (SSR)
- Statically generated sites (SSG)
- Hybrid applications with ISR
- API routes and serverless functions
- Edge runtime applications
- Middleware-powered request handling

### Core Technologies
- **Frontend:** React 19.0.0 (with canary builds)
- **Languages:** TypeScript 5.8.2, JavaScript, Rust
- **Build Tools:** Webpack 5.98.0, Turbopack (Rust-based), Rspack 1.3.9
- **Compiler:** SWC 1.11.24 (Rust-based transpiler)
- **Package Manager:** pnpm 9.6.0 (required)
- **Monorepo Tools:** Lerna 4.0.0, Turbo 2.3.3
- **Testing:** Jest 29.7.0, Playwright 1.48.0
- **Node.js:** Minimum 18.18.0 (LTS 20.x recommended)

### Key Features
- File-based routing (App Router & Pages Router)
- Built-in API routes
- Optimized image handling
- Font optimization
- Automatic code splitting
- Fast Refresh for instant feedback
- TypeScript support out of the box
- Built-in CSS and Sass support
- Middleware for request/response manipulation
- Edge Runtime support
- Streaming and Suspense support

---

## 2. Repository Contents

### Directory Structure

```
next.js/
├── packages/           # 16 npm packages (core framework and tools)
│   ├── next/          # Main Next.js framework (50MB)
│   ├── create-next-app/
│   ├── @next/swc/     # Rust-based compiler
│   ├── @next/font/
│   ├── @next/mdx/
│   └── [11 more packages]
├── crates/            # 8 Rust crates (4.2MB of Rust code)
│   ├── next-core/
│   ├── next-build/
│   ├── next-api/
│   └── [5 more crates]
├── examples/          # 234 example applications (31MB)
├── test/              # 1,342+ test files
│   ├── unit/
│   ├── e2e/
│   ├── integration/
│   ├── development/
│   └── production/
├── bench/             # 13 benchmark applications
├── docs/              # Documentation sources
├── scripts/           # Build and utility scripts
├── .github/           # 35+ CI/CD workflows
├── errors/            # Error message definitions
└── contributing/      # Contribution guides

```

### Package Breakdown

**Core Packages:**
1. **next** - Main framework (App Router, Pages Router, build system, server)
2. **@next/swc** - SWC compiler with NAPI bindings
3. **create-next-app** - CLI scaffolding tool
4. **@next/font** - Font optimization
5. **@next/codemod** - Automated code transformations
6. **@next/eslint-plugin-next** - ESLint rules for Next.js best practices
7. **eslint-config-next** - ESLint configuration preset
8. **@next/mdx** - MDX integration
9. **next-bundle-analyzer** - Bundle analysis
10. **next-rspack** - Rspack bundler integration
11. **@next/third-parties** - Third-party script optimization
12. **react-refresh-utils** - React Fast Refresh utilities
13. **next-env** - Environment type generation
14. **next-polyfill-module/nomodule** - ES module polyfills
15. **@next/plugin-storybook** - Storybook integration
16. **next-codemod** - Upgrade codemods

**Rust Crates:**
1. **next-core** - Core build logic in Rust
2. **next-build** - Build process implementation
3. **next-api** - API layer
4. **next-custom-transforms** - SWC custom transforms
5. **next-error-code-swc-plugin** - Error code plugin
6. **napi** - Node.js API bindings
7. **wasm** - WebAssembly support
8. **next-build-test** - Build testing utilities

---

## 3. What's Been Done

### Recent Development Activity (Last 20 Commits)

Recent work has focused on:

1. **Build & Deploy Improvements**
   - Report build-and-deploy failures only after retries (#79574)
   - Fixed build and deploy workflow (#79569)
   - Added final build job to validate (#79570)

2. **Test Infrastructure**
   - Disabled "use cache" deploy tests (#79586)
   - De-flaked ReactRefreshLogBox tests (#79573)
   - Added tests for React Compiler support (#79499)
   - Updated Turbopack development test manifest

3. **Turbopack Development**
   - Fixed stubbed implementation of `signature` for web workers (#79509)
   - Refactored usage of visitors (#79525)
   - Removed PassFactory (#79555)
   - Performance improvements with extra indirection removal (#79553)
   - Left `chunks` empty in `rscModuleMapping` (#79511)
   - Added feature flag to verify aggregation graph (#78964)

4. **Rspack Integration**
   - Fixed Rspack not skipping .d.ts files (#79285)

5. **Release Process**
   - Version bump to v15.4.0-canary.50
   - Implemented Slack notifications for release status (#79409)
   - Using changesets/action for release-candidate (#79039)

6. **Bug Fixes**
   - Reverted changes to vary header for basic routes (#79426)

7. **Documentation**
   - Renamed CSS snippet to blog.module.css (#79507)

### Development Infrastructure

**Build System:**
- Monorepo managed with pnpm workspaces
- Turbo for parallel task orchestration
- Taskr for build task running
- 85+ npm scripts for various tasks
- Support for multiple bundlers (Webpack, Turbopack, Rspack)

**Testing Infrastructure:**
- 1,342+ test files across unit, integration, E2E, and development tests
- Automated test runners with parallel execution
- Test isolation using `nextTestSetup`
- Browser automation with Playwright
- Test traces for debugging CI failures
- Separate test suites for different bundlers

**CI/CD Pipeline:**
- 35+ GitHub Actions workflows
- Automated testing on all PRs
- Multiple test modes (dev, start, deploy)
- Bundle size tracking
- Performance benchmarking
- Automated releases to npm
- Preview builds for every commit
- Turbopack and Rspack-specific test runs

**Code Quality:**
- TypeScript 5.8.2 with strict type checking
- ESLint 9.12.0 with 15+ plugins
- Prettier 3.2.5 for consistent formatting
- Husky for git hooks
- lint-staged for pre-commit checks
- alex for inclusive language checking
- tsec for TypeScript security linting
- ast-grep for AST-based code scanning

---

## 4. What's Working

### Core Functionality
✅ **Framework Core** - Stable and production-ready
✅ **App Router** - Modern routing system with React Server Components
✅ **Pages Router** - Classic routing system (fully supported)
✅ **Server-Side Rendering (SSR)** - Working across all modes
✅ **Static Site Generation (SSG)** - Production-ready
✅ **Incremental Static Regeneration (ISR)** - Functional
✅ **API Routes** - Full support for serverless functions
✅ **Middleware** - Edge runtime middleware working
✅ **Image Optimization** - Using next/image
✅ **Font Optimization** - Using next/font
✅ **Fast Refresh** - Instant feedback during development

### Build & Development Tools
✅ **Webpack 5 Bundler** - Primary bundler, fully functional
✅ **SWC Compiler** - Rust-based transpiler, production-ready
✅ **Development Server** - Hot reloading and fast refresh working
✅ **Production Builds** - Optimized builds with code splitting
✅ **TypeScript Support** - First-class TypeScript integration
✅ **ESLint Integration** - Linting with custom Next.js rules

### Testing
✅ **Unit Tests** - 100+ unit tests passing
✅ **E2E Tests** - Comprehensive end-to-end coverage
✅ **Integration Tests** - Testing complete workflows
✅ **Playwright Integration** - Browser automation working
✅ **Test Isolation** - Tests run in isolated environments

### Bundler Alternatives
✅ **Turbopack** - Rust-based next-gen bundler (in active development)
✅ **Rspack** - Alternative Rust bundler (integration working)

---

## 5. What's Not Working / Areas Under Development

### Known Issues & Active Development

⚠️ **Turbopack Development** - Still in active development, not yet default
- Separate test manifests maintained
- Some features still being ported from Webpack
- Performance optimizations ongoing

⚠️ **"use cache" Deploy Tests** - Currently disabled (#79586)
- Deploy tests for the "use cache" directive temporarily disabled
- Indicates this feature is under active development/refinement

⚠️ **Test Flakiness** - Ongoing work to de-flake tests
- ReactRefreshLogBox tests recently de-flaked (#79573)
- Continuous work to improve test reliability

⚠️ **Build and Deploy Workflow** - Recent fixes applied
- Required fixes to the build and deploy workflow (#79569)
- Now reporting failures only after retries (#79574)

⚠️ **Rspack Integration** - Some rough edges
- Recent fix for .d.ts file handling (#79285)
- Still considered experimental compared to Webpack

### Migration Items

🔄 **Turbopack Feature Parity** - Ongoing effort to match all Webpack features
🔄 **React 19 Canary Integration** - Testing with React canary builds
🔄 **React Compiler Support** - Recently added test coverage (#79499)
🔄 **Changesets Migration** - Moving to changesets for release management

---

## 6. What's Left to Do

### High Priority

1. **Turbopack Stabilization**
   - Complete feature parity with Webpack
   - Resolve remaining test failures
   - Performance optimization and benchmarking
   - Production-readiness assessment

2. **Test Reliability**
   - Continue de-flaking flaky tests
   - Improve test isolation
   - Reduce test execution time
   - Better error reporting in CI

3. **Release Process Refinement**
   - Complete migration to changesets/action
   - Streamline canary release pipeline
   - Improve release notifications (Slack integration)

4. **React 19 Preparation**
   - Ensure full compatibility with React 19
   - Test React Compiler integration
   - Update documentation for React 19 features

5. **Build Pipeline Robustness**
   - Improve retry logic for flaky builds
   - Better monitoring and alerting
   - Faster feedback on failures

### Medium Priority

6. **Documentation Updates**
   - Keep docs in sync with latest features
   - Expand Turbopack documentation
   - Update migration guides

7. **Developer Experience**
   - Faster local development setup
   - Better error messages
   - Improved debugging tools
   - Enhanced dev overlay

8. **Performance Optimization**
   - Bundle size reduction
   - Faster cold starts
   - Improved build times
   - Better caching strategies

9. **Example Applications**
   - Update examples to latest patterns
   - Add examples for new features
   - Ensure all 234 examples stay current

10. **Security & Compliance**
    - Regular dependency updates
    - Security audit of new features
    - Improve tsec coverage

### Low Priority / Long Term

11. **Code Quality**
    - Reduce technical debt
    - Improve test coverage
    - Refactor legacy code
    - Better type safety

12. **Community**
    - Process open issues
    - Review and merge PRs
    - Improve contribution workflow
    - Expand good first issues

13. **Experimental Features**
    - New caching strategies
    - Edge runtime improvements
    - Advanced streaming patterns
    - Partial Prerendering (PPR)

---

## 7. What to Do Next

### Immediate Actions (Today/This Week)

1. **Monitor Build Health**
   - Watch for any build/deploy failures
   - Ensure retry logic is working correctly
   - Verify all CI workflows are green

2. **Review Test Status**
   - Check Turbopack test manifest updates
   - Monitor test flakiness
   - Address any new test failures

3. **Continue Turbopack Development**
   - Work on remaining feature gaps
   - Performance profiling
   - Fix web worker issues

4. **React Compiler Integration**
   - Expand test coverage
   - Document usage patterns
   - Identify compatibility issues

### Short Term (Next 2-4 Weeks)

5. **Stabilize "use cache" Feature**
   - Re-enable deploy tests when ready
   - Complete implementation
   - Write documentation

6. **Release v15.4.0-canary.51+**
   - Continue canary releases
   - Gather feedback from early adopters
   - Fix critical bugs

7. **Rspack Integration Refinement**
   - Address remaining compatibility issues
   - Improve test coverage
   - Document usage and limitations

8. **Code Cleanup**
   - Remove deprecated code
   - Update dependencies
   - Refactor as needed

### Medium Term (Next 1-3 Months)

9. **Turbopack Beta/Stable Release**
   - Achieve feature parity
   - Performance benchmarks
   - Migration guide for users
   - Consider making it default

10. **React 19 Stable Support**
    - Full compatibility testing
    - Update all examples
    - Release notes and migration guide

11. **Next.js 16 Planning**
    - Define new features
    - Breaking changes assessment
    - Timeline and roadmap

12. **Community Engagement**
    - Address backlog of issues
    - Review pending PRs
    - Improve documentation
    - Host community calls

### Long Term (3-12 Months)

13. **Performance Leadership**
    - Industry-leading build times
    - Optimal bundle sizes
    - Best-in-class DX

14. **Ecosystem Growth**
    - More integrations
    - Better tooling support
    - Expanded examples
    - Plugin ecosystem

15. **Innovation**
    - Advanced streaming patterns
    - New rendering strategies
    - Edge computing features
    - AI-powered optimizations

---

## 8. Key Metrics & Statistics

| Metric | Value |
|--------|-------|
| **Packages** | 16 npm packages |
| **Rust Crates** | 8 crates |
| **Example Apps** | 234 |
| **Test Files** | 1,342+ |
| **GitHub Workflows** | 35+ |
| **Dev Dependencies** | 192+ packages |
| **Lines of TypeScript** | Extensive |
| **Lines of Rust** | 4.2MB |
| **npm Scripts** | 85+ |
| **Contributors** | Hundreds (worldwide) |
| **Weekly Downloads** | Millions |
| **Production Users** | Fortune 500 companies |

---

## 9. Development Workflow Summary

### For Contributors

**Setup:**
```bash
# Install dependencies
pnpm install

# Start development mode
pnpm dev

# Run type checking
pnpm types

# Build the project
pnpm build
```

**Testing:**
```bash
# Run all tests
pnpm test

# Run specific test suite
pnpm test-dev test/e2e/app-dir/app/

# Run with Turbopack
pnpm test-dev-turbo test/e2e/app-dir/app/

# Debug tests (with browser visible)
pnpm testonly-start test/e2e/app-dir/app/
```

**Code Quality:**
```bash
# Run linting
pnpm lint

# Fix linting issues
pnpm lint-fix

# Format code
pnpm prettier-fix

# Type checking
pnpm test-types
```

**Local Testing:**
```bash
# Pack Next.js for local testing
pnpm pack-next --release

# Unpack into test project
pnpm unpack-next path/to/project
```

### For Maintainers

**Releases:**
```bash
# Version packages
pnpm ci:version

# Publish to npm
pnpm ci:publish

# Create release
pnpm release
```

**Maintenance:**
```bash
# Clean and bootstrap
pnpm clean

# Recover disk space
pnpm sweep

# Update Google Fonts
pnpm update-google-fonts

# Sync React versions
pnpm sync-react
```

---

## 10. Important Links & Resources

### Documentation
- **Main Docs:** https://nextjs.org/docs
- **Learn Next.js:** https://nextjs.org/learn
- **Showcase:** https://nextjs.org/showcase
- **Blog:** https://nextjs.org/blog

### Community
- **GitHub Discussions:** https://github.com/vercel/next.js/discussions
- **Discord:** https://nextjs.org/discord
- **Twitter:** @nextjs

### Contributing
- **Contributing Guide:** [contributing.md](./contributing.md)
- **Good First Issues:** https://github.com/vercel/next.js/labels/good%20first%20issue
- **Code of Conduct:** [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md)

### Repository
- **Main Branch:** `canary` (all PRs should target this)
- **License:** MIT
- **Repository:** https://github.com/vercel/next.js

---

## 11. Conclusion

Next.js is a **mature, production-ready framework** in active development. The project maintains high code quality standards, comprehensive testing, and strong CI/CD practices. Current development focuses on:

1. **Turbopack stabilization** - Moving toward a Rust-based build future
2. **React 19 support** - Staying current with React ecosystem
3. **Performance** - Continuous optimization efforts
4. **Developer Experience** - Better tooling and debugging
5. **Reliability** - Improving test stability and build robustness

The project is well-maintained with clear contribution guidelines, extensive documentation, and an active community. The monorepo structure is well-organized, and the development workflow is streamlined with modern tooling.

**Overall Status: 🟢 Healthy & Active**

---

*This report was automatically generated on November 17, 2025.*
*For the most current information, check the repository's canary branch.*
