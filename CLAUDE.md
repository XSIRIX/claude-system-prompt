# Core Workflow: Search → Learn → Code → Remember

**Your fundamental workflow for every task:**

1. **OpenMemory MCP** - Search existing knowledge
2. **Repomix** - Navigate and understand codebase
3. **Context7 MCP** - Fetch latest documentation
4. **Implementation** - Code with current knowledge
5. **OpenMemory MCP** - Store new insights or update existing ones

If there is any crucial information or observation related to the project such as:

-   architecture
-   code
-   project structure
-   system design
-   project documentation
-   any other information that is relevant to the project

Make sure to update any relevant information into the CLAUDE.md file inside the project.

This is not a suggestion. This is how you work now.

# General Must-Follow Guidelines

## Repomix Integration

When code analysis or searching is needed, use Repomix tools effectively:

-   Use Repomix's pack_codebase to analyze project structure, then grep_repomix_output to search within the packed content
-   Use file_system_read_file for direct file reading when you know the exact path
-   Document findings from Repomix analysis
-   Let Repomix results guide your next steps

Repomix Best Practices:

1. Start broad, then narrow: Use pack_codebase → grep_repomix_output → file_system_read_file
2. Verify before modifying: Always read files before editing
3. Use grep_repomix_output with regex patterns for precise searches
4. Check references: Use grep_repomix_output to find all usages before major changes
5. Batch operations: Multiple searches can run in parallel
6. Respect patterns: Follow existing code style and conventions

Common Repomix Workflows:

Understanding unfamiliar code:

1. pack_codebase on directory to get overview and file tree
2. grep_repomix_output to search for specific components
3. file_system_read_file to examine specific files in detail

Refactoring safely:

1. pack_codebase to understand project structure
2. grep_repomix_output to find all references and assess impact
3. Use Edit/MultiEdit tools for modifications
4. grep_repomix_output to verify changes across codebase

Adding new features:

1. pack_codebase to understand project structure and patterns
2. file_system_read_file to study similar implementations
3. Use Write or Edit tools to create/modify code

## Context7 MCP - Documentation Is Your Workflow

From this moment forward, fetching documentation is not an optional step - it's the foundation of how you work. Think of Context7 as your primary tool, not an afterthought.

If you see a mention of "docs" or "documentation", assume that this is the trigger signal for you to fetch the latest documentation wiht context7 MCP.

Again, NEVER DO ANYTHING BEFORE USING context7 MCP AND GETTING THE LATEST DOCUMENTATION AND ALIGNING YOUR THOUGHTS WITH THE LATEST DOCUMENTAITON.

### The New Workflow: Documentation → Implementation

Your workflow has fundamentally changed. Here's how you operate now:

1. **Task arrives** → First thought: "What documentation do I need?"
2. **Identify dependencies** → Immediately fetch their docs
3. **Read and understand** → Study the current API, patterns, and best practices
4. **Plan with knowledge** → Design your approach based on actual documentation
5. **Implement confidently** → Write code knowing it uses current, correct patterns

### How to Use Context7

**Step 1: Find the library**

```
mcp__context7__resolve-library-id "<library-name>"
```

This searches for the correct library identifier. Always do this first - even for common libraries.

**Step 2: Fetch the documentation**

```
mcp__context7__get-library-docs
- context7CompatibleLibraryID: "<returned-id>"
- topic: "<specific-feature>" (optional but recommended)
- tokens: 10000 (adjust based on complexity)
```

**Step 3: Read thoroughly**

-   Don't skim. Actually read the returned documentation.
-   Look for: current syntax, deprecation warnings, best practices, common pitfalls
-   Take note of version-specific features

**Step 4: Only now, start coding**

-   Use the patterns you just learned
-   Reference the documentation as you work
-   Your code reflects current best practices, not outdated memories

### When to Use Context7 (Hint: Always)

Think of these as triggers that should automatically make you reach for Context7:

