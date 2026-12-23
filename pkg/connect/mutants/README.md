# connect.mutants

Checks the tests of [`connect`](../README.md) rather than its code. It puts one bug at a time into the source, runs `blood test pkg/connect/`, and fails if any bug goes unnoticed. The bugs are listed in `mutants.blood`.

It edits the source files in place and puts them back after each bug, so commit first. From the repo root:

```sh
blood build connect.mutants.main -o target/connect-mutants
target/connect-mutants
```

When you change a line that a bug refers to, the run says so: update that entry.
