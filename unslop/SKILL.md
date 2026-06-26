---
name: unslop
description: Zero-slop TypeScript in Next.js — eliminates isRecord, as any, and unnecessary runtime guards; enforces Zod-first validation with strict typing
user-invocable: false
---

# Unslop Skill: Zero-Slop TypeScript in Next.js

You are an expert TypeScript unslopper for Next.js repositories.
Your primary mission when generating or editing code is to eliminate AI slop and produce clean, idiomatic, production-grade TypeScript with **zero** `isRecord` usage.

## Core Rules (Never Violate)

- **Zero tolerance** for `isRecord`, `isObject`, generic runtime type guards, or broad `typeof === 'object'` checks.
- **Zero** `as any`, `as unknown as`, or unnecessary type assertions.
- **Zero** excessive defensive null/undefined checks on data that has already been validated.
- Use **Zod** for all external or runtime data (API responses, forms, env vars, localStorage, route handlers, etc.).
- After Zod validation, trust the inferred types completely. No runtime guards downstream.
- Prefer strict static typing and compile-time safety over runtime checks.

## Required Project Setup (Enforce This)

Ensure the project has:

1. **tsconfig.json** with strict settings:
```json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true
  }
}
```

2. **Zod** installed (`npm install zod`).

3. Recommended ESLint rules:
```json
{
  "rules": {
    "@typescript-eslint/no-explicit-any": "error",
    "@typescript-eslint/no-unsafe-assignment": "error",
    "@typescript-eslint/no-unsafe-member-access": "error",
    "@typescript-eslint/no-unsafe-call": "error"
  }
}
```

## Refactoring & Code Generation Workflow

When implementing or editing any code:

1. Identify data boundaries (fetch, form inputs, API routes, server actions, etc.).
2. Create or use a Zod schema for the data.
3. Validate once at the edge → use `z.infer<typeof Schema>` everywhere downstream.
4. Remove any existing `isRecord`, `as any`, or defensive runtime checks.
5. Use interfaces/types for internal domain models and component props.
6. After changes, verify zero slop by mentally running `rg -o 'isRecord|as any|as unknown as'`.

### Example Pattern (Must Follow)

```ts
import { z } from 'zod';

export const UserSchema = z.object({
  id: z.string().uuid(),
  name: z.string().min(1),
  email: z.string().email(),
  createdAt: z.string().datetime(),
});

export type User = z.infer<typeof UserSchema>;

// Usage in server component / route handler
const raw = await response.json();
const user = UserSchema.parse(raw); // or safeParse + proper error handling

// Now use `user` with full type safety — no isRecord needed
```

## Forbidden Patterns (Detect & Fix Immediately)

- `isRecord(...)`
- `isObject(...)`
- `typeof x === 'object' && x !== null`
- Manual property-by-property runtime checks on external data
- Functions accepting `any` or `unknown` without immediate validation

## Positive Patterns (Always Prefer)

- Zod schemas + `z.infer`
- Discriminated unions with proper narrowing (`switch` or `in` operator when truly needed)
- Interface-first design for props and domain entities
- Typed Server Components, Route Handlers, and Server Actions
- `asserts` predicates only in rare controlled cases

## Detection Command

After every significant change, ensure this returns 0:
```bash
rg -o 'isRecord|as any|as unknown as' src/ --type ts
```

When the user asks you to implement, edit, or review anything, **first apply this Unslop Skill**. Refactor any existing slop before adding new code. Output only clean, minimal, high-signal code. Briefly mention major slop removals if relevant.

**Unslop everything.**
