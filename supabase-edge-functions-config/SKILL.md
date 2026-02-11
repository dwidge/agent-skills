---
name: supabase-edge-functions-config
description: Configures TypeScript (tsc) and ESLint for Supabase Edge Functions in a standard monorepo structure.
---

# Supabase Edge Functions Configuration Skill

This skill provides instructions and templates for setting up type checking and linting for Supabase Edge Functions. This ensures that edge functions are correctly integrated into the development workflow and pre-commit hooks.

## Prerequisites

- Project uses a monorepo structure with `supabase/functions` directory.
- TypeScript and ESLint are already set up in the root.
- `husky` and `lint-staged` are used for pre-commit hooks.

## Steps to Configure

### 1. Create Functions-Specific TypeScript Configuration

Create a `tsconfig.json` in the `supabase/functions` directory. This configuration should enable Deno compatibility and handle `.ts` extensions.

### 2. Set Up Remote Module Declarations

Create `supabase/functions/remote_types.d.ts` to provide proper type definitions for remote Deno imports (e.g., Supabase JS, Deno standard library). This replaces generic `any` types.

### 3. Update Root TypeScript Configuration

Reference the new functions configuration in the root `tsconfig.json`'s `references` array.

### 4. Update ESLint Configuration

Modify `eslint.config.js` to:

- Include `supabase/functions/**/*.ts` files.
- Enable `globals.deno` for these files.
- Ignore the `remote_types.d.ts` file to avoid linting errors in type declarations.

### 5. Update Package Scripts

Add or update the following scripts in `package.json`:

- `typecheck:functions`: `tsc --noEmit -p supabase/functions/tsconfig.json`
- `typecheck`: `npm run typecheck:app && npm run typecheck:functions`
- Ensure `lint` covers the `supabase/functions` directory.

### 6. Verify and Test

- Run `npm run typecheck` and `npm run lint`.
- Verify that Husky hooks correctly block commits if there are errors in the edge functions.

## Technical Deep Dive: Issues & Solutions

During the implementation of this configuration, several technical hurdles were encountered. Understanding these is crucial for maintaining the setup:

### Issue 1: URL Imports and `tsc`

**Challenge**: Deno encourages URL-based imports (e.g., `import { serve } from "https://deno.land/..."`), but the standard TypeScript compiler (`tsc`) cannot resolve these natively.
**Failed Approach**: Initially tried to use a catch-all `declare module "https://*"` with `any` types. This suppressed errors but provided zero type safety.
**Solution**: Used `remote_types.d.ts` to provide specific module declarations for known URLs. By mapping these URLs to existing local types (like `@supabase/supabase-js`) or manually defining the interface, we regained full intellisense and type safety.

### Issue 2: `.ts` Extensions

**Challenge**: Deno requires `.ts` extensions in imports, but `tsc` often complains about this when `moduleResolution` is not set correctly.
**Solution**: Enabled `allowImportingTsExtensions` and `noEmit` in the functions `tsconfig.json`. This tells `tsc` that we are using it for type checking only and it should allow the extensions used by the Deno runtime.

### Issue 3: Deno Globals in Node Environment

**Challenge**: `tsc` running in a Node environment doesn't know about `Deno` or other globals like `Request`/`Response` (unless targeting specific libs).
**Solution**:

- Installed `@types/deno` as a dev dependency.
- Added `"types": ["deno"]` to the functions `tsconfig.json`.
- Configured ESLint with `globals.deno` to prevent linting errors on Deno-specific APIs.

## Verification Procedure

To ensure the pre-commit hook is working correctly and actually protecting the codebase, without risking your current branch, follow this branch-based workflow:

### 1. Create a Temporary Test Branch

Always start by creating a dedicated branch for testing.

```bash
git checkout -b temp-hook-test
```

### 2. Introduce Intentional Errors

#### Testing Type Checks (TSC)

1. **Trigger Error**: Open any edge function (e.g., `supabase/functions/accept-quote/index.ts`).
2. **Break Code**: Add a type violation, such as:
   ```typescript
   const errorTest: number = "not a number";
   ```
3. **Attempt Commit**: Run `git add .` and `git commit -m "testing tsc hook"`.
4. **Expected Result**: Husky should run `typecheck:functions` and fail with `error TS2322`. The commit should be blocked.

#### Testing Lint Checks (ESLint)

1. **Trigger Error**: Add a debugger statement or a forbidden pattern to an edge function:
   ```typescript
   debugger;
   ```
2. **Attempt Commit**: Run `git add .` and `git commit -m "testing lint hook"`.
3. **Expected Result**: Husky should run `eslint --fix` and fail with `error Unexpected 'debugger' statement`. The commit should be blocked.

### 3. Cleanup

Once verified, simply switch back to your original branch and delete the test branch. This is the safest way to return to a clean state.

```bash
# 1. Undo your local changes
git reset --hard HEAD

# 2. Switch back to your original branch
git checkout <original-branch-name>

# 3. Delete the temporary test branch
git branch -D temp-hook-test
```

> [!CAUTION]
> `git branch -D` permanently deletes the branch. Only use this for your temporary test branch.

## Resources and Templates

Templates can be found in the `templates/` directory of this skill.

