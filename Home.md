[text](cd /workspace/artifacts/overdone_-dry_run
python3 -m master.pytorch_analyzer --dry-run)Welcome to the fedora44-kde-gaming-1.0.0-first wiki!
hello


my name is: Art
`Package review: fedora44-kde-gaming-1.1.0-fork(1).tar.gz

Checksum: Matches the provided SHA256SUMS exactly (6c8058a0a68a00d33fc8019c64629bb43c270042bb5ab632853969aaa3ff85ce).
Contents: FIRST-FORK 1.1.0 (built 2026-10-09) — a commercial fork of a Fedora 44 KDE Plasma (Wayland) post-install gaming setup. Targets Fedora 44+ with NTSYNC.
Main pieces:
bin/fedora44-kde-gaming-setup.sh (~449 lines): Enables RPM Fusion, detects NVIDIA/AMD/Intel, installs Steam/Lutris/GameMode/MangoHud/Gamescope/Wine+wine-ntsync, Flatpaks (Heroic, ProtonUp-Qt, Discord), writes configs (gamemode.ini, MangoHud, KWin AdaptiveSync), loads ntsync, enables user gamemoded, installs Gamescope+Steam launcher. Supports --dry-run, --no-flatpak, --nvidia-open. Has retry logic for network/dnf.
bin/plasma-game-session.sh: Post-reboot session helper (ntsync, gamemode, AdaptiveSync, status, launch wrapper).
install.sh + desktop file: Copies binaries and a Steam-Gaming.desktop (hardcoded path to a specific /home/admin/... tree — fragile).
Restrictive commercial license: paid copy, no redistribution/sublicensing, “as is”, NVIDIA/Secure Boot/kernel anti-cheat out of scope.

Context: Aligns with Fedora 44’s gaming focus (NTSYNC enabled by default for Wine/Steam, Games Lab moved to KDE Plasma 6.6, Mesa/Vulkan updates). Similar open setups exist (e.g. hardware-adaptive Fedora KDE scripts).

Produced project: overdone_-dry_run
Created under /workspace/artifacts/overdone_-dry_run with a master/ package containing a new PyTorch-based statistical analysis of the setup script.
Structure:

README.md — overview
requirements.txt — torch, numpy
master/__init__.py
master/original_setup.sh — copy of the analyzed script
master/pytorch_analyzer.py — main analysis (new Python file)

What the analyzer does:

Parses the shell script for lines, comments, function definitions, run/run_net calls, dnf install mentions, token frequencies.
Converts key counts to a PyTorch tensor and computes mean, std, median, and a simple bootstrap-style 95% CI.
Simulates a dry-run success probability boosted by the retry logic.
Prints a report; --dry-run flag for analysis-only mode.

Sample run output (after fixing a median API detail for the installed torch 2.14):
text=== overdone_-dry_run Statistical Analysis ===
Script lines: 449 (non-empty 415)
Comments: 32
Functions defined: 20 → ['log', 'run', 'retry', 'run_net', 'clear_stale_dnf', 'need_cmd', 'confirm_fedora', 'detect_gpu', 'enable_rpmfusion', 'install_codecs_and_base', 'install_gpu_stack', 'install_flatpaks', 'write_gamemode_ini', 'write_mangohud_conf', 'write_kwin_vrr', 'install_launchers', 'load_ntsync', 'enable_gamemode', 'verify', 'main']
run() calls: 1, run_net() (retry): 1
dnf install mentions: 13

PyTorch tensor stats on counts:
  mean=133.00  std=189.59  median=20.00
  95% CI low:  [412.2, 379.6, -3.2, -17.9, -33.6, -34.1, -23.6]
  95% CI high: [487.2, 451.8, 68.0, 57.0, 37.7, 38.3, 49.6]

Simulated dry-run success probability: 87.0%
(higher because of built-in retry logic on network/dnf calls)

Top token frequencies (rough package/command proxy):
  then: 36
  sudo: 22
  ...
Dry-run mode: no packages would be installed; only logged actions.
Original script supports --dry-run, --no-flatpak, --nvidia-open.

[dry-run] Analysis complete. No side effects.
How to use:
Bashcd /workspace/artifacts/overdone_-dry_run
python3 -m master.pytorch_analyzer --dry-run
The CI is illustrative only (counts live on very different scales). The original script’s retry path and dry-run support are the practical reliability features. The produced project stays analysis-only and does not execute system changes.
Key files are ready in the artifacts tree. Let me know if you want the analysis extended (more realistic package-success modeling, plotting, or a fuller Python port of the setup logic).`
