# ZIO Schema Migration System ($4,000)

## Status: OPEN
**Last checked:** 2026-03-22

The issue is open with 93 comments and was updated as recently as 2026-03-23. The $4k label is attached. Multiple PRs have been submitted but none merged yet.

## GitHub Issue Link
https://github.com/zio/zio-blocks/issues/519

**Note:** This is in the `zio-blocks` repository (ZIO Schema 2), NOT `zio-schema`.

## What Needs To Be Done
Implement a **pure, algebraic migration system** for ZIO Schema 2 that represents structural transformations between schema versions as first-class, serializable data. This is a large, complex feature with detailed specifications.

### Core Components:

1. **DynamicMigration (untyped, serializable core):**
   - `DynamicMigration` containing a `Vector[MigrationAction]`
   - Operates on `DynamicValue`
   - Fully serializable -- no user functions, closures, or reflection
   - Supports composition (`++`) and reversal (`reverse`)

2. **Migration[A, B] (typed, user-facing API):**
   - Wraps `DynamicMigration` with source and target schemas
   - Provides `apply`, `++` (compose), and `reverse` operations
   - Macro-validated builder API

3. **MigrationAction ADT (all path-based via DynamicOptic):**
   - Record operations: `AddField`, `DropField`, `Rename`, `TransformValue`, `Mandate`, `Optionalize`, `Join`, `Split`, `ChangeType`
   - Enum operations: `RenameCase`, `TransformCase`
   - Collection/Map operations: `TransformElements`, `TransformKeys`, `TransformValues`

4. **Selector expressions (macro-based):**
   - Field access: `_.foo.bar`
   - Case selection: `_.country.when[UK]`
   - Collection traversal: `_.items.each`
   - Compiled to `DynamicOptic` by macros (never exposed publicly)

5. **Structural types for old schema versions:**
   - Records as Scala structural types: `type PersonV0 = { val firstName: String; val lastName: String }`
   - Enums as union types with singleton tags
   - Zero runtime overhead -- exist only at compile time

6. **SchemaExpr integration:**
   - Primitive-to-primitive transformations only
   - `SchemaExpr.DefaultValue` for reverse migrations

### Laws that must hold:
- **Identity:** Empty migrations preserve original value
- **Associativity:** `(m1 ++ m2) ++ m3 == m1 ++ (m2 ++ m3)`
- **Structural Reverse:** `m.reverse.reverse == m`
- **Best-effort Semantic Inverse:** `m(a) == Right(b) => m.reverse(b) == Right(a)` (when sufficient info exists)

## Tech Stack Required
- **Scala 2.13 and Scala 3.5+** (must support both)
- **Scala macros** (for selector expression compilation and validation)
- **ZIO Schema / ZIO Blocks** framework knowledge
- **sbt** (build tool)
- **Functional programming** (algebraic data types, optics concepts)
- Deep understanding of Scala's type system (structural types, union types, singleton types)

## Acceptance Criteria
- [ ] `DynamicMigration` fully serializable
- [ ] `Migration[A, B]` wraps schemas and actions
- [ ] All actions path-based via `DynamicOptic`
- [ ] User API uses selector functions for optics on old and new types
- [ ] Macro validation in `.build` confirms old has been migrated to new
- [ ] `.buildPartial` supported (without full validation)
- [ ] Structural reverse implemented
- [ ] Identity and associativity laws hold
- [ ] Enum rename/transform supported
- [ ] Errors include path information
- [ ] Comprehensive tests
- [ ] Scala 2.13 and Scala 3.5+ supported

## How to Claim
1. Comment `/attempt #519` on the issue
2. Study the detailed specification in the issue body thoroughly
3. Submit a PR to the `zio/zio-blocks` repository
4. Include comprehensive tests demonstrating law compliance

## Competition
- **Very high competition:** 93 comments on the issue
- Multiple PRs submitted:
  - PR #971 in zio-schema by 84ethan-bit (open, basic implementation)
  - PR #1048 in zio-schema by golproductions (open, algebraic migration system)
- Note: Some PRs were submitted to `zio-schema` instead of `zio-blocks` -- make sure you target the correct repository
- The maintainers (jdegoes) have very specific requirements -- read the full spec carefully

## Estimated Effort
- 2-4 weeks (this is one of the most complex bounties available, requiring macro expertise and deep type system knowledge)

## Getting Started
1. Clone the repo: `git clone https://github.com/zio/zio-blocks.git`
2. Build with sbt: `sbt compile`
3. Read the FULL issue description carefully -- it is extremely detailed
4. Study the existing `Schema`, `DynamicValue`, and optics code in zio-blocks
5. Understand how structural types work in Scala 3
6. Look at the `optic` macro for reference on selector expression syntax
7. Start with `DynamicMigration` and `MigrationAction` ADT, then build up

## Tips / Approach
- **Read the entire issue spec** -- it is comprehensive and specific. Do not deviate from it.
- Start bottom-up: `MigrationAction` ADT -> `DynamicMigration` -> `Migration[A, B]` -> `MigrationBuilder` -> macros
- The macro work (selector expressions, `.build` validation) is the hardest part
- Ensure cross-compilation works on both Scala 2.13 and Scala 3.5+
- Previous attempts in `zio-schema` repo were rejected -- make sure you submit to `zio-blocks`
- Write property-based tests for the laws (identity, associativity, structural reverse)
- `SchemaExpr` constraints: primitive-to-primitive only, no record/enum construction
- Enum case addition/removal is OUT OF SCOPE
- The `DynamicOptic` type should never be exposed in the public API

## Links
- **Repository:** https://github.com/zio/zio-blocks
- **Issue:** https://github.com/zio/zio-blocks/issues/519
- **Algora Bounty Page:** https://algora.io/ZIO/bounties
- **Algora Claim Page:** https://algora.io/claims/Kp2TrFyeLz4Z3eMT
- **ZIO Schema (reference):** https://github.com/zio/zio-schema
- **ZIO Website:** https://zio.dev/
