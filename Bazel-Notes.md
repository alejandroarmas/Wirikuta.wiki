### Targets

Each target is uniquely identified by a label. Targets can be source files, generated files, and rules.
```
@myrepo//my/app/main:app_binary
```
- Repository name: `@myrepo//`.
 - When referencing same repo, abbreviated: `//`
- Fully qualified package name: `@myrepo//my/app/main`
- Unqualified target name: `app_binary`.


Here we see the target `my_app` using the `cc_binary` rule.
```
# BUILD

cc_binary(
    name = "my_app",
    srcs = ["my_app.cc"],
    deps = [
        "//absl/base",
        "//absl/strings",
    ],
)
```

### Build Files

Each build file is evaluated using the Starlark language. Cannot perform I/O in these files, contain function definitions, or `if`/`else` statements. 

`*_binary` rules build executable programs in a given language
- The binary executable is found in `$(BINDIR)/my/program`.

`*_library` rules specify separately-compiled modules. Libraries, tests, and executables depend on libraries.

### Visibility

Controls how one may use your target inside of an attribute, such as `deps` in the `cc_library` rule. Visibility is only allowed if targets `A`, `B` are inside of the same package, or `A` grants the package of `B` visibility. **Packages are the unit of granularity** for controlling access. It is controlled using the visibility attribute for a target. For [example](https://bazel.build/concepts/visibility#visibility-specifications)

A cleaner way of having several targets visible to the same set of packages, use a `package_group`. 
