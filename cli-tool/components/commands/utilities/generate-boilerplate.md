---
allowed-tools: Read, Write, Edit, Glob, Bash(ls:*), Bash(tsc:*), Bash(python:*), Bash(npm run lint:*), Bash(ruff:*)
argument-hint: [component-type] [name] | --react-component | --api-route | --service | --hook | --model
description: Generate boilerplate code for common patterns (React components, API routes, services, hooks, models) following project conventions
---

# Generate Boilerplate Code

Generate boilerplate code for: **$ARGUMENTS**

## Current Project Context

- Project structure: !`ls`
- Package manager: !`ls package.json requirements.txt Cargo.toml go.mod 2>/dev/null | head -3`
- Framework: !`ls package.json 2>/dev/null && cat package.json | python3 -c "import sys,json; d=json.load(sys.stdin); deps={**d.get('dependencies',{}),**d.get('devDependencies',{})}; [print(k) for k in ['react','next','express','fastapi','django'] if k in deps]" 2>/dev/null`
- Existing source files: !`ls src 2>/dev/null || echo "no src directory"`

## Task

Generate production-ready boilerplate for `$ARGUMENTS` following the project's existing conventions:

### 1. Analyze Existing Patterns
- Read 2-3 existing similar files to understand naming conventions, imports, and structure
- Identify the testing framework and patterns in use
- Note any base classes, hooks, or utilities that should be reused
- Check for code style configuration (ESLint, Prettier, Black, etc.)

### 2. Generate Core Files
Based on `$ARGUMENTS`, generate the appropriate boilerplate:

**React Component** (`--react-component [Name]`):
- Component file with TypeScript props interface
- CSS module or styled component if pattern exists
- Unit test file
- Index re-export if project uses barrel exports
- Storybook story if Storybook is configured

**API Route** (`--api-route [path]`):
- Route handler with proper HTTP method handlers
- Input validation (zod, yup, Pydantic, etc.) based on project
- Error handling middleware integration
- OpenAPI/Swagger annotations if documented project
- Route test file

**Service Class** (`--service [Name]`):
- Service class with dependency injection if applicable
- Interface/abstract class definition
- Constructor with required dependencies
- Core method stubs with proper return types
- Unit test with mocked dependencies

**Custom Hook** (`--hook [useName]`):
- Hook with TypeScript generics
- Loading, error, and data state
- Cleanup on unmount
- Usage example in comments
- Test with `renderHook`

**Data Model** (`--model [Name]`):
- Schema definition (Prisma, TypeORM, SQLAlchemy, etc.)
- TypeScript types or Python dataclass/Pydantic model
- Validation rules
- Migration file if ORM supports it

### 3. Apply Project Conventions
- Match exact import style (named vs default exports)
- Use existing utility functions (cn, clsx, formatDate, etc.)
- Follow file naming convention (PascalCase.tsx, kebab-case.ts, snake_case.py)
- Apply the same error boundary or context patterns
- Include the same license header if present

### 4. Verify and Finalize
- Check generated files compile/parse correctly with `tsc --noEmit` or `python -m py_compile`
- Ensure imports resolve to existing modules
- Run linter if configured: `npm run lint` or `ruff check`
- Output file paths and a brief summary of what was generated

**Output**: Fully functional boilerplate that integrates with the existing codebase without manual adjustment.
