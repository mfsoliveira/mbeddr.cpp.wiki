Just notes from my session fixing mbeddr.cpp tests and test environment:

A. Gaps/bugs found in mbeddr.cpp itself — not fixed, only worked around or deferred

1. Generator: free function templates lose template<class T> on forward-declared prototypes — templates.mps, commit 0e88c30452. Blocks identity/compare/deref/multiplyBy and their tests; currently commented out.

2. Generator: template classes with explicit constructors emit spurious, wrongly-qualified duplicate out-of-line definitions in the .cpp — same commit. Constructor-free template classes are unaffected, so this is specific to templates + explicit constructors.

3. Generator: List/IntList template emission-order issue — same commit, same test area. No model-level workaround found; needs a real generator fix.

4. Generator: global-using declarations are always emitted as a group ahead of every namespace declaration — namespaces.mps, commit c4b51ee1be. Invalid C++ when the referenced namespace lives in the same file. namespaceGlobalUsing test case commented out pending this.

5. Nullptr_tType/CPPImplementationModule.importsForHeader() exists and works correctly but is never called from any generator template — nullPointers.mps, commit 62aa36dc3b. Result: <cstddef> (and any other computed std header) never reaches generated output, so std::nullptr_t fails to compile. Explicit TODO left in the commit: wire importsForHeader() into the header-generation template, then restore nullptr_t constructor/field/tests.
    *Status 2026-11-22:* upstream `52f54fe12e` ("Fix "not a subtype of node<IChunkDependency>"", 2026-09-30) fixed only the typing half, in the `com.mbeddr.cpp.modules` and `com.mbeddr.cpp.modules.gen` behavior models. Still missing on `main`: nothing in the generator calls `IUsageRequiresStdImport.importsForHeader()` (no reference in `main@generator.mps`), and there is no regression test. Both exist only on the old fork branch (`3e5d7f6d21`: generator call, `GenModuleCpp` editor change, test model `test.ex.com.mbeddr.cpp.importing`). To be re-implemented on the bug-fix branch.

6. Cross-module dependency scanner never emits an #include when a base class lives in another module — classes.mps, commit 0d9d456ee35. Traced to InheritanceInstance not extending TypeWithDeclaration. Worked around by reordering classes into the same module; commit explicitly says "no big changes were made to the language" and flags a need for a dedicated cross-module-inheritance test plus a real language-level fix.

7. ArrayAttributeInitExpression textGen gap — same commit. Counter.value2 (an array field with this init form) was dropped rather than fixed; needs a textGen rule implementation.

8. BuildConfiguration-generation-order bug: class visibility sections only generate correctly for pre-existing BuildConfigurations — thisPointer.mps, commit 0845d07b4e. Root cause never isolated ("persisted after trying different experiments"); content commented out rather than fixed.

9. Constructor initializer lists can directly initialize an inherited field (invalid C++) — the language permits modeling it (permissive scope in ConstructorInitializedAttribute_Constraints) and the generator emits it verbatim with no correction (ConstructorInitializedAttribute_TextGen). The one place this was hit (constructor.mps, commit 020fa9739c) was fixed by reworking the test model, not by closing the underlying gap — the language still lets you model something the C++ generator can't emit correctly.

10. Typesystem inconsistency: char literals can't initialize char16_t/char32_t/wchar_t globals, but the same types can be compared across each other — chars.mps, commit 80bc3b2026 fixed the editor-crashing NumberFormatException, but left 3 pre-existing ERROR-severity typesystem issues in place ("type char const volatile is not a subtype of ..."). Non-blocking (real g++ accepts the generated code) but a real subtyping-rule gap.

11. Static.mps/specifier.mps deleted, not fixed — commit b0981b91f1. Used removed language concepts (e.g. StaticVar); root nodes stripped to unblock the rest of the suite. Recoverable from git history once those concepts are ported/replaced.

12. testExTests doesn't fail the build when generated binaries/Makefiles silently go missing — the main recommendation from the earlier code review, explicitly deferred: "Until tests are not stable, I cannot fail the build when tests disappear."

