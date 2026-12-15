# Droidspaces GKI kABI patches — LineageOS / marble (kernel 5.10)

Copied verbatim from `patches/kernel-sources/evolution-x/droidspaces/` (itself verbatim from
ravindu644/Droidspaces-OSS, tag v7.2.0) for use with the `lineageos` preset at
`lineage-23.2` @ `490755fcc6ccddb2fe73e66d3d76af0eda226372` (5.10.269).

Checked 2026-12-15 against that tree: `include/linux/sched.h` (KABI slots 3-8 free,
sysvsem/sysvshm block) and `include/linux/sched/user.h` (KABI reserve 1/2) match both
patch contexts. If the kernel ref changes, re-verify with `patch --dry-run`.
