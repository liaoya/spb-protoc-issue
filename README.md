# spb-protoc (simple-protobuf v1.1.0) type resolution failures

Tool: spb-protoc v1.1.0 (tag from github.com/tonda-kriz/simple-protobuf), built from source.
Each case: run `spb-protoc --cpp_out out -I <dir> <root.proto>`. Standard `protoc` accepts all inputs
(only warnings, e.g. unused import). Expected: every root compiles.

## Rule 1: unqualified reference to a type in another file fails (even in the same package)
    spb-protoc --cpp_out out -I rule1-cross-file-unqualified rule1-cross-file-unqualified/user.proto
    # user.proto:7:3: type can't be resolved          (exit 1)
    spb-protoc --cpp_out out -I rule1-cross-file-unqualified rule1-cross-file-unqualified/user_qualified.proto
    # OK (exit 0)  -- same file with fully qualified name `repro.shared.Base`

## Rule 2: qualified reference to a type defined in the same file fails
    spb-protoc --cpp_out out -I rule2-same-file-qualified rule2-same-file-qualified/same_file.proto
    # same_file.proto:9:3: type can't be resolved     (exit 1)
    spb-protoc --cpp_out out -I rule2-same-file-unqualified rule2-same-file-unqualified/same_file.proto
    # OK (exit 0)  -- unqualified `Inner`

## Rule 3: a shared dependency referenced by two files in one import closure fails (order does not matter)
    spb-protoc --cpp_out out -I fail fail/root.proto
    # fail/root.proto:5:9: fail/mid.proto:7:3: type can't be resolved   (exit 1)
    spb-protoc --cpp_out out -I pass pass/root.proto
    # OK (exit 0) -- only the import order differs
    spb-protoc --cpp_out out -I shared-references shared-references/*.proto
    # shared-references/root.proto:5:9: shared-references/derived2.proto:7:3: type can't be resolved   (exit 1)
    # In this case, `root` imports `derived1` and `derived2`, and both import `base.proto`
    # This case is not fixable by changing the import order or the file layout in the repository