13. Shared PlatformTemplates default (-std=c++11) doesn't include -fpermissive — every existing test.ex module already had its own explicit override so this didn't need fixing there, but any newly created BuildConfiguration will silently need -fpermissive added by hand until either the template default is updated or item B below is fixed upstream.

14. test.ex fails to build from the MPS IDE unless MPS itself was launched from a terminal. Root cause is almost certainly the classic macOS GUI-launch PATH gap: an app launched via Finder/Dock/Spotlight gets its environment from launchd, which never sources the user's shell startup files (.zshrc/.zprofile) — so Homebrew's /opt/homebrew/bin (where the real g++/make live) isn't on PATH for a GUI-launched MPS, and the IDE's own invocation of the generated Makefile can't find the toolchain (or silently falls back to whatever /usr/bin/g++ resolves to, which may not be the intended compiler at all). Launching MPS from a terminal inherits that shell's exported PATH and works, which is the workaround already in use — but the IDE not working when launched normally (Finder/Dock) remains an open, unresolved gap. A permanent fix would need to inject the right PATH into MPS's own launch environment (e.g. via launchctl setenv, a wrapper .app/launch script, or an MPS-side run-configuration environment override) rather than relying on how the user happens to start the IDE.

15. releaseArtifacts' file path is a fragile, stringly-typed reconstruction of the ant-built zip's filename, not a reference to an actual declared Gradle task output. If the ant packaging template's naming convention ever changes independently, this breaks silently at publish/githubRelease time, not at build/check time. Predates this session (introduced 2021). Proper fix requires the BuildLanguages/RunAntScript-wrapped packaging task to declare a real outputs.file(...), a bigger refactor than a one-line fix — same class of "opaque ant-wrapper task type" limitation as the clean/incremental-cache problem.

16. Open design question: publish and githubRelease still run automatically on every push to main, not on a deliberate release trigger (a version tag, workflow_dispatch, or similar). The duplicate-version conflict this caused is fixed (unique version per run), but whether every commit to main should produce a new package version and a new GitHub Release was never actually decided — left as-is, but worth a real decision later, since otherwise every merged PR permanently adds one more package version and one more GitHub Release, indefinitely.

17. de.itemis.mps:mps-gradle-plugin's BuildLanguages/RunAntScript task types trigger a Gradle deprecation (Invocation of Task.project at execution time... will fail with an error in Gradle 10). Not fixable from mbeddr.cpp's own build.gradle — it's inside the plugin itself (pinned at 1.30.2.1.649c88d). Worth checking for a newer plugin release, or reporting upstream, before Gradle 10 makes this a hard failure.

18. Two MPS-generated Java files trigger uses or overrides a deprecated API javac notes (check_ArrayAttributeInitExpression_NonTypesystemRule.java, CPPImplementationModule_Constraints.java). Generated code, so not hand-editable — would need -Xlint:deprecation plus tracing back to whichever generator template/behavior implementation produced it. Low priority.

19. **Orphaned `com.mbeddr.cpp.demos` model: no module descriptor, never loaded or migrated since 2018.**
    `solutions/com.mbeddr.cpp.demos/models/demo.mps` was added on 2018-06-15 in `1b1f563431` ("Added final demo module"), but that commit contains only the model file. The module descriptor `com.mbeddr.cpp.demos.msd` was never committed on any branch, and it was not git-ignored either. Nothing refers to the module: it is not in `.mps/modules.xml`, not in any build script, and no other model imports it. The only later change is the 2021 directory move (`7ea430f000` "moved cpp to main directory"), which did not change the file.
    Impact: MPS has never loaded the model, so every migration from 2018 to 2026.1 skipped it, and it still holds pre-migration data. Example: the old-format enum values `<property role="FysoG" value="public" />` at lines 735, 1611 and 1623, where migrated models use `2Ai0Gt9ODIs/public`. The model checker, tests and builds never see it, so it doesn't break anything, but it is dead code that looks like a maintained demo.
    Handling: left as is for now. Options: (a) delete it, since it can be restored from git history; (b) restore it by writing a new `.msd`, adding it to the project, running the Migration Assistant and fixing the remaining errors. The state is identical on `main` (upstream 2026.1)

