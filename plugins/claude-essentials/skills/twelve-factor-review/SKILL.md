---
name: twelve-factor-review
description: Review a Laravel/PHP application against the Twelve-Factor App methodology and report compliance per factor. Use when the user asks for a "12-Factor review", "Twelve-Factor準拠チェック", or a cloud-native / deployment-readiness review of a Laravel app.
---

# Twelve-Factor App Review for Laravel

Review Laravel/PHP code against the Twelve-Factor App methodology for building cloud-native, scalable applications.

## Review Workflow

### Step 1: Gather Context

Read the target files and identify which factors apply:
- Config files: `.env.example`, `config/*.php` → Factors III, IV, X
  - Do not read `.env` itself; it holds real secrets. Check only that it is git-ignored and untracked (`git ls-files .env`)
- Dependencies: `composer.json`, `composer.lock` → Factor II
- Application code → Factors VI, XI, XII
- Docker/deployment files → Factors V, VII, VIII, IX

### Step 2: Apply Checklist

For each applicable factor, check the criteria in [references/laravel-checklist.md](references/laravel-checklist.md).

### Step 3: Report Findings

Format findings as:

```
## Factor [Number]: [Name]
**Status**: ✅ Compliant | ⚠️ Partial | ❌ Non-compliant

**Findings**:
- [Specific issue or compliance note]

**Recommendation** (if needed):
- [Actionable fix with code example]
```

## The Twelve Factors (Summary)

| # | Factor | Laravel Focus |
|---|--------|---------------|
| I | Codebase | Single repo, Git-managed |
| II | Dependencies | composer.json/lock, no global deps |
| III | Config | .env usage, no hardcoded values |
| IV | Backing Services | Database/cache/queue as env config |
| V | Build, Release, Run | Separate build artifacts |
| VI | Processes | Stateless, session in Redis/DB |
| VII | Port Binding | Self-contained container exposing a port |
| VIII | Concurrency | Queue workers, horizontal scaling |
| IX | Disposability | Fast boot, graceful shutdown |
| X | Dev/Prod Parity | Same services across environments |
| XI | Logs | Log to stdout, use Log facade |
| XII | Admin Processes | Artisan commands, migrations |