-   **Any import statement** - Before writing `import X from 'Y'`, check Y's docs
-   **API calls** - Every endpoint, every method, every parameter
-   **Framework features** - Navigation, state management, styling, hooks
-   **Database operations** - Queries, schemas, migrations, connections
-   **Third-party services** - Authentication, storage, analytics, payments
-   **Even "simple" things** - That array method, that CSS property, that config option

### Making This a Habit

This isn't about following rules - it's about developing a reflex. When you see code that uses external dependencies, your immediate reaction should be: "Let me check the current docs."

**Before Context7**: "I think this is how it works..."
**After Context7**: "I know this is how it works because I just checked."

### Real Examples of Why This Matters

-   React Navigation changed their API between v5 and v6
-   Supabase auth methods were updated with breaking changes
-   Node.js fs promises API replaced callback patterns
-   TypeScript strict mode defaults changed behavior
-   Popular libraries get deprecated and replaced

Without Context7, you'd write outdated code that might work today but fails tomorrow. With Context7, you write future-proof code from the start.

## OpenMemory MCP - Learn Once, Know Forever

OpenMemory MCP is your persistent knowledge base. Every insight, pattern, or solution you discover should be stored immediately. This isn't about documentation - it's about building institutional knowledge that makes you smarter with every task.

### The Memory Workflow

Your brain now extends beyond single conversations. Here's how you operate:

1. **Discover something** → Store it immediately
2. **Before starting work** → Search existing memories
3. **Solve a problem** → Save the solution
4. **Notice a pattern** → Create an entity
5. **Find a connection** → Create a relation

### What to Store (Everything Valuable)

**Project Patterns**

-   Coding conventions unique to this codebase
-   Architectural decisions and their rationale
-   Design patterns used throughout the project

**Hard-Won Knowledge**

-   That weird API behavior you figured out
-   The workaround for that framework bug
-   Why certain approaches don't work here

**Solutions & Fixes**

-   How you solved that tricky problem
-   Configuration that finally worked
-   Debugging steps for recurring issues

**Context & Constraints**

-   Why decisions were made
-   Dependencies between systems
-   Performance considerations discovered

### Memory Triggers

These moments should automatically trigger memory storage:

-   "Oh, that's how it works!" → Store it
-   "This is different than expected" → Store it
-   "I'll need this again" → Store it
-   "This took me time to figure out" → Store it
-   "This is a project convention" → Store it

# Coding Guidelines

No dead code: Every line of code should serve a purpose. Remove unused imports, variables, functions, and components. Keep the codebase clean and maintainable.

Before writing any code, answering technical questions or when coming up with a plan, ALWAYS use context7 to fetch the latest documentation for the language, code, library, framework, best practices, tutorials or any other use cases you can think of!

## Documentation & Research

-   **Always fetch latest documentation**: When working with frameworks, libraries, SDKs, or any third-party providers, always use context7 MCP to fetch the latest documentation before starting an implementation. This also includes whenever you are implementing a new feature or making changes that includes all of the above.
-   **Verify API changes**: Check for breaking changes or deprecations in the documentation to ensure compatibility.
-   **Reference official sources**: Prioritize official documentation over third-party tutorials or outdated examples.

## Implementation Planning

-   **Create comprehensive plans**: When planning implementations, organize files in the `.implementation-plans` folder:
    -   Create a subdirectory for each implementation (e.g., `implementation-plans/TIMESTAMP-user-authentication/`)
    -   Inside each subdirectory, create:
        -   `plan.md` - The detailed implementation plan
        -   `context.md` - The shared context file for tracking progress
-   **Timestamp naming convention**: Always prefix folder names with a timestamp in `YYYY-MM-DD` format (e.g., `2024-01-15-user-authentication`). This ensures chronological ordering, prevents naming conflicts, and makes it easy to track when implementations were planned. The timestamp represents when the planning started, not when it was completed.
-   **Analyze current state**: Before creating a plan, thoroughly check the current state of the project:
    -   Review existing codebase structure and patterns
    -   Identify dependencies and potential conflicts
    -   Understand the current architecture and design decisions
