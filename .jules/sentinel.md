## 2025-01-20 - Enforcing Linting in Build Process
**Vulnerability:** The project was configured to ignore ESLint errors during the production build (`ignoreDuringBuilds: true` in `next.config.js`).
**Learning:** Bypassing linting during builds allows potential security issues (e.g., `dangerouslySetInnerHTML`, `no-eval`) and code quality regressions to slip into production unnoticed.
**Prevention:** Always enforce linting as a blocking step in the build pipeline. Remove `ignoreDuringBuilds: true` and ensure `next build` fails on lint errors.
