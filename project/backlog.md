<!-- markdownlint-disable MD007 -- Unordered list indentation -->
<!-- markdownlint-disable MD010 -- No hard tabs -->
<!-- markdownlint-disable MD041 -- First line in a file should be a top-level heading -->

<!-- TOC ignore:true -->
# Project backlog

<!-- TOC ignore:true -->
## Table of contents

<!-- TOC -->

- [Introduction](#introduction)
- [Issues](#issues)
- [Old format](#old-format)
	- [Bugs](#bugs)
	- [Features and enhancements](#features-and-enhancements)
	- [Done](#done)
		- [Done - Bugs](#done---bugs)
		- [Done - Features and enhancements](#done---features-and-enhancements)
	- [Deferred](#deferred)
	- [Canceled](#canceled)
- [Template](#template)

<!-- /TOC -->

## Introduction

Going forward, new issues in the new template at the bottom of this file, will go in the '## New format' section only. No more status emojis. Refer to '## Reference' for sort order. Issues in the old format (with status emojis) won't be refactored, but will continue to be worked until moved to closed, canceled, or deferred sections, and emojis updated. (Eventually this will all be moved to nano-git-db anyway. This new template is an intermediate effort to make issues going forward more structured and importable.)

This is a product backlog just for pre-v1.0.0 release. After that, bugs, features, and enhancements will be managed in Github Issues, and/or [todo.md](../todo.md)

Where two items conflict, the one listed first is the desired behavior.

## Issues

- The planned container cleanup prunes every project's docker build cache
	- ID: 2026110311291917
	- Type: Bug
	- Status: Queued
	- Severity: High
	- Opened: 20261103-112919
	- Opened by: JC
	- Related IDs: 2026102416284794, common 2026110311291900
	- Incorrect behavior: Item 2026102416284794 plans `docker builder prune -f --filter until=168h` at the end of a run, from common's `Cleanup after a run` rule. That prunes docker's default builder, which every project shares, so it would drop any other project's cache once it's a week unused.
	- Expected behavior: Leave the prune out of the cleanup. Docker trims the cache itself on b23, through `builder.gc` in `/etc/docker/daemon.json`. Cache unused for a week goes first, then the rest is cut to 120 GB, or further when the disk is under 10% free, but never below 20 GB. The rest of the cleanup item stands.
	- Decisions:
		- Don't move to a buildx builder of the project's own instead. shcl tried that on 2026-11-02. A cold build of a 2 GB image took 299 s against 266 s on the default builder, and the builder kept a second 3 GB copy of the layers for a week. shcl is going back to the default builder. (JC, me)
	- Estimated effort: Low

- `install_dev.bash` downloads from the old `t00mietum/tukzedo-linux` repo, which returns 404
	- ID: 2026112615383079
	- Type: Bug
	- Status: Queued
	- Severity: High
	- Opened: 20261126-153830
	- Opened by: t00mietum
	- Test environment: tukzedo Debian 13 guest t2nsn, `main` at 4cfe62c.
	- Incorrect behavior: `GITHUB_URL_DOWNLOAD_PREFIX` and `GITHUB_URL_API` still point at `t00mietum/tukzedo-linux`. The repo is in the `tukzedo` org now, so every download fails with 404. `dev` has the same lines.
	- Expected behavior: The installer downloads from `tukzedo/tukzedo-linux`. The README.md and FAQ.md links that still name `t00mietum/tukzedo-linux` move too.
	- Reproduced: Yes, 20261126, on t2nsn. A copy with only the org name changed installed fine.
	- Estimated effort: Low

- The UKI has the system's SSH host private keys when the initrd's own host keys exist only as `.pub` files
	- ID: 2026112616374532
	- Type: Bug
	- Status: Queued
	- Severity: High
	- Opened: 20261126-163745
	- Opened by: t00mietum
	- Test environment: tukzedo Debian 13 guest t2nsn, and its clone vmTC01.
	- Incorrect behavior: t2nsn has `/etc/ssh/dracut_ssh_host_ed25519_key.pub` and `/etc/ssh/dracut_ssh_host_rsa_key.pub`, but not their private halves. The `46sshd` dracut module's `module-setup.sh` looks for `/etc/ssh/dracut_ssh_host_*_key`, doesn't find any, and falls back to the system's `/etc/ssh/ssh_host_*_key`. So the system's real SSH host private keys are in every UKI on the unencrypted ESP, and in every `/boot/initrd.img-*`. creation.md says they must never be there. `tkz_rebuild-uki` didn't catch it, since its `ssh_host` check passes on any host key in the initrd.
	- Expected behavior: `tkz_rebuild-uki` refuses to build when `46sshd` is in use and any `dracut_ssh_host_*_key` private key is missing, and its check fails when a host key in the initrd matches one in `/etc/ssh/ssh_host_*_key`. An install where this happened gets new initrd host keys and new system host keys, since the old system keys could be read from the ESP. Old UKIs, initrds, ESP backups, and UKI backup archives that have the old keys get deleted.
	- Reproduced: Yes, 20261126, on t2nsn's ESP and `/boot`. Only the vmTC01 clone is fixed so far.
	- Estimated effort: Low
	- Progress log:
		- 20261127: t2nsn fixed by hand too. New system and initrd host keys, every UKI and initrd rebuilt, and each one checked to have only the initrd key. The `tkz_rebuild-uki` checks are still to do.

- Pre-next-cut: Updates to CICD script flags (do next)
	- ID: 2026101911150100
	- Type: Enhancement
	- Status: Queued
	- Priority|Severity: High
	- Opened: 20261019-111500
	- Opened by: t00mietum
	- Related IDs: 2026101911150104
	- Requirements:
		- Rename `--ci` to `--gate`.
		- `--quick`:
			- Runs whatever linting, validation, and testing steps are very quick.
			- Cross-compiles whatever is fast. E.g. maybe skip slow arm64.
			- Skips anything requiring an external host.
		- No flags by default does everything.
		- The other existing flags can stay.

- `tkz_rebuild-uki` no longer updates or signs `BOOTX64.EFI` on an ESP without shim
	- ID: 2026112615383080
	- Type: Bug
	- Status: Queued
	- Severity: Avg
	- Opened: 20261126-153830
	- Opened by: t00mietum
	- Test environment: tukzedo Debian 13 guest t2nsn, installed before the shim layout.
	- Incorrect behavior: The script expects shim at `EFI/BOOT/BOOTX64.EFI`, and signs systemd-boot into `EFI/BOOT/grubx64.efi` beside it. On an older install `BOOTX64.EFI` is systemd-boot itself, so nothing updates it anymore. After a full upgrade, t2nsn still boots the systemd-boot from August.
	- Expected behavior: The script either moves an older ESP to the shim layout, or keeps signing systemd-boot over `BOOTX64.EFI` when there's no shim. It says which one it did.
	- Reproduced: Yes, 20261126, on t2nsn after `apt full-upgrade` and a UKI rebuild.
	- Estimated effort: Avg

- Pre-next-cut: Builds clean up stale artifacts and side effects
	- ID: 2026101911150102
	- Type: Enhancement
	- Status: Queued
	- Priority|Severity: Avg
	- Opened: 20261019-111500
	- Opened by: t00mietum
	- Requirements:
		- Verify or ensure that builds clean up *stale* artifacts and side effects when they're done: caches, container cruft, tmp files, etc.

- Pre-next-cut: CICD `--leakcheck` and `--no-leakcheck`
	- ID: 2026101911150104
	- Type: Enhancement
	- Status: Queued
	- Priority|Severity: Avg
	- Opened: 20261019-111500
	- Opened by: t00mietum
	- Parent ID: 2026101714415242
	- Related IDs: 2026101911150100
	- Requirements:
		- CICD has both `--leakcheck` and `--no-leakcheck`.
			- `--leakcheck` is useful to add back in for `--quick`.
			- `--no-leakcheck` is useful to exclude from the default, or with `--quiet`.

- CICD reset: containers
	- ID: 2026102416284793
	- Type: Task
	- Status: Queued
	- Priority|Severity: High
	- Opened: 20261024-162847
	- Opened by: t00mietum
	- Related IDs: 2026102416284801
	- Requirements:
		- Sweeping override, 2026-10-24: this supersedes any earlier decision on this project that conflicts with it.
		- There's no pipeline yet. The test harnesses and shellcheck run in a pinned Debian 13 image from a recipe in the repo, with what the namespace tests need to run inside it.
		- A missing docker falls back to the host with one line, and never fails a run. `--no-container` runs on the host on purpose.
		- Nothing in a run touches the live system. The boot and login checks stay by hand on a test box.

- CICD reset: container cleanup
	- ID: 2026102416284794
	- Type: Task
	- Status: Queued
	- Priority|Severity: High
	- Opened: 20261024-162847
	- Opened by: t00mietum
	- Prereq IDs: 2026102416284793
	- Requirements:
		- Sweeping override, 2026-10-24: this supersedes any earlier decision on this project that conflicts with it.
		- Every container, image, and volume gets `dev.project=tukzedo-linux` and `dev.run=<run folder name>`, and containers are named `tukzedo-linux-<run folder name>-<step>`.
		- Containers run with `--rm`, unless `--keep-temp` was passed. The run's containers are removed by label at its end, on failure and Ctrl+C too.
		- The project's dangling images go, and older tags once a newer one has passed, keeping the current tag and the one before it. Then `docker builder prune -f --filter until=168h`.
		- Nothing without the project's label is touched. The end of the run says what it removed and about what that freed.

- CICD reset: CPU and priority
	- ID: 2026102416284795
	- Type: Task
	- Status: Queued
	- Priority|Severity: High
	- Opened: 20261024-162847
	- Opened by: t00mietum
	- Requirements:
		- Sweeping override, 2026-10-24: this supersedes any earlier decision on this project that conflicts with it.
		- Half the logical CPUs, or a quarter when the 1-minute load is over half the CPU count, checked at the start and before each step. Worked out once, and passed to anything that runs in parallel, such as `xargs -P` for shellcheck.
		- Everything runs under `nice -n 19`, plus `ionice -c 3`. Containers get `--cpus` and `--cpu-shares 256`, and `nice` inside.

- CICD reset: standard flags
	- ID: 2026102416284796
	- Type: Task
	- Status: Queued
	- Priority|Severity: High
	- Opened: 20261024-162847
	- Opened by: t00mietum
	- Requirements:
		- Sweeping override, 2026-10-24: this supersedes any earlier decision on this project that conflicts with it.
		- It overrides 2026101911150100 and 2026101911150104, which are on the `dev` branch's backlog only. The first renames `--ci` to `--gate`, where `--gate` is now another name for `--backlog-run-quick`, and `--ci` for `--merge-gate`.
		- `cicd.bash` takes the shared flags: none for the default run under about an hour, `--quick`, `--long` with `--slow` as another name, `--leakcheck`, `--no-leakcheck`, `--backlog-run-quick [<area>...]`, `--backlog-run-full`, `--merge-gate`, `--no-container`, `--no-remote`, `--no-sync`, `--keep-temp`, `--list`, `--help`, `--quiet`, and `--message`.
		- The backlog and merge gate runs never dogfood, publish, commit, push, install, sync, rewrite a tracked file, or prompt.
		- A pre-push hook runs `--merge-gate` on a push to `main` only. A push to `dev` or a feature branch isn't gated, and a docs-only push to `main` skips it, with the docs paths in one place the hook reads.

- CICD reset: step output
	- ID: 2026102416284797
	- Type: Task
	- Status: Queued
	- Priority|Severity: High
	- Opened: 20261024-162847
	- Opened by: t00mietum
	- Requirements:
		- Sweeping override, 2026-10-24: this supersedes any earlier decision on this project that conflicts with it.
		- Each step prints the shared lines: a 79 character rule, `[ YYYYmmDD-HHMMSS.NN: Step 1 of 4; Starting Lint ]`, its output, then `PASS Lint` or `FAIL Lint` in the same form.
		- Steps turned off aren't counted, and the first section lists them with the flag or reason.

- CICD reset: test IDs
	- ID: 2026102416284798
	- Type: Task
	- Status: Queued
	- Priority|Severity: High
	- Opened: 20261024-162847
	- Opened by: t00mietum
	- Requirements:
		- Sweeping override, 2026-10-24: this supersedes any earlier decision on this project that conflicts with it.
		- Every test case in the harnesses gets a unique ID, from when it was first committed: whole minutes since 2000-01-01 UTC, in lower-case Crockford base 32. 2 that come out the same take the next free minute, and an ID never changes.
		- The run prints one line per case, such as `PASS decp8 empty input round-trips`, or `FAIL` or `SKIP`.
		- `Test case` rows in the backlog name the IDs beside the case names.

- Pre-next-cut: The core set of CLI tools we settled on goes in Tukzedo-Linux, "underneath" LXQtukz.
	- ID: 2026101609000004
	- Type: Task
	- Status: Queued
	- Opened: 20261016-090000
	- Opened by: t00mietum
	- Related IDs: 2026101609000001, 2026101609000002
	- Note: FYI. The tool list itself isn't in this item yet.

- Tukzedo-Linux, LXQtukz, and tukzdesk should use shcl for config files (latest is v3.0.0-beta1). Named *.shcl.
	- ID: 2026111015271653
	- Type: Task
	- Status: Queued
	- Opened: 20261110-152716
	- Opened by: t00mietum
	- Requirements:
		- Config files our own code reads or writes. A file whose format another program sets, such as LXQt's `.conf` files, `gtk-3.0/settings.ini` or the SDDM theme, stays as it is.
	- Note: here that's `/etc/tukzedo/tunables.conf` and `/etc/tukzedo/usb-unlock.conf`, plus `zfs-pools.conf` on branch `zfs-import`. LXQtukz has its own item.
	- Needs more thought: the initrd reads these files, so it needs a shcl reader that dracut can include. `tkz_zfs-import` may use only bash builtins and a short list of tools, so its reader would have to be plain bash.

- Leak, memory, and static checks in CI/CD, for all code
	- ID: 2026101714415242
	- Type: Task
	- Status: Queued
	- Opened: 20261017-144152
	- Opened by: t00mietum
	- Requirements:
		- The checks cover first-party and third-party code. Vendored code is included.
			- On third-party code, run the leak, memory, and correctness checks named here, not style lints. Style findings in someone else's crate or module aren't ours to fix.
			- CodeQL reports only on source inside the database's root. For its run, vendor the dependencies into the tree first (`cargo vendor`, `go mod vendor`, unpacked sdists for Python).
		- Any report fails the test that made it.
		- Any leak is fixed. If the fix has to wait, it gets a backlog item, and the test that shows it turns the check off with that item's ID beside it.
		- A `--leakcheck` flag adds the slow checks:
			- CodeQL, from a pinned CLI run locally. No hosted service.
			- A soak test. It loops through the program's main actions headless, and fails if the heap at round 2N is larger than at round N by more than a set margin. The heap report is kept as a pipeline artifact.
		- Every tool is pinned and runs in the build container or lint image, never installed on the host.
		- Each new gate is watched to fail before it's trusted, by planting the leak it's meant to catch and seeing it go red.
		- Known-advisory scans run on every full run: `cargo deny check advisories` or `cargo audit`, `govulncheck`, and `pip-audit`. They cover third-party code only, which is the point.
	- Note: Everything else here is Bash, with no leak checks of its own beyond shellcheck.

- Leak, memory, and static checks in CI/CD, for C
	- ID: 2026101714415244
	- Type: Task
	- Status: Queued
	- Opened: 20261017-144152
	- Opened by: t00mietum
	- Parent ID: 2026101714415242
	- Requirements:
		- Every full run builds the whole test suite with AddressSanitizer, LeakSanitizer, and UndefinedBehaviorSanitizer, in a build dir of its own.
			- Any report fails the test that made it.
			- Any leak is fixed. If the fix has to wait, it gets a backlog item, and the test that shows it turns leak detection off with that item's ID beside it.
			- For a full leak stack, rerun the test with `ASAN_OPTIONS=fast_unwind_on_malloc=0`.
			- On a GLib project, set `G_SLICE=always-malloc` and `G_DEBUG=gc-friendly`, or GLib hides blocks from the leak check.
		- Every full run also runs gcc's `-fanalyzer` and the clang static analyzer over every first-party .c file.
			- Before the gate goes live, every existing finding is fixed, or suppressed at the line with a one-line reason. There's no baseline file.
			- They move behind a flag only if a full run measures too slow.
		- A `--leakcheck` flag adds the slow checks:
			- CodeQL, from a pinned CLI run locally. No hosted service.
			- The clang analyzer in cross-file (CTU) mode, so it follows calls across .c files.
			- A heaptrack soak test. It loops through the program's main actions headless, and fails if the heap at round 2N is larger than at round N by more than a set margin. The heaptrack report is kept as a pipeline artifact.
		- Coverity Scan and Infer aren't used. Coverity uploads the build to a third party.
		- Every tool is pinned and runs in the build container or lint image, never installed on the host.
		- Each new gate is watched to fail before it's trusted: plant a leak, a null dereference, and a loop that grows the heap, and see each one go red.
		- Traps:
			- `-fanalyzer` does nothing under `-fsyntax-only`. Compile with `-c -o /dev/null`.
			- With `-Werror`, analyzer findings print as `error: ... [-Werror=analyzer-*]`, not `warning:`. A parser that only looks for warnings counts 0.
			- heaptrack and ASan can't share a build. The soak test uses a plain build.
			- ASan's allocator hides the heap from glibc's own stats, such as `mallinfo2`. A test that reads them should exit as skipped under ASan, not pass.
	- Note: The only C is `source/poc_remap-fhs.c`, a FUSE proof of concept.

- CICD reset: temp files and safe removal
	- ID: 2026102416284799
	- Type: Task
	- Status: Queued
	- Priority|Severity: Avg
	- Opened: 20261024-162847
	- Opened by: t00mietum
	- Requirements:
		- Sweeping override, 2026-10-24: this supersedes any earlier decision on this project that conflicts with it.
		- The test harnesses make their folders under `/tmp`. Each run's folder is `<HOST_TEMP>/tukzedo-linux/<YYYYmmDD-HHMMSS>_<NNN>/` instead, made with a plain `mkdir` and a counter, with `TMPDIR`, `TEMP`, and `TMP` pointed into it.
		- A trap removes it at the end, on failure and Ctrl+C too, through a copy of the shared guard in place of the name checks there now. `--keep-temp` keeps it and prints its path.
		- Each run writes `run.pid` there, and removes the project's own folders older than 2 days whose process is gone.
		- The 5 `rm -rf` calls in the tests go through the guard. The file list is in the private notes.

- CICD reset: version line
	- ID: 2026102416284800
	- Type: Task
	- Status: Queued
	- Priority|Severity: Avg
	- Opened: 20261024-162847
	- Opened by: t00mietum
	- Requirements:
		- Sweeping override, 2026-10-24: this supersedes any earlier decision on this project that conflicts with it.
		- The `tkz_*` scripts that take `--version` print `<name> v<version> build <build>`, then the copyright line. Now they print `<name> version <version>`.
		- The build number is the commit's time in minutes since 2000, in lower-case Crockford base 32, stamped when the scripts are installed. A non-release build adds its date after it, in the viewer's time zone.

- CICD reset: CICD process gaps
	- ID: 2026102416284801
	- Type: Task
	- Status: Queued
	- Priority|Severity: Avg
	- Opened: 20261024-162847
	- Opened by: t00mietum
	- Requirements:
		- Sweeping override, 2026-10-24: this supersedes any earlier decision on this project that conflicts with it.
		- It's related to 2026101714415242, 2026101714415244, and 2026101911150102, which are on the `dev` branch's backlog only.
		- A small `cicd.bash` per the shared CICD rules: remote sync first, shellcheck over every tracked script, the test harnesses, and cleanup.
		- Lint output rotated into `cicd/artifacts/lint/`, with a `--check` that prints only what's new, and shellcheck pinned in one place.
		- The watchdog's regression tests are kept outside the repo. They move into `tests/`.

- Shutdown can wait about 8 minutes on anacron
	- ID: 2026112615383081
	- Type: Bug
	- Status: Queued
	- Severity: Low
	- Opened: 20261126-153830
	- Opened by: t00mietum
	- Test environment: tukzedo Debian 13 guest t2nsn.
	- Incorrect behavior: The first reboot after an upgrade waited about 8 minutes on `anacron.service`, while a daily job finished.
	- Expected behavior: Shutdown waits only a short time for anacron jobs, such as through a drop-in with `TimeoutStopSec=30s`.
	- Reproduced: Once, 20261126, on t2nsn.
	- Possible cause: Debian's `anacron.service` has no stop timeout that ends the wait.
	- Estimated effort: Low

- tukzmon in the NixOS edition
	- ID: 2026102813062962
	- Type: Task
	- Status: Queued
	- Priority|Severity: Low
	- Opened: 20261028-130629
	- Opened by: t00mietum
	- Requirements:
		- The edition's flake takes `tukzmon.url = "github:tukzedo/tukzmon";` as an input, with `tukzmon.inputs.nixpkgs.follows = "nixpkgs";`.
		- The system's modules get `tukzmon.nixosModules.default`, with `programs.tukzmon.enable = true;`.
		- After a rebuild, tukzmon is in the panel's Add New Items list, and its Properties opens `tukzmon-settings`.
		- The edition has no flake yet, so this waits for it. Only XFCE has a tukzmon plugin so far.
		- tukzmon's Nix package and module are its backlog item 2026102621053725.

## Old format

### Bugs

- ◐ b28l stops in the initrd when it boots with no network. After the USB key unlocks LUKS, it fails at about 2 minutes with `rpool_edkh3: no such pool available`, then the emergency shell.
	- Type: Bug
	- Severity: Critical
	- Opened: 20261012-083536
	- Status: Waiting on automated testing
	- Origin: `rd.neednet=1` in the build guide's command line, there since 3486f1e. Seen on the laptop's first boot.
	- Cause: with `rd.neednet=1`, dracut holds its initqueue until the network is up, for up to 2 minutes. The LVM volumes only activate from the initqueue. The stock ZFS import isn't ordered after them, so it ran right after unlock, found no pool, and the mount failed once the wait ran out. With a cable in, it was a race won by about a second.
	- Confirmed: with the link down, the new import step logged the root LV as not active yet at 9s, and imported the pool. dracut's own LVM scan started at 122s.
	- Fixed:
		- `tkz-zfs-import-root.service` runs before the stock import. It activates the `rd.lvm.lv` volumes, then imports the root pool.
		- `rd.neednet=1` is gone from the guide's command line. So are the 2 `rd.net.timeout` options, which belong to dracut's older network module and did nothing here. The network still comes up for SSH unlock, and the boot doesn't wait for it. `tkz_rebuild-uki` warns if `rd.neednet=1` comes back.
	- Test case: `tests/tkz_zfs-import.bash`, cases `unit_root_before_stock_scan` and `lv_inactive`. The first fails on `zfs-import` and passes here. The rest is a boot test with the network on and off.
	- Verified on b28l's drive, booting its own signed UKI with USB unlock:
		- Link up: login prompt, 16.3s from kernel start. The initrd's SSH server answered from DHCP on, at about 2s.
		- Link down: the initrd is done in 11.5s. The login prompt comes at 2min 14s, held by the next bug.
		- Link down with only the import fix, still with `rd.neednet=1`: boots, with the initrd done at 2min 2s.
	- Needs external testing: boot the laptop with the cable out, then with it in. Both should reach the login prompt, with no emergency shell. `journalctl -b -u tkz-zfs-import-root.service` should say the LV wasn't active yet, or was already active.
	- Branch: zfs-import-fixes, merged into zfs-import
	- Commit: 6e4cd4a

- ✔️ With no network, b28l's login prompt waited about 2 minutes after the initrd was done. `open-iscsi.service` waits for `network-online.target` before it checks whether there are any iSCSI targets, and `remote-fs-pre.target`, then `systemd-user-sessions` and every getty, wait for it.
	- Type: Bug
	- Severity: Medium
	- Status: Done
	- Opened: 20261012-115028
	- Origin: `dracut-network`, which the build guide installs, recommends `open-iscsi` and `nfs-common`, so apt installs them. Nothing here uses iSCSI.
	- Measured: in a boot with the link down, `systemd-networkd-wait-online` timed out 2 minutes after the switch to the real system, and `remote-fs-pre.target` and the getty followed within a second. With the link up, the whole boot takes 16s.
	- Probable fix: mask `open-iscsi.service`, `iscsid.service` and `iscsid.socket` in the build guide, or leave the package out. Check `networking.service` from ifupdown too, which is enabled alongside networkd.
	- Fixed: the build guide masks the iSCSI units, and the NFS client units from `nfs-common` with `rpcbind`, right after installing dracut. Nothing here uses either, and the initrd already omits both. Applied the same way on b28l.
	- Verified: on b28l in the VM, a boot with the link down reached the login prompt in 16.2s, down from 2min 14s.
	- Test case: none. It's a guide step; the boot timing above is the check.
	- Branch: mask-iscsi-nfs
	- Closed: 20261012-123500
	- Acceptance signoff: Self-closed: the user chose to mask both.

- `tkz_rebuild-uki --all` leaves the UKIs it already rebuilt unsigned when a later kernel fails to build. With Secure Boot on, the default entry and its fallback won't boot.
	- ID: Code Review 20261012 item 1
	- Type: Bug
	- Severity: Critical
	- Opened: 20261012-090724
	- Origin: e4903f5. No earlier review. Confirmed with stubbed `dracut` and `sbsign`: of 3 kernels, the newest failed for lack of `zfs.ko`, and the other 2 were left unsigned on the ESP.
	- Cause: dracut overwrites each UKI on the ESP in place, and signing waits until every build is done. `set -e` stops at the first failed build. That failure is the newest-kernel-without-ZFS case the n-1 default exists for, and `--all` is the documented deploy step.
	- Probable fix: build each UKI off the ESP, sign and `sbverify` it, then `mv` it into place, one kernel at a time.
	- Progress log:
		- 20261012: Planned with items 12 and 26, one branch. Not coded yet.
			- Build into a work dir under `/var/tmp`, which dracut uses too. Run the module check there, sign into `<uki>.tmp` on the ESP, `sbverify`, `sync`, then `mv`. A failed kernel leaves its old UKI alone.
			- `--all` goes on past a failed kernel, signs or verifies the rest, leaves `loader.conf` as it was, and exits non-zero.
			- The ESP has room for one extra UKI during the swap. The guide makes it 4 GiB, and a UKI is about 90 MiB.
			- Test plan: `tests/tkz_rebuild-uki.bash`, run in `unshare -rm` with stubs for `sudo`, `sleep`, `mountpoint`, `mount`, `zpool`, `dracut`, `lsinitrd`, `sbsign` and `sbverify`. `/etc` gets bind-mounted with `--rbind`, since a plain bind is refused, and then gets a tmpfs of symlinks. `/boot`, `/root`, `/usr/local`, `/var/log` and `/var/tmp` each get a tmpfs.
	- Branch: uki-atomic

- ✔️ `tkz_user migrate` moved the contents of any directory into the user's home, and gave the user ownership, if `~/cache`, `~/tmp` or `~/var` was a symlink to it.
	- ID: Code Review 20261012 item 2
	- Type: Bug
	- Severity: Critical
	- Opened: 20261012-090724
	- Status: Done
	- Origin: 162edaa. No earlier review. Confirmed: the migrate loop run with `zfs` stubbed moved a symlinked target's files into the new home.
	- Cause: `rsync -a` keeps the link, `[[ -d ]]` and the `mv .../*` glob follow it, and `fFixOwnership` then runs `chown -R`. A link to `/etc/mok` or `/root/.ssh` empties it.
	- Probable fix: skip any child that is a symlink.
	- Fixed: a `.cache`, `tmp` or `var` that is a symlink or a file is left as it is, with no dataset of its own. A folder moved aside gets a name with the run's timestamp, so a planted `var.migrating` link isn't followed either. The `chmod 700` in `fFixOwnership` skips symlinks. A `/home/<user>` that is itself a symlink is refused.
	- Swept: every `mv`, `chmod`, `chown`, `cp` and `rsync` in `tkz_user`, the login helper and the watchdog. `rsync -a` and `chown -R` don't follow links, and `cp -rn /etc/skel/.` refuses to write through one. The `tkz_zfs-mount` quarantine is item 5.
	- Test case: `tests/tkz_user_migrate.bash`, case `symlinked_children`.
	- Verified: fails on main, where the files behind the `.cache`, `tmp` and `var.migrating` links were moved, and passes on the branch.
	- Branch: migrate-safety
	- Commit: ce98298
	- Closed: 20261012-105755
	- Acceptance signoff: Self-closed: reproduced, and the test fails before and passes after.

- ◐ A `tkz_user migrate` that fails partway locks the user out. Every later login is refused until the leftover dataset is cleaned up by hand.
	- ID: Code Review 20261012 item 3
	- Type: Bug
	- Severity: Critical
	- Opened: 20261012-090724
	- Status: Waiting on automated testing
	- Origin: 162edaa. No earlier review. Confirmed: the login helper, run against a stubbed `zfs` in that state, refused the login.
	- Cause: the temp dataset gets the automount user property when it is created, keyed to the new password. The login password changes only at the end. An rsync error, a busy unmount or `~/tmp` being a file stops it in between.
	- Probable fix: set the property after the final rename, and add an EXIT trap that rolls back.
	- Fixed: the automount property goes on last, after the password changes. Until then login and the watchdog both ignore the new dataset. Before, the watchdog could also lock the temp dataset in the middle of the copy.
		- An EXIT trap undoes each finished step in reverse: the password hash, the new dataset's place, then the old home with its mountpoint and canmount. It destroys the copy only once the old home is back, and only if its guid still matches. Ctrl-C rolls back too.
		- A `~/tmp` that's a file no longer stops it, per item 2.
	- Test case: `tests/tkz_user_migrate.bash`, cases `fail_rsync`, `fail_child_create`, `fail_chpasswd`, `fail_set_property`, `interrupted_during_copy`, `killed_during_copy` and `tmp_is_a_file`.
	- Verified: all 7 fail on main and pass on the branch, with a fake zfs. Each runs the real login helper, which takes the old password after a failed migrate.
	- Needs external testing: real ZFS on a test host with a throwaway user. Run `tkz_user migrate` to the end once. Then run it again on another user, and stop it partway: Ctrl-C during the copy, and a root shell sitting in the old home, which makes its unmount fail. After each failed run, the old home should be back and mounted, `zfs list` should show no `_migrating-` dataset, and the user should log in with the old password.
	- Branch: migrate-safety
	- Commit: ce98298

- ✔️ Any user can stop the logout watchdog, and can block encrypted-home logins, by creating a lock file first.
	- ID: Code Review 20261012 item 4
	- Type: Bug
	- Severity: Critical
	- Opened: 20261012-090724
	- Status: Done
	- Origin: 1edc04a (watchdog), afcb24a (`tkz_zfs-mount`), 162edaa (`tkz_user`). No earlier review. Confirmed downstream: with a lock file root couldn't open, `tkz_zfs-mount` failed and the login helper refused the login.
	- Cause: the locks sit in `/dev/shm` and `/run/lock`, which are world-writable and sticky. With `fs.protected_regular=2`, root can't open a file another user created there. The PAM line is `requisite`, and the fallback only covers a missing helper, not a failing one.
	- Sweep: `tkz_zfs-crypthome_logout-watchdog`, `tkz_zfs-mount`, `tkz_user`.
	- Probable fix: a root-only dir such as `/run/tkz/`, or `flock` on the script file itself.
	- Fixed: the watchdog and `tkz_zfs-mount` keep their locks in `/run/tkz`. Each creates it mode 0700, and refuses to run if it's a symlink or isn't owned by root. Only root can create anything in `/run`, so nobody else can plant or hold a lock there. The watchdog's log buffer moved there too.
		- An older `tkz_startup-log` made `/run/tkz` mode 0755, so the scripts tighten it. `tkz_startup-log` now makes it 0700.
		- A lock on the script file itself was ruled out. Any user can read the file, so any user can flock it.
		- The login helper no longer calls the old `x9startup-log`. Where that's still installed, it wrote to `/dev/shm` as root at every login.
	- Swept: every `flock`, `mktemp`, `/dev/shm`, `/run/lock`, `/tmp` and `/var/tmp` in `filesystem/`, `utility/`, `tests/` and the guides. The `tkz_zfs-mount` bind scratch dir and the `tkz_user migrate` temp mount are directly in `/run`, which only root can write. `tkz_startup-log` uses `/run/tkz` for root, and the caller's own runtime dir otherwise. On main `tkz_user` took no lock. Its new `hold` takes the watchdog's lock, in `/run/tkz`.
		- Not on main: `tkz_user passwd` on the `keyring-passwd` branch takes the watchdog's lock at the old `/dev/shm` path. Split off as the next item.
	- Test case: `tests/tkz_locks.bash`, cases `watchdog_lock_root_only`, `watchdog_planted_flock`, `watchdog_planted_dir`, `mount_lock_root_only`, `mount_planted_dir`, `run_dir_tightened`, `run_dir_symlink`, `run_dir_not_root` and `parity_run_dir`. The `*_root_only` cases check every lock held during a run, so a new lock in a shared folder fails them too. They also fail on any file left in `/dev/shm` or `/run/lock`.
	- Verified: all 9 fail on main and pass on the branch. A held flock or a folder at the old watchdog lock path kept the watchdog from locking a home, and a folder at the old mount lock path refused the login. The watchdog regression tests in private notes and `tests/tkz_user_migrate.bash` still pass.
	- Branch: run-tkz-locks
	- Commit: b511564
	- Closed: 20261012-111600
	- Acceptance signoff: Self-closed: reproduced, and the tests fail before and pass after.

- On the `keyring-passwd` branch, `tkz_user passwd` takes the logout watchdog's lock at the old `/dev/shm` path. With item 4's fix in, it no longer keeps the watchdog off a home it has open, and any user can make it wait 5 minutes and fail.
	- Type: Bug
	- Severity: High
	- Opened: 20261012-111600
	- Origin: 4ea029d. Split from Code Review 20261012 item 4.
	- Probable fix: call `fTakeWatchdogLock`, which `tkz_user` has on main. Merging main into `keyring-passwd` conflicts on the `watchdogLock` line, which is the spot to change.
	- Note: per the 20261012 rule, the fix goes on a branch off `keyring-passwd`.

- `tkz_zfs-mount` quarantine follows a symlink named `.tkz_premount-quarantine`. Root then makes the target mode 700 and moves files into it.
	- ID: Code Review 20261012 item 5
	- Type: Bug
	- Severity: High
	- Opened: 20261012-090724
	- Origin: afcb24a. No earlier review. The mechanism is confirmed in a simulation. A user can plant the link wherever a raw mountpoint dir sits under a dir they can write, such as a home whose child datasets were partly unmounted.
	- Probable fix: refuse a base that is a symlink or not owned by root, and create it with `mkdir -m 700` without `-p`.

- ✔️ On branch `zfs-import`, `tkz-zfs-import.service` could be skipped silently at boot, because it ran its script from `/usr/local`, which may not be mounted yet.
	- ID: Code Review 20261012 item 6
	- Type: Bug
	- Severity: High
	- Opened: 20261012-090724
	- Status: Done
	- Origin: e932ac2, unmerged. No earlier review. Confirmed: on b28l, the `usr-local.mount` the ZFS mount generator makes is ordered only after `-.mount`, and nothing orders the unit after it.
	- Cause: `/usr/local` is its own dataset, and the unit has `DefaultDependencies=no` with nothing ordering it after `usr-local.mount`. When the mount loses the race, `ConditionFileIsExecutable` skips the unit with no error, so the cache file stays and declared pools aren't imported. ExecStop can lose the same race at shutdown.
	- Probable fix: install the script under `/usr/sbin` as the initrd does, and run it from there.
	- Fixed: the script is `/usr/sbin/tkz_zfs-import` now, the same path as in the initrd, in the mirror, both units, the dracut module, the guide and the `tkz_rebuild-uki` check.
	- Swept: the other tkz units run from `/usr/local/sbin`, but each is `After=local-fs.target`.
	- Test case: `tests/tkz_zfs-import.bash`, case `unit_no_usr_local`. It fails on `zfs-import` and passes here.
	- Verified: on b28l the unit ran at each test boot from `/usr/sbin`.
	- Branch: zfs-import-fixes, merged into zfs-import
	- Commit: 6e4cd4a
	- Closed: 20261012-115028
	- Acceptance signoff: Self-closed: the test fails before and passes after.

- ◐ On branch `zfs-import`, `zfs_force=1` force-imports every pool the initrd can see. The docs and `zfs-pools.conf` say pools outside the list are never forced.
	- ID: Code Review 20261012 item 7
	- Type: Bug
	- Severity: High
	- Opened: 20261012-090724
	- Status: Waiting on automated testing
	- Origin: e932ac2, unmerged. No earlier review. Confirmed in Debian's 90zfs source (2.3.9): `zfs_force=1` adds `-f` to the initrd's `zpool import -aN` scan.
	- An external pool, or a disk passed through from another running host, gets force-imported at boot. That can corrupt it.
	- Against: the recorded "keep every import layer" decision lists `zfs_force=1` as a layer. Dropping it reverses that. Correcting the docs does not.
	- Note: the error text "rpool_edkh3: no such pool available" points more toward the scan racing LVM than toward a stale hostid. The retry with `lvchange -ay` covers that case without `-f`. Check `journalctl -b` on b28l before deciding.
	- Decisions: 20261012. Force-import only pools whose devices are inside the LUKS container. Pools outside it are never forced, whether or not they are in `zfs-pools.conf`. This replaces the blanket `zfs_force=1` layer.
	- Note: measured since. The laptop stall was the scan racing LVM, not a stale hostid. See the first bug.
	- Fixed: per the Decisions row. `zfs_force=1` is gone from the guide, and `tkz_rebuild-uki` warns if it's on the command line. `tkz_zfs-import` forces a pool only when every device of it is inside a LUKS container named by `rd.luks.name` or `rd.luks.uuid`. It lists the pool with a `-d` for each device inside the container, needs it to show `ONLINE` there, and then imports with the same `-d` list. Any other pool is never forced, and the log says why. Only zpool's "in use from another system" refusal leads to `-f`.
		- The note about keeping every import layer is updated to match.
	- Test case: `tests/tkz_zfs-import.bash`, cases `stale_hostid_inside_luks`, `stale_hostid_luks_uuid_form`, `stale_hostid_outside_luks`, `stale_hostid_partly_outside` and `stale_hostid_no_luks`. The last 3 fail on `zfs-import`, which forced those pools. Taking out the device check fails `stale_hostid_outside_luks`, and taking out the `ONLINE` check fails `stale_hostid_partly_outside`.
	- Verified: on b28l, the script finds the LUKS container and both LVs on it, and `zpool import -d` accepts device paths.
	- Needs external testing: a boot after the root pool was last imported under another hostid and not exported. The journal should show "Imported 'rpool_<mUID>' with -f".
	- Branch: zfs-import-fixes, merged into zfs-import
	- Commit: 6e4cd4a

- ✔️ On branch `zfs-import`, a hung `zpool`, `lvm` or `udevadm` call in the initrd hung the boot forever, with no emergency shell.
	- ID: Code Review 20261012 item 8
	- Type: Bug
	- Severity: High
	- Opened: 20261012-090724
	- Status: Done
	- Origin: e932ac2, unmerged. No earlier review. Confirmed with a stub `zpool import` that sleeps: the script ran past its own deadline, which is only checked between attempts.
	- Cause: `tkz-zfs-import-root.service` has `TimeoutStartSec=infinity`, and its comment says the script stops itself.
	- Probable fix: `TimeoutStartSec=5min`.
	- Fixed: `TimeoutStartSec=5min`, which leaves room past the script's 60s default for one slow try. The guide says `rd.tkz.zfs_import_timeout=` goes up to about 4 minutes.
	- Test case: `tests/tkz_zfs-import.bash`, case `unit_root_timeout`. It fails on `zfs-import`, where the timeout is infinite, and passes here.
	- Branch: zfs-import-fixes, merged into zfs-import
	- Commit: 6e4cd4a
	- Closed: 20261012-115028
	- Acceptance signoff: Self-closed: the test fails before and passes after.

- The build guide's recovery steps fail. The copy of `tkz-vars.sh` it says to save has no UUIDs, and the ESP gets mounted twice, so `zpool export` fails at the end.
	- ID: Code Review 20261012 item 9
	- Type: Bug
	- Severity: High
	- Opened: 20261012-090724
	- Origin: 162edaa. No earlier review. Confirmed from the guide's step order.
	- The guide says to copy the file off before partitioning, and the UUIDs are appended after. "Get back in" then opens LUKS and mounts by empty UUIDs.
	- "Get back in" mounts the ESP, then "Enter the chroot" mounts it again. Teardown unmounts it once, so the root stays busy, and the next import needs `-f`.

- The build guide's large-key-file advice uses the wrong `cryptsetup` flag. Followed as written, USB unlock silently falls back to the passphrase prompt.
	- ID: Code Review 20261012 item 10
	- Type: Bug
	- Severity: Medium
	- Opened: 20261012-090724
	- Origin: 162edaa. No earlier review. Confirmed against the `cryptsetup-luksAddKey` man page.
	- For `luksAddKey`, `--keyfile-size` limits the existing key. The new key file needs `--new-keyfile-size`. The keyslot ends up holding the whole file, while `usb-unlock` reads only `KEYFILE_SIZE` bytes. The test step after it also lacks `--keyfile-size`.
	- Sweep: the same advice is in the `usb-unlock.conf` comment.

- The build guide and README say a USB key file that is one photo among many doesn't stand out. Its stick UUID and path are stored in plain text in the UKI on the unencrypted ESP.
	- ID: Code Review 20261012 item 11
	- Type: Bug
	- Severity: Medium
	- Opened: 20261012-090724
	- Origin: 162edaa. No earlier review. Confirmed: `99usb-unlock/module-setup.sh` installs `/etc/tukzedo/usb-unlock.conf` into the initrd, so `lsinitrd` on a stolen drive names the file.
	- The default key name `.keys/<mUID>.hex` also matches the plaintext LUKS label.
	- Probable fix: state the exposure plainly. Hiding the path needs a different design, filed under enhancements.

- `tkz_rebuild-uki`'s preflight only warns, and part of it never runs. A renamed `zz-rebuild-uki` hook or a missing `x-systemd.after` lets the build go ahead after a 10-second pause.
	- ID: Code Review 20261012 item 12
	- Type: Bug
	- Severity: Medium
	- Opened: 20261012-090724
	- Origin: d935ca0 and ff0ddbf. No earlier review. Confirmed by reading.
	- details.md calls the preflight a hard assert. `requiredFiles` (the usb-unlock module, `/root/.ssh/*`) is filled but never checked. Branch `zfs-import` adds the `forbiddenModules` check and leaves `requiredFiles` alone.
	- The local array is declared as `...DirsAndOrContent`, while the code uses `...DirsOrContent`, so the real array is an accidental global.
	- Progress log:
		- 20261012: Planned, not coded yet.
			- `REQ` and `FORB` stop the build. New `WANT` and `AVOID` only warn. The preflight moves ahead of the zpool cachefile clear, so a failed check changes nothing.
			- Hard: the `zz-rebuild-uki` hook, the `/boot/efi` fstab `x-systemd.after`, `rd.luks.name`, `rd.lvm.lv` and `root=ZFS=` in `uki-cmdline.conf`, `loader.conf`, and the MOK key and cert when signing.
			- Warn: the rest, since a generic initrd pulls in crypt, lvm and zfs anyway, and the module check after the build sees what's really in it. The `requiredFiles` entries become `WANT` rows, and the array goes away.
			- Merging `zfs-import`: make its 2 command-line `FORB` rows `AVOID`, since that branch documents them as warnings. Its `REQ` rows for `tkz_zfs-import` and the dracut module can stay hard.
	- Branch: uki-atomic

- The helper scripts in `utility/` don't work. `do_init.bash` and `do_init_user-specific.bash` source `core.sh`, which doesn't exist, and `core.bash`'s hostid check always passes.
	- ID: Code Review 20261012 item 13
	- Type: Bug
	- Severity: Medium
	- Opened: 20261012-090724
	- Origin: 3486f1e, the first commit. No earlier review. Confirmed.
	- The hostid pipe ends in `od ... /etc/hostid`, which ignores its input, so both lines read the same file. The byte order is also reversed from what `hostid` prints.
	- `core.bash` still sets up `bpool_*`. `fPrepareZfsForReboot` turns on `zfs-import-scan` on the rescue host, which then auto-imports any attached pool at its next boot. Plausible.
	- Probable fix: move `utility/` to `legacy/` unless something still uses it.
	- Decisions: 20261012. Nothing still uses `utility/`. Move it under `legacy/`, and drop the cloning.md step that copies it.

- ✔️ `tkz_user migrate` copied a home that was still in use when the user was logged in only through `su -`, on a TTY, or by cron.
	- ID: Code Review 20261012 item 14
	- Type: Bug
	- Severity: Medium
	- Opened: 20261012-090724
	- Status: Done
	- Origin: 162edaa. No earlier review. Plausible.
	- It asks only `loginctl`, which the watchdog's recorded TTY rule says isn't enough. Writes after the copy go to the old home, and a busy unmount leads to item 3.
	- Probable fix: reuse the watchdog's `fIsUserInUse`.
	- Fixed: `migrate` has a copy of the watchdog's `fIsUserInUse`, so logind, `who` and any process on a TTY all count. It also refuses while the user has any process at all, which covers cron. It checks again after the copy, and rolls back if the user is back.
		- Each script is deployed on its own, so neither can source the other. The copy names its twin, and a test fails if the 2 differ.
	- Note: "any process" is stricter than the watchdog's TTY rule on purpose. The watchdog can't wait forever on a stray daemon, but migrate can ask for it to be stopped. The watchdog is unchanged.
	- Swept: `loginctl`, `who` and the old `fIsLoggedIn` across `usr/local/sbin`. Only the watchdog and `migrate` decide whether a user is logged in.
	- Test case: `tests/tkz_user_migrate.bash`, cases `in_use_who`, `in_use_su_tty`, `in_use_cron`, `in_use_during_copy` and `parity_in_use_test`. `in_use_loginctl` and `in_use_lingering` passed on main too.
	- Verified: confirmed on main, where migrate went ahead for a `who` login, a `su -` shell and a cron job. The 5 cases fail on main and pass on the branch.
	- Branch: migrate-safety
	- Commit: ce98298
	- Closed: 20261012-105755
	- Acceptance signoff: Self-closed: reproduced, and the tests fail before and pass after.

- `tkz_user` leaves things half done on failure or without saying so.
	- ID: Code Review 20261012 item 15
	- Type: Bug
	- Severity: Medium
	- Opened: 20261012-090724
	- Origin: 162edaa (`add`, `migrate`), 4ea029d (`passwd`). No earlier review. Plausible.
	- `migrate` never changes the GNOME keyring password, which is the problem 4ea029d fixed for `passwd`.
	- A failed `add`, for example `useradd` failing on a missing `sudo` group, leaves the encrypted home mounted and its key loaded. The watchdog skips it as "no such user" forever, and a rerun refuses because the dataset exists.
	- If `passwd` can't mount the home, it skips the keyring with no warning and still reports "Done".

- The build guide's password-change section says no script changes the login password and the home key together, then gives manual steps that skip the salt file and the keyring.
	- ID: Code Review 20261012 item 16
	- Type: Bug
	- Severity: Medium
	- Opened: 20261012-090724
	- Origin: 162edaa and 4ea029d. No earlier review. Confirmed by reading against `tkz_user`.
	- On a salted host, following those steps breaks the next login. `tkz_user passwd` does it right.
	- The guide also says `tkz_user passwd` can reset a forgotten password. For an encrypted home it needs the current one.

- cloning.md says resetting the LUKS keyslots gives a clone its own keys. The volume key stays the same, so every clone can decrypt every other one.
	- ID: Code Review 20261012 item 17
	- Type: Bug
	- Severity: Medium
	- Opened: 20261012-090724
	- Origin: 3486f1e. No earlier review. Confirmed from how LUKS keyslots work. ZFS `change-key` likewise keeps the master key.
	- Also in cloning.md: `cd tukzedo` names the wrong directory, the Grub fallback steps contradict creation.md, and the list of things to change for a new host leaves out `uki-cmdline.conf`, `usb-unlock.conf`, fstab, the `zfs-list.cache` file name, both sets of SSH host keys, the MOK and the salt file. Renaming the host breaks every encrypted home on a salted system.
	- Probable fix: `cryptsetup reencrypt`, and re-create encrypted homes.

- `install_dev.bash` overwrites live scripts in place, and its header says it warns first when local files are newer. It doesn't check that.
	- ID: Code Review 20261012 item 18
	- Type: Bug
	- Severity: Medium
	- Opened: 20261012-090724
	- Origin: 96701d4. No earlier review. Plausible for the failure, confirmed for the header.
	- A dropped download leaves a partial `tkz_zfs-crypthome_login`. That script is PAM `requisite`, so every password login then fails. The README and the build guide both pipe it.
	- Under `set -u`, a missing `USER` stops it.
	- Probable fix: download to a temp file beside the target, then `install` and `mv`.

- The usb-unlock initrd script can leave the key stick mounted into the real system, and may never show its IP address for SSH unlock.
	- ID: Code Review 20261012 item 19
	- Type: Bug
	- Severity: Low
	- Opened: 20261012-090724
	- Origin: 162edaa. No earlier review. Plausible.
	- A failed `umount` isn't checked. `/run` survives the switch to the real root, so the key file stays readable at `/run/usb-unlock-key`.
	- The module doesn't install `ip`, so the message reads "No IP address yet" unless another module brings it in.

- `tkz_startup-log` mixes up blocks from callers that run at the same time, and a usage error exits 1, though it says it always exits 0.
	- ID: Code Review 20261012 item 20
	- Type: Bug
	- Severity: Low
	- Opened: 20261012-090724
	- Origin: 1edc04a. No earlier review. Confirmed with the logger stubbed: for A begin, B begin, A end, B end, A's duration and depth came out wrong.
	- `tkz-apply-tunables` and `tkz-insure-efi-mount` aren't ordered against each other, so this can happen at boot.
	- Probable fix: one stack per caller.

- `tkz_show-startup-log -F` hangs, and records from the plain `logger` fallback never show.
	- ID: Code Review 20261012 item 21
	- Type: Bug
	- Severity: Low
	- Opened: 20261012-090724
	- Origin: 1edc04a. No earlier review. Plausible.
	- Options are lowercased, but the follow check is case-sensitive, so `journalctl -f` runs inside `$(...)`. The fallback records have no `TKZ_CALLER`, so the filter drops them.

- `tkz_insure-efi-mount` and `tkz_apply-tunables` don't do what their help says.
	- ID: Code Review 20261012 item 22
	- Type: Bug
	- Severity: Low
	- Opened: 20261012-090724
	- Origin: 1edc04a, 7b08177. No earlier review. Plausible.
	- `tkz_insure-efi-mount --dry-run` exits 0 while the mount is unhealthy, against its exit-code doc. `-v` and `--version` skip sudo but the parser rejects them.
	- `tkz_apply-tunables --check --emit-native` writes the drop-ins, though `--check` says it changes nothing. `builtInNotes` is filled in a pipeline subshell and never read. `words=( $1 )` globs, which is wrong for a value with `*` or `?`. The `tunables.conf` header leaves out the dracut drop-in.

- `tkz_zfs-mount --audit-all` skips mounts whose path has a space in it.
	- ID: Code Review 20261012 item 23
	- Type: Bug
	- Severity: Low
	- Opened: 20261012-090724
	- Origin: afcb24a. No earlier review. Confirmed: `/media/u/My Disk` was read as `/media/u/My`.
	- Probable fix: read the filesystem type first and the target last, and decode `findmnt` escapes.

- ✔️ On branch `zfs-import`, `tkz_zfs-import` reported the wrong reason when a forced import failed, and rejected some `root=` forms its comment says it takes.
	- ID: Code Review 20261012 item 24
	- Type: Bug
	- Severity: Low
	- Opened: 20261012-090724
	- Status: Done
	- Origin: e932ac2, unmerged. No earlier review. Confirmed with stubs for `root=`, plausible for the error text.
	- The `-f` retry's output goes to `/dev/null`, so "Last error" shows the non-forced message. `rootfstype=zfs root=pool/ds` and a quoted `"root=ZFS=..."` get "no root pool to import" and exit 0. The guide uses `root=ZFS=`, so b28l isn't affected.
	- Fixed: "Last error" shows the forced try's own message, after "With -f:". `rootfstype=zfs` with `root=pool/ds` works, and quotes are dropped from every command line value, as dracut's `getarg` does.
	- Swept: the same reader serves `rd.lvm.lv`, `rd.luks.*` and `rd.tkz.zfs_import_timeout`.
	- Test case: `tests/tkz_zfs-import.bash`, cases `force_fails_last_error`, `root_rootfstype` and `root_quoted`. All 3 fail on `zfs-import` and pass here. `root_not_zfs` and `root_autodetect` pass on both.
	- Branch: zfs-import-fixes, merged into zfs-import
	- Commit: 6e4cd4a
	- Closed: 20261012-115028
	- Acceptance signoff: Self-closed: reproduced, and the tests fail before and pass after.

- Small doc errors across the repo.
	- ID: Code Review 20261012 item 25
	- Type: Bug
	- Severity: Low
	- Opened: 20261012-090724
	- Origin: 162edaa for the build guide, 3486f1e for the rest. No earlier review. Confirmed.
	- FAQ says the cache file is reset on every boot. On main only `tkz_rebuild-uki` clears it. FAQ links to a guide path that doesn't exist.
	- contributing.md links `code%20of%20conduct.md`. The file is `code_of_conduct.md`.
	- design.md relies on fstab rbinds that only b23 has. todo.md has stale entries.
	- Build guide: `rm -rf /boot/efi/$(cat /etc/machine-id)` wipes the ESP root if machine-id is empty. The live ISO link names `13.7.0` under `current-live`, which breaks on the next point release. The example photo path is left as the active value right after the `.hex` key is made. The user examples reuse `alice` and `guest`, who exist by then. "Turn on Secure Boot" sits in the VM phase.
	- The login helper still points at the old `x9startup-log` path, which is dead code.

- ✔️ The logout watchdog locked a home whose key an admin loaded on purpose, within seconds. Any SSH session closing starts it, root's included, as does its 5-minute timer.
	- Type: Bug
	- Severity: Medium
	- Status: Done
	- Opened: 20261012-071500
	- Keys loaded so `tkz_user passwd` can skip the current-password prompt get unloaded again before it runs.
	- A runtime mask doesn't help, since the unit file in `/etc/systemd/system` wins over `/run`. Taking the exec bit off the script works as a stopgap.
	- Wanted: a documented way to pause it, such as a flag file the watchdog checks, or a per-dataset property meaning "held open by an admin".
	- Decisions: 20261012. A runtime hold per user: `tkz_user hold <user>` and `tkz_user release <user>` write and remove a root-only file under `/run/tkz/`, and the watchdog skips that user while it exists. It is cleared at reboot, so a forgotten hold can't outlive the boot.
	- Fixed: `tkz_user hold <user>` writes `/run/tkz/hold.<user>`, and `tkz_user release <user>` removes it. The watchdog skips a user while the file is there. `/run` is a tmpfs, so a reboot clears every hold. A uid, or a name that isn't in passwd, is refused.
		- Past the decision: `hold` takes the watchdog's lock first. It waits for a pass in progress, so no pass is halfway through that user when the hold appears. `status` lists held users under its table.
		- Documented in the `tkz_user` help, the watchdog's header, design.md, and the build guide, both where the watchdog is set up and under "Add and manage users".
	- Test case: `tests/tkz_locks.bash`, cases `hold_skips_user`, `hold_waits_for_watchdog`, `hold_needs_real_user` and `hold_status`.
	- Verified: `hold_skips_user`, `hold_waits_for_watchdog` and `hold_status` fail on main and pass on the branch. `hold_needs_real_user` passes on both, since main has no `hold`. Each also failed with its part of the fix taken out.
	- Branch: run-tkz-locks
	- Commit: b511564
	- Closed: 20261012-112500
	- Acceptance signoff: Self-closed. The 2 additions keep within the decision's intent, and the user authorized closing.

- ✔️ `tkz_user` carried on when no dataset was mounted at `/home`. It printed the error, but `local -r parent="$(fHomeParent)"` hid the exit, so `status` exited 0 and the other commands ran with an empty parent.
	- Type: Bug
	- Severity: Low
	- Opened: 20261012-105755
	- Status: Done
	- Origin: 162edaa.
	- Fixed: declared and assigned on separate lines, at all 4 call sites.
	- Test case: `tests/tkz_user_migrate.bash`, case `no_home_dataset`. Fails on main and passes on the branch.
	- Branch: migrate-safety
	- Commit: ce98298
	- Closed: 20261012-105755
	- Acceptance signoff: Self-closed: mechanical.

- ✔️ `tkz_zfs-mount --audit` and `--audit-all` tried to quarantine the whole live root, on root-on-ZFS.
	- Opened: 20261011-191500
	- Cause: for the dataset mounted at `/`, `fWithRawDir()` looked up the filesystem holding `/`, which is `/` itself, so the bind view was the full root.
	- Seen in a dry run on a fresh install: "would move 23 entries out of '/'". Enabling `tkz-zfs-mount-audit.service` as the guide said would have done it at boot.
	- Fixed: `fWithRawDir()` skips `/`.
	- Closed: 20261012-073244
	- Test case: none. No harness covers the mount helper yet.

- ✔️ A `systemd-boot` package upgrade replaced the MOK-signed `grubx64.efi` copies on the ESP with unsigned builds. With Secure Boot on, the next boot fails.
	- Opened: 20261011-193000
	- Cause: the package runs `bootctl update`, which updates every copy it recognizes as systemd-boot. `tkz_rebuild-uki` re-signs them, but only on kernel upgrades.
	- Fixed: new `tkz_resign-sdboot`, run from an apt `DPkg::Post-Invoke` hook. It re-signs only copies whose signature fails `sbverify`.
	- Closed: 20261012-073244
	- Test case: none. No harness covers package hooks yet.

- ✔️ `tkz_rebuild-uki` cleared the cachefile only on the hard-coded pools `rpool_t2nsn` and `bpool_t2nsn`, and required the bpool force-import dracut module.
	- Opened: 20261011-175000
	- Fixed: it clears the cachefile on whatever pools are imported, and no longer expects a bpool. Error paths that called a nonexistent `error` command now print.
	- Closed: 20261012-073244
	- Test case: none. No harness covers the UKI build yet.

- ✔️ Early boot wrote into the root dataset under `/var/lib` before the `/var/lib` dataset was mounted.
	- Opened: 20261011-190000
	- Cause: `zfs-mount.service` mounts with `zfs mount -a`, which systemd can't order against. `systemd-random-seed` wrote `/var/lib/systemd/random-seed` first. Separately, dracut's `nfs` module mounted `rpc_pipefs` under `/var/lib/nfs` from the initrd.
	- Fixed in the install guide: the OpenZFS mount generator (`/etc/zfs/zfs-list.cache/`), encrypted homes marked `org.openzfs.systemd:ignore=on`, and `nfs` added to `omit_dracutmodules`.
	- Closed: 20261012-073244
	- Test case: none. The fix is in the guide, not in code.

- ◐ The logout watchdog treated a user logged in only through `su - <user>` as logged out. It killed their shell and locked their home under them.
	- Opened: 20260914-101411
	- Cause: `su` opens no logind session and writes no utmp record, and the watchdog only asked logind and `who`.
	- Seen on b23 on 20260914. The 09:20:06 pass SIGKILLed a live `su - collierjr` shell, then unmounted and locked the home.
	- Fixed in `tkz_zfs-crypthome_logout-watchdog`:
		- A user with any process on a TTY counts as logged in.
		- It checks again for a login before each rung that signals or forces.
		- A process on a TTY is never signaled, whoever owns it. While one holds the tree there is no forced or lazy unmount. The pass fails and the next one retries.
		- `closing` stays out of the in-use states on purpose. A comment now says so.
	- Deployed to b23 on 20260914. The pause drop-in is removed and the timer is enabled again. Its first pass ran clean and left the logged-in user alone.
	- Still open:
		- Confirm on b23. With no desktop session for the user and only a `su -` shell open, run `sudo tkz_zfs-crypthome_logout-watchdog --dry-run` from a different account. It should log "has a process on pts/N" and leave everything alone.
		- The 09:03:22 pass found nothing holding the home and ran moments after a desktop login. Its cause is not confirmed. The unmount rungs that don't signal still run without a second check, so a login in that window can have idle child datasets unmounted under it.

- ✔️ The LXQt panel's main menu button was blank, a box showed "n/a", and the quick launch area was empty, on a new user's first LXQt (Wayfire) session. With no menu there was no way to log out.
	- Type: Bug
	- Severity: Medium
	- Status: Done
	- Opened: 20261012-122700
	- Seen on b28l in the VM with the "Install the desktop" package list. A missing icon theme entry or a missing Recommends package is likely.
	- Cause: `--no-install-recommends` left out `qt6-svg-plugins`, so the menu button's SVG icon didn't draw. The "n/a" box is the workspace switcher, which gets no workspaces from Wayfire. Quick launch starts empty in LXQt's own default.
	- Fixed: the guide installs `qt6-svg-plugins`, and Tukzedo's `/etc/xdg/lxqt/panel.conf` drops the workspace switcher and the X11-only tray, and puts the file manager, terminal and editor in quick launch.
	- Verified: on b28l in the VM, the menu button shows, Leave in the menu logs out, and quick launch has the 3 apps.
	- Test case: none. It's packaging and config; the session above is the check.
	- Branch: sddm-user-list
	- Closed: 20261012-131500
	- Acceptance signoff: Self-closed: seen working by the user.

- In the VM, the LXQt (Wayfire) desktop glitches. The Fancy Menu blinks on and off, redraws leave stale blocks, and Wayfire's blur never showed.
	- Type: Bug
	- Severity: Medium
	- Opened: 20261012-131500
	- Seen on b28l in `tkz-build`, with virtio-gpu and no 3D, so Wayfire renders on the CPU. Not yet tried on the laptop.
	- Blur is off by default in Tukzedo's Wayfire config for now. Its settings stay in the file.
	- LXQt's own dark theme turns the menu's translucency off, with a comment calling it buggy. Tukzedo Dark turns it back on, so that may be the blinking.
	- Ideas: give the VM 3D (virtio-gpu with virgl, SPICE with GL), and try the menu with a solid background to tell the 2 causes apart.
	- A second, X11-style cursor showed over the arrow with VNC. The VM now uses SPICE with no listen port, which passes the cursor to the viewer. Not confirmed gone yet.

### Features and enhancements

- Write every file on the ESP to a temp file and rename it into place, and skip images whose signature already checks out.
	- ID: Code Review 20261012 item 26
	- Type: Enhancement
	- Priority: High
	- Opened: 20261012-090724
	- `tkz_rebuild-uki` signs UKIs and both `grubx64.efi` copies in place. A power loss or a full ESP mid-write leaves shim with nothing to load. `tkz_resign-sdboot` already uses a temp file.
	- Re-signing an already signed image adds another signature each run. Not reproduced here.
	- Progress log:
		- 20261127: Reproduced on t2nsn and vmTC01. Each `tkz_rebuild-uki <kver>` run signs every UKI again, so after 3 runs they had 3, 2 and 1 signatures. Stripped with `sbattach --remove` and signed once by hand.
		- 20261012: Planned, not coded yet.
			- One function signs into `<file>.tmp`, verifies it, syncs it and renames it. The same copy goes in `tkz_resign-sdboot`, and a parity test checks the 2 match.
			- A UKI that verifies isn't signed again. A systemd-boot copy is skipped only if it verifies and its `#### LoaderInfo: systemd-boot <version> ####` string matches the installed one. Otherwise an upgrade would never reach copies that `bootctl update` leaves alone.
			- `loader.conf` gets written through a temp file too, and only when the default changes.
	- Branch: uki-atomic

- Warn about the secrets the UKI puts on the unencrypted ESP, and pin the initrd SSH host key.
	- ID: Code Review 20261012 item 27
	- Type: Enhancement
	- Priority: Medium
	- Opened: 20261012-090724
	- `99fix-shadow` puts root's password hash in the UKI, where it can be cracked offline. The initrd SSH host keys are readable there too, so a stolen drive can impersonate the unlock prompt.
	- Ideas: require a root password used nowhere else, use a `HostKeyAlias <host>-initrd` with the fingerprint saved at build time, and find a USB key design that stores no path in the clear (item 11).

- Offer a recovery key for encrypted homes. A forgotten password loses the home.
	- ID: Code Review 20261012 item 28
	- Type: Enhancement
	- Priority: Medium
	- Opened: 20261012-090724
	- The guide should say so where homes are created.
	- Decisions: 20261012. Document only. The guide and `tkz_user add` say plainly that a forgotten password loses the home, and advise backups. ZFS allows one wrapping key per dataset, and an admin escrow key could open every home.

- Ship the PAM lines as a `pam-configs` profile.
	- ID: Code Review 20261012 item 29
	- Type: Enhancement
	- Priority: Medium
	- Opened: 20261012-090724
	- They are inserted inside the block `pam-auth-update` manages. A `pam-auth-update --force` or a profile change drops the `requisite` line, and homes stop mounting at login. Plausible.

- Make the guide's rollback steps rebuild the UKIs.
	- ID: Code Review 20261012 item 30
	- Type: Enhancement
	- Priority: Low
	- Opened: 20261012-090724
	- The ESP isn't rolled back, so the default entry can name a kernel whose modules are gone. Rolling back `/etc/shadow` also leaves encrypted-home keys out of step with the passwords.

- Speed up repeat auths and shorten lock holds.
	- ID: Code Review 20261012 item 31
	- Type: Enhancement
	- Priority: Low
	- Opened: 20261012-090724
	- Every `sudo` or screen-unlock auth reruns `tkz_zfs-mount`, which means bind mounts plus up to a 120-second lock wait. It could skip that when the whole tree is already mounted.
	- `tkz_user passwd` holds the watchdog lock while it waits at the prompts, so no home is locked meanwhile. It could prompt first.
	- `usb-unlock` mounts ext4 with plain `ro`, which still replays a dirty journal onto the key stick. `noload` avoids that.

- A GUI for `tkz_user`: add a user with or without an encrypted home, change a password and the home key together, and migrate a plain home to encrypted.
	- Opened: 20261011-194500
	- The CLI does all of this now.

- Plain `passwd` changes only the login password. An encrypted home keeps its old ZFS key, and the next login fails to unlock it.
	- Opened: 20261011-194500
	- `tkz_user passwd` does both. A `pam_exec` hook on the password stack could do it for every password change, `passwd` and desktop tools included.

**Stop here for a next release**

- Create an auto-update program that checks the online repo for a newer stable version, and self-updates if there is one.
	- Type: Feature
	- Priority: Medium
	- Opened: 20261012-111807
	- It cleans up outdated stuff as part of the update.
	- It doesn't break anything currently running. Changes take effect at the next reboot.
	- It is very robust, and migrates previous settings automatically.
	- It is version-aware, so it can upgrade an arbitrarily old version.
	- The check script downloads the latest upgrade script and runs it, rather than doing the upgrade itself.
	- It knows whether it is running on Tukzedo Debian or Tukzedo NixOS.

- Make LXQt on the Wayfire compositor the default desktop, with a Wayfire plugin that shrinks and tilts windows as they near a screen edge, for ultrawide monitors.
	- Type: Feature
	- Priority: Medium
	- Opened: 20261012-120630
	- Why LXQt: Qt, the lightest Qt desktop, stable, modular, and packaged on Debian and NixOS. Its Wayland session runs on a compositor of choice.
	- Why Wayfire: its C++ plugin API has view transforms for scale, rotation and 3D perspective. The app needs no changes.
	- Extend upstream with plugins and config rather than fork it. Patch Wayfire only where its API falls short.
	- Prototype pointer input on a tilted window early. Clicks have to map through the transform.
	- Pin the Wayfire version. Its plugin API has broken between releases, such as 0.8 to 0.9.
	- Fallback if polish matters more than weight: KDE Plasma with KWin effects.
	- Progress 20261012: the plain desktop is done. The build guide's "Install the desktop" section installs LXQt, Wayfire and SDDM, builds `lxqt-wayland-session` 0.1.1, and adds the "LXQt (Wayfire)" session through `tkz_startlxqt-wayfire`. On b28l in the VM, SDDM offers it by default, and a throwaway user's session started with the panel, desktop and Xwayland. The edge plugin is still to do.
	- Progress 20261012, later: Tukzedo defaults in `/etc/xdg/lxqt/` and friends. The Tukzedo Dark LXQt theme (muted blue, translucent panel and menu), Breeze dark icons and cursor, Mona Sans and Monaspace Argon, dark GTK, sound through PipeWire, and the SDDM "tukzedo" theme with a user dropdown. All in the guide.

- Create switchable desktop "personalities" that look like macOS, Windows 11, 10, 7, XP and 2000, XFCE4, MATE and others.
	- Type: Feature
	- Priority: Low
	- Opened: 20261012-120630
	- Each personality is a bundle of settings: panel layout, menu style, Qt style (Kvantum), icon and cursor themes, and window decorations and animations. A `tkz_personality` tool switches between them.
	- Windows 11's centered taskbar and the macOS global menu bar likely need custom panel plugins. The rest is config.
	- Depends on the LXQt and Wayfire item.
	- Note 20261012: Tukzedo Dark, an LXQt theme picked in LXQt Appearance, is the first such profile.

- Write a system performance stats monitor for the panel or tray that works on any desktop.
	- Type: Feature
	- Priority: Medium
	- Opened: 20261012-120630
	- Shows CPU, memory, disk, network and GPU (AMD, Intel, NVIDIA), read from `/proc`, `/sys` and hwmon.
	- One shared core that collects the stats, with a build target per desktop: an LXQt panel plugin, a KDE Plasma widget, an XFCE panel plugin, a GNOME Shell extension, and a StatusNotifierItem tray icon for the rest.
	- GNOME Shell extensions are JavaScript and can't link a C++ library, so the core likely also needs a small D-Bus service for front-ends like that.
	- LXQt's `sysstat` plugin is a starting point for the LXQt target.

- Make nemo-anywhere the default file manager.
	- Type: Feature
	- Priority: Medium
	- Opened: 20261012-120741
	- Nemo is GTK, so its theme has to match each personality's Qt look.
	- nemo-anywhere has no desktop of its own. Desktop icons belong to the new desktop layer.
	- captain-nemo, a Rust clone of nemo-anywhere, is planned to replace it later.
	- It replaces pcmanfm-qt for tukzedo. LXQtukz opens the default app for folders on Super+E, so nemo-anywhere has to be the default for `inode/directory`. (20261109)

- Make silkterm the default terminal.
	- Type: Feature
	- Priority: Medium
	- Opened: 20261012-120741

- Create a new desktop layer with advanced wallpaper handling, along the lines of silkterm's.
	- Type: Feature
	- Priority: Medium
	- Opened: 20261012-120741
	- On Wayland it's a background surface through the layer-shell protocol, which Wayfire supports. It takes the place of the desktop that LXQt normally gets from `pcmanfm-qt`.
	- It also draws the desktop icons. nemo-anywhere has no desktop of its own.
	- It's a separate project from nemo-anywhere and silkterm.

- Install a full set of command-line tools by default, so scripts and habits from other distros work out of the box.
	- Type: Feature
	- Priority: Medium
	- Opened: 20261015-154838
	- Debian 13 package names. All are in main, except `rar` and `unrar` in non-free, which the guide's sources already turn on.
		- Core and POSIX: `coreutils findutils grep sed gawk diffutils patch tar gzip bzip2 xz-utils zstd lz4 util-linux bsdextrautils procps psmisc file less man-db manpages manpages-dev bc time ed m4 at sharutils ncompress pax moreutils`
		- Files: `trash-cli rsync tree ncdu rename acl attr zip unzip 7zip pv dos2unix`
		- Network: `curl wget openssh-client iproute2 iputils-ping bind9-dnsutils netcat-openbsd socat traceroute mtr-tiny whois ethtool`
		- Search and data: `ripgrep fd-find jq parallel`
		- Build: `build-essential autoconf automake libtool pkg-config cmake ninja-build meson bison flex gdb strace ltrace git shellcheck python3 python3-venv`
		- System and hardware: `htop lsof sysstat iotop-c pciutils usbutils lshw dmidecode smartmontools nvme-cli hdparm tmux sudo`
		- Packages: `aptitude`
		- Archives: `rar unrar`
		- Hashes: `b3sum` for BLAKE3. BLAKE2 is `b2sum`, already in coreutils.
	- Our own tools, from their GitHub releases: `gitsby` and `zuid` on the command line, `nemo-anywhere` and `silkterm` on the desktop.
	- Goes in the build guide as one `apt install` step, and the NixOS edition gets the same set.
	- Many are already there from the base install. Listing them anyway keeps them if a later step removes something.

- The desktop has no working screen locker.
	- Type: Feature
	- Priority: High
	- Opened: 20261015-154838
	- LXQt's autostart runs `xscreensaver`, which isn't installed, and X lockers can't lock a Wayfire session anyway.
	- Needs a Wayland locker and an idle daemon that locks before the display powers off and before suspend.
	- Only one program should own each of blank, lock, and display power, or they race.
	- Seen on b28l's XFCE: `light-locker` only works with LightDM, so under SDDM the screen goes black but never locks.

### Done

#### Done - Bugs

#### Done - Features and enhancements

### Deferred

### Canceled

- Code Review 20261012
	- Decided against: shellcheck SC2010 and SC2162 in `utility/core.bash`. Cosmetic, and item 13 may retire the file.
	- Decided against: removing `cron` and `sudo` from the `common-session` skip list. On Debian both include `common-session-noninteractive`, so the entries do nothing, but they keep working if that ever changes.

## Template

### Old format

- 🔘 Not started

- 🛠️ Started, and/or partially complete

- 🔬 Testing not started or finished

- ✋ Defer

- ✅ Complete

- 🚫 Canceled

### New format

- Notes:

	- Only use rows that you actually need or expect will be filled in. Always fill in the title, ID, Type, Status, Opened and Created by.

	- The ID is the local time to the hundredth of a second. Opened is when it was written down, which may differ. (Use a keyboard macro and possibly something like project 'zuid' to generate.)

	- Status values meaning: Testing means the fix is in and checks are running or still to run. Waiting on UAT means automated testing passed and a person has to try it. Moot means something else changed that made it irrelevant. Canceled means it still applies but was decided against. Waiting on automated testing means the fix is in and waits on a long CI run or an outside test host, with no person needed. Can't reproduce means a real attempt to reproduce it failed.

	- As issues are worked, and statuses change, place them in correct sorting order within the list:
		- First by status: Waiting for answers, Waiting on UAT, Testing, Waiting on automated testing, Can't reproduce, Stalled, Started, Queued, Done, Deferred, Canceled, Moot
		- Then by severity|priority: Critical, High, Avg, Low
		- Then by type: Bugs, [not bugs together]

	- Rows marked [Bug] are for bugs only, and rows marked [Feature] for features and enhancements. Priority and Severity share one row and one scale. Priority is for a Feature or Enhancement, and Severity for a Bug. Children are not nested. They sit at the top level and point back with Parent ID.

Template:

- Title
	- ID: YYYYmmDDHHMMSSNN
	- Type: [Bug|Feature|Enhancement|Task]
	- Status: [Queued|Waiting for answers|Waiting on UAT|Waiting on automated testing|Started|Testing|Stalled|Can't reproduce|Moot|Canceled|Deferred|Done]
	- Needs local test suite run?:
	- Needs external testing:
	- Priority [Feature|Enhancement] | Severity [Bug]: [Critical|High|Avg|Low]
	- Opened:
	- Opened by:
	- Assigned to:
	- Parent ID:
	- Prereq IDs:
	- Related IDs:
	- Target OS:
	- Test environment:
	- Version and build:
	- Requirements  [Feature]:
		- Hierarchical bulleted list.
	- Steps to reproduce [Bug]:
		- …
	- Incorrect behavior [Bug]:
	- Expected behavior [Bug]:
	- Reproduced [Bug]: [No, or when, where and how]
	- Possible cause [Bug]:
	- Actual cause [Bug]:
		- …
	- Estimated effort: [High|Avg|Low]
	- Actual effort: [High|Avg|Low]
	- Progress log:
		- …
	- Decisions:
		- …
	- Actual fix [Bug]:
	- Branch:
	- Commit:
	- Test case: [Reason not applicable, or CI test case #]
	- Acceptance signoff:
	- Superseded by ID:
	- Closed:
