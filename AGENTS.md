# synology-tools

Level: Everything

Use `KofTwentyTwo/standards` on `main` at `~/.local/share/standards`. For a fresh copy, run `git clone --depth 1 --branch main git@git.kof22.com:KofTwentyTwo/standards.git ../kof-standards` in bash.
Read `CORE.md`, `practice/agents.md`, `code/README.md` and `practice/changes.md`. For the files you change, see `code/shell.md`, `practice/infrastructure.md`.

## Commands

Read `practice/infrastructure.md` before changing storage handling.

```bash
for script in ./*.sh; do bash -n "$script" || exit 1; done
```

## Map

`attach_syno_disks.sh` manages disks. `create_syno_vm.sh` and `create_syno_vm_keepdata.sh` take different storage paths.

## Traps

Use syntax checks only on the development host. Running the scripts can modify virtual machines and attached storage.

## Differences

The forge names `develop` as the default branch. Use it as the base for new work unless the project specifies a different target.
