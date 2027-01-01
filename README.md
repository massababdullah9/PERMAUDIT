# permaudit

Shows the host access your Blood manifest gives to dependencies, and what changed.
Built and tested with Blood 0.0.30 on Linux (needs Clang 16+).

```sh
blood test
blood build -o permaudit
./permaudit show package.blood
./permaudit diff examples/old.blood.txt examples/new.blood.txt
./permaudit show examples/real.blood.txt
./permaudit prune ../myproject   # finds permissions you can remove
```

Exit codes: `0` nothing to report, `1` new or removable access, `2` wrong usage or setup.

`prune` works on a copy of your project (`<folder>.permaudit-tmp`), removes one
permission at a time and reruns `blood pkg lock` and `blood check`.
It needs `blood` on your PATH and only edits `package.blood` in that folder.
Test each removal yourself: permissions are tried one at a time, not together.

## In CI
```sh
git show origin/main:package.blood > /tmp/old.blood
./permaudit diff /tmp/old.blood package.blood
```

## Limits of this version
- Reads one manifest at a time. In a workspace, check `workspace.blood` and each `package.blood` separately.
- `show` and `diff` report what is granted, not what the code actually uses.
- Ignores `allow_callbacks` and package-level `caps`.
- Uses its own small manifest reader, not the compiler's.

## Next
1. Report `allow_callbacks`.
2. Support `workspace.blood` in `prune`.