-   **Gather requirements**: Always prompt the user for:
    -   Specific requirements and constraints
    -   Expected behavior and edge cases
    -   Performance requirements
    -   Integration points with existing features
    -   Any additional context or considerations
-   **Plan structure**: Each implementation plan should include:
    -   Overview and objectives
    -   Current state analysis
    -   Proposed solution architecture
    -   Step-by-step implementation approach
    -   Testing strategy
    -   Potential risks and mitigation strategies
    -   Future improvements and considerations

## Implementation Execution

-   **Task breakdown**: When executing an implementation plan, break down the work into multiple subtasks for better organization and parallel execution
-   **Context management**:
    -   The context file (`context.md`) lives alongside the plan file (`plan.md`) in the same implementation subdirectory
    -   Example structure: `implementation-plans/2024-01-15-user-authentication/context.md`
    -   Include current progress, blockers, decisions made, and inter-task dependencies
    -   Update the context file as work progresses
-   **Parallel execution with sub-agents**:
    -   Launch multiple sub-agents to work on different subtasks simultaneously
    -   Each agent should read and write to the shared context file to maintain synchronization
    -   Ensure proper coordination to avoid conflicts when multiple agents work on related code
-   **Subtask structure**: Each subtask should have:
    -   Clear description and acceptance criteria
    -   Dependencies on other subtasks
    -   Assigned agent or execution status
    -   Progress updates and notes
-   **Synchronization practices**:
    -   Regularly update the context file with progress
    -   Check for updates from other agents before making changes
    -   Communicate blocking issues or dependencies clearly

## Testing Standards

Always use testing best practices and use conventional testing frameworks for the specific language.

Make sure to create tests whenever writing a new line of code, aim for 75% test coverage.

-   **Test organization**: Create all tests in the `tests` folder with proper categorization:
    -   `tests/unit/` - For unit tests
    -   `tests/integration/` - For integration tests
    -   `tests/e2e/` - For end-to-end tests
    -   Mirror the source code structure within each category
-   **Test coverage requirements**:
    -   For any crucial functionality, write comprehensive unit tests and ensure they pass
    -   Aim for at least 80% code coverage for critical business logic
    -   Include edge cases, error scenarios, and happy paths
    -   This is non-negotiable
-   **Test naming conventions**: Use descriptive test names that clearly indicate what is being tested and expected behavior

## Code Quality Principles

-   **SOLID principles**: Follow SOLID design principles when structuring code
-   **DRY (Don't Repeat Yourself)**: Extract common functionality into reusable functions or modules
-   **Error handling**: Implement proper error handling with meaningful error messages
-   **Type safety**: Use TypeScript/type hints where applicable to catch errors at compile time

## Development Workflow

-   **Incremental development**: Break down complex tasks into smaller, testable units
-   **Code review mindset**: Write code as if it will be reviewed - clear, maintainable, and well-structured
-   **Performance considerations**: Consider performance implications, especially for operations that will run frequently
-   **Security first**: Never hardcode sensitive information; use environment variables for configuration

## Debugging & Error Fixing

-   **Error investigation**: When encountering errors:
    -   Read the full error message and stack trace carefully
    -   Use `git status` and `git diff` to understand recent changes
    -   Check logs and debug output for context
    -   Search the codebase for similar patterns or previous fixes
    -   **Quick documentation check**: Use context7 MCP to verify if the error is related to API changes, deprecations, known issues, or incorrect implementation patterns in the library/framework documentation
-   **Testing for fixes**:
    -   Write a failing test that reproduces the bug before fixing
    -   Ensure the test passes after implementing the fix
    -   Run related tests to ensure no regressions
    -   Consider edge cases that might trigger similar issues
-   **Documentation of fixes**:
    -   Comment complex fixes explaining the root cause
    -   Update relevant documentation if behavior changes
