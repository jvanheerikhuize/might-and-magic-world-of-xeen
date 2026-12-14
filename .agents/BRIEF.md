# Brief: might-and-magic-world-of-xeen

ScummVM backend that runs Might and Magic IV/V (World of Xeen) on a PocketBook Touch Lux 5: gray mapping, e-ink
refresh policy, touch play and sleep-safe saves. Formerly `mmIV`. Game data is the owner's own copy in `~/games/xeen`.

## Map
```text
might-and-magic-world-of-xeen/
├── backend/pocketbook/   the backend: gray-map, refresh-policy, layout, keypad, InkView and host platforms
├── patches/              numbered patches applied to ScummVM (Xeen and GUI fixes)
├── scummvm               upstream ScummVM submodule (shallow)
├── tools/                build-host.sh, build-device.sh, make-bundle.sh, check-golden.py, install-icons.py
├── tests/                unit/, launcher/, host/ golden tests, device/, run.sh
├── packaging/            launcher (mmiv.app) and icons
├── device/               on-device smoke tests and results
├── docs/                 device test reports and screenshots
└── PLAN.md               open work and decisions
```

## Check
`make -C tests/unit && bash tests/launcher/test-launcher.sh && bash tests/launcher/test-install-icons.sh`

## Do not edit
1. `scummvm/`: upstream; change it only through a new file in `patches/`.
2. `docs/screenshots/`: regenerate with `tools/make-screenshots.sh`.

## Rules
1. Never commit game data or game imagery; golden tests store coarse block signatures only.
2. `pbtk.toml` keeps saves on the reader; a deploy never overwrites them.
