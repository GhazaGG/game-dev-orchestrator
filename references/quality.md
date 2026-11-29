# Review, testing, security, milestone gate

## Cross review
- The reviewer is never the implementer. Give the reviewer the diff, the issue's "done when", and the relevant spec section. Do not pass on the implementer's summary or your own opinion; a reviewer told "this looks right" tends to agree.
- Use opus for reviews of core simulation, determinism, save data and security-relevant code; sonnet for the rest.
- For core systems, run two review angles in parallel: correctness (bugs, edge cases, determinism) and over-engineering (what can be deleted).
- Findings come back as: location, problem, concrete failure scenario. Verify each before fixing; drop the ones that don't hold.

## Testing layers
Run the cheapest layer that can catch the problem first.

| Layer | What | When |
|---|---|---|
| Unit | Simulation logic, data parsing, math | every task touching logic |
| Headless | Full matches/levels without rendering; balance stats against research targets | every simulation change, milestone gate |
| Device | Build and install on the floor device | every milestone touching rendering, input or performance; at least once per milestone |
| Performance | Frame time and memory against the budget table | with every device run |
| Thermal | One full play session on device without frame-rate drop | milestone gate when rendering changed |

### Unity
- Tests: Unity Test Framework EditMode for the simulation assembly.
  `"<Unity.exe>" -batchmode -nographics -projectPath <path> -runTests -testPlatform EditMode -testResults <path>/TestResults.xml -logFile -`
- Build: a static build method invoked with `-executeMethod`, then `adb install -r <apk>`.
- Performance: an in-game frame-time logger that writes averages to logcat, read with `adb logcat -s Unity`; Unity Profiler over USB for deep dives. A 30 FPS cap hides headroom, so also log CPU/GPU work time from `FrameTimingManager` (enable `PlayerSettings.enableFrameTimingStats`) and drop the first window (load and shader warm-up).
- Editor installs: Unity Hub can add modules (`"Unity Hub.exe" -- --headless install-modules --version X -m android --cm`) only to editors it installed itself; otherwise it fails with "No modules found for this editor". Then install a Hub-managed editor of the same minor line with the modules in one go (`install --version X -m android --cm`; list versions with `editors --releases`) instead of patching SDK/NDK/JDK by hand, and update the spec's engine version.
- Hub CLI and first IL2CPP builds are slow and the Hub CLI sometimes never exits: run them in the background with a timeout and watch for the result (a file appearing, a log line), never in the foreground.
- `.gitignore` also needs Unity 6's `/.utmp/` and `ProjectSettings/PackageManager.policy`; check `git status` for new engine folders before every commit.

### Godot
- Tests: GUT or gdUnit4 run headless (`godot --headless -s ...` per the framework's docs).
- Build: `godot --headless --export-release "Android" <out.apk>`, then `adb install -r`.
- Performance: log `Engine.get_frames_per_second()` and frame time to stdout, read with `adb logcat`.

### Both
- Thermal state: `adb shell dumpsys thermalservice` before and after the session.
- If no device is connected, say so in the report; never mark a device-dependent "done when" as met without a device run.
- When the cable won't work (no USB notification on the phone usually means a charge-only cable), offer in this order: wireless debugging (`adb pair <ip:port>` with the code typed by the user, then `adb connect <ip:port>`), manual APK install plus an on-screen stats overlay the user screenshots, or deferring the device test. Deferring is the user's decision: record it in the spec, open an issue for it, and make it a start condition of the first milestone that adds rendering load.

### Windows tooling
- Windows PowerShell 5.1 `Set-Content`/`Out-File -Encoding utf8` writes a BOM, and Unity rejects `Packages/manifest.json` with a BOM ("Non-whitespace before {"). Edit JSON and config files with the file tools or a script that writes UTF-8 without BOM, then validate (`python -c "import json; json.load(open(p, encoding='utf-8'))"`).
- Removing a JSON entry with line-based tools can leave a trailing comma; validate after every edit.

## Security and compliance
Check at every milestone gate, and on any task that touches build config, networking, saves or assets.
- **Secrets**: no API keys, tokens, `.keystore`/`.jks` files or passwords in the repo. The signing keystore lives outside the project; `.gitignore` covers engine caches (Unity `Library/`, `Temp/`, `Logs/`; Godot `.godot/`) and build outputs.
- **Android permissions**: the manifest requests only what the game uses. A single-player offline game should need almost none.
- **Asset licenses**: keep `docs/licenses.md` with one row per external asset or tool: name, source URL, license, attribution required, redistribution allowed. Read the current terms from the source page and record the date checked. An asset with unclear terms is a blocker, not a guess, especially when the project must stay free.
- **User data**: if the game collects anything (analytics, accounts), flag that a privacy policy is needed for Play Store before release.
- Use opus for the security pass; findings follow the same format as review.

## Milestone gate checklist
Before sending the milestone report:
- [ ] Every task in the milestone is `done` or explicitly moved, with a reason.
- [ ] Every "done when" of the milestone is verified, with evidence (test output, device numbers).
- [ ] Unit and headless tests pass.
- [ ] Device run done if the milestone touched rendering, input or performance; numbers within budget or the gap reported.
- [ ] Security and license check done.
- [ ] Spec updated if any decision changed during the milestone.
- [ ] Ledger totals computed per phase.
Then send the milestone report and wait for the user's approval.