20. **`OperatorOverloadDeclaration` named `operator` triggers its own "reserved keyword" error.**
    The checking rule `check_IIdentifierNamedConceptOperator` (`com.mbeddr.cpp.operator_overload.typesystem`) reports an error on every `IIdentifierNamedConcept` whose name is `operator`. `OperatorOverloadDeclaration` is itself an `IIdentifierNamedConcept`, and the older declarations store exactly that name (13 instances project-wide; newer ones are named `operatorOverload`). Result: 8 errors in `test.ex.com.mbeddr.cpp.operatorOverloading` (root `OperatorOverloading`). The 5 instances named `operator` in `test.ts…operatorOverloading@tests` don't trigger the rule; still to be understood.
    Impact: real checker errors in a test model that is otherwise correct. On the old fork branch they only disappeared because the clang commit rewrote the fixture with new names; the rule was never fixed.
    Handling: Fix the cause (exclude the declaration from the rule, or normalise the stored name) rather than renaming test data.

21. **`assert-equals` on an `int` method result reports "type int is not a subtype of long double".**
    `test.ex.com.mbeddr.cpp.methods`, root `Methods`, test case `TC1`: `assert-equals(1) someClass.someIntMethod() == 0;` where `someIntMethod()` returns the unsized C type `int`. The error comes from mbeddr's `typeof_StructuredBinOpAssertStatement` (`com.mbeddr.core.unittest.typesystem`). The `int32` and `boolean` variants in the same test don't fail.
    Impact: 1 checker error in a test model; the cause (type-size configuration vs. the mbeddr unittest rule) has not been investigated yet.
    Handling: first check whether it belongs to mbeddr.cpp or to upstream mbeddr.

22. **`test.ts` fixture data errors that are not deliberate negative tests.**
    Three checker errors in `test.ts.com.mbeddr.cpp` carry no `NodeErrorCheckOperation` marker:
    - `dynamicmemory@tests`, root `NewDelete`: `new SomeClass(500)` calls a constructor declared without parameters ("wrong number of arguments. Expected: SomeClass()"). Present since the fixture was written in 2018 (`1a0b95a820`).
    - `method@tests`, root `MethClassMemberSpecifier`: `inlineConstexprMethod()` declares return type `SomeClass` but has an empty body ("Return expected"). The test only asserts the constexpr warning.
    - `templates@tests`, root `FunctionTemplates`: `identity <1> (...)` carries the error marker on the call, but the error ("argument must be a type") is reported on the child `TemplateValueArg`, so it stays unmarked.
    Impact: the suite passes (221/221), but the checker never comes up clean for `test.ts`.
    Handling:  fix the fixture data or move the marker to the node that actually gets the error.

23. **Mapping label `constructorDeclToSignature` declares the wrong output concept.**
    In `com.mbeddr.cpp.modules.gen` (`main@generator`), the label declares source and target concept `ClassConstructorDeclaration`, but its only three users are `$LOOP$` macros on `MethodPrototype` template nodes in the `ClassRecursion` template (header prototypes of protected, private and public constructors). The consumer in `mainCppModulesGen` reads it as `node<ClassConstructorDeclaration>`.
    Impact: 3 errors "Label target is not compatible with template node". These are the only unsuppressed errors in `modules.gen`; every other one is suppressed template scaffolding. Unchanged since the 2018 code base (`c146f8ac9e`).
    Handling: needs a decision on the label's target concept and on the consumer's cast.

B. Bug that lives in mbeddr (upstream), not mbeddr.cpp — only worked around here

1. UnitTestUtil_boolToStr in mbeddr.core's bundled unit-test C runtime (com.mbeddr.core.unittest, languageAccessories/runtime.mps) returns C string literals ("true"/"false") from a function declared to return non-const char* — invalid C++ under any -std= version. This is why -fpermissive is permanently required in every test.ex BuildConfiguration, regardless of C++ standard. Confirmed unfixed and unchanged across mbeddr versions from 2022.3.26500.b633ef3 (what we vendor) through the newest 2026.1 branch. Not fixable from mbeddr.cpp — would need a fix or bug report upstream in mbeddr.core; once fixed, -fpermissive could potentially be dropped and -std=c++14+ revisited.

