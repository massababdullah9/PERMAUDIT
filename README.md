# permaudit

Shows the host access your Blood manifest gives to dependencies, and what changed.
Built and tested with Blood 0.0.30 on Linux (needs Clang 16+).

```sh
blood test
blood build -o permaudit
./permaudit show package.blood
./permaudit diff examples/old.blood.txt examples/new.blood.txt
./permaudit show examples/real.blood.txt
```

Exit codes: `0` no new access, `1` new access, `2` wrong usage.

## In CI
```sh
git show origin/main:package.blood > /tmp/old.blood
./permaudit diff /tmp/old.blood package.blood
```

## Limits of this version
- Reads one manifest at a time. In a workspace, check `workspace.blood` and each `package.blood` separately.
- Reports what is granted, not what the code actually uses.
- Ignores `allow_callbacks` and package-level `caps`.
- Uses its own small manifest reader, not the compiler's.

## Next
1. Report `allow_callbacks`.
2. Find grants that can be removed while `blood check` still passes.
