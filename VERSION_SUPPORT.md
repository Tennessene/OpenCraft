# Version support plan

The plan for making every Minecraft version work in OpenCraft. Written 2026-12-14.

## The goal

OpenCraft should work like the official Minecraft launcher: you can pick any release, and it plays. "Works" means it plays just as 1.21.5 did on QuestCraft. A version only counts as done after it has passed the full checklist below on a headset.

- **1.18.2 and newer:** play in VR.
- **Older than 1.18.2:** listed and marked unavailable for VR, not hidden. VR for these comes later, once everything newer works (see [Later: versions before 1.18.2](#later-versions-before-1182)).

## Where things stand

| | Status |
|---|---|
| 1.21.11 | Works end to end on a Quest 2, on `main`. Not yet retested on `mc-26.3`. |
| Other listed versions (1.19.2 to 1.21.10) | Offered in the app, never tested in OpenCraft. |
| 26.3 | Hasn't launched yet. Its Quest VR code was switched on and upstream's 1.3.19 merged on 2026-12-16 (`mc-26.3`); not tested on a headset since. |
| 26.4 | Not started. Upstream Vivecraft began a `Multiloader-26.4` branch on 2026-12-16, still unfinished. |
| Version menu | Shows the hand-kept list in `pojlib/supportedVersions.json`. |
| Default mods | Sodium and other performance mods install automatically on every listed version except 26.3. Iris isn't installed on any version. |

## Why OpenCraft needs its own Vivecraft for each version

Vivecraft is the mod that puts the game in VR. Upstream Vivecraft (the builds on Modrinth) only supports PC VR. Upstream's `openxr` branch does contain code for standalone headsets, but that code is commented out, and the branch stops at 26.2. So the launcher can't simply fetch Vivecraft from Modrinth: each version needs a Quest build.

QuestCraft makes its Quest builds by changing upstream Vivecraft in the same few ways on every version:

| Change | What it does |
|---|---|
| Re-enable the Android OpenXR code | Uncomments upstream's start-up code for standalone headsets and adds the OpenGL ES bindings the Quest needs |
| Default settings | VR on, OpenXR instead of SteamVR, no VR on/off toggle, no update messages |
| VR native library | Which native library the mod loads: `vloader` (built by Pojlib), or `qcxr` on QuestCraft's 1.20.1, 1.21.11 and 26.2 branches |
| A 5-second wait at VR start-up | Gives QuestCraft's app time to get ready. Not on the three branches that load `qcxr` |
| Controller fixes | Bindings for Quest, Pico and Index controllers; held items at the right angle |
| Frame-timing fixes | Only on 1.21.5, 1.21.8 and 1.21.10 |
| Multiview | Draws both eyes in one pass, which is faster. Only on 1.20.1, 1.21.11 and 26.2 |

QuestCraft has Quest branches for **1.19.2, 1.19.4, 1.20.1, 1.20.4, 1.20.6, 1.21.1, 1.21.4, 1.21.5, 1.21.7, 1.21.8, 1.21.10, 1.21.11 and 26.2**. There is no Quest Vivecraft anywhere for the other versions from 1.18.2 up, so OpenCraft has to make those:
- 1.18.2
- 1.19, 1.19.1, 1.19.3
- 1.20, 1.20.2, 1.20.3, 1.20.5
- 1.21, 1.21.2, 1.21.3, 1.21.6, 1.21.9
- 26.1, 26.1.1, 26.1.2, 26.3, 26.4

For each one, the recipe is the same as for the 26.3 port in [`vivecraft/`](vivecraft/MODIFICATIONS.md):
1. Start from upstream Vivecraft's branch for that game version.
2. Merge in upstream's `openxr` branch.
3. Apply the Quest changes above.

Step 3 repeats from version to version, so it can be scripted. Step 2 is the hard part, because it needs fixing by hand wherever the game's code changed. It's easiest near a version that already has it and hardest for 26.x, where the rendering changed a lot.

Some versions are so close to a neighbour that one build may cover both, for example 1.19.1 and 1.19.2. Those still get tested separately.

## Owning our sources

OpenCraft shouldn't depend on anything that could disappear upstream. If Vivecraft, QuestCraft or anyone else deletes a branch, release or download, OpenCraft must still build and run.

- **Our own Vivecraft fork.** Every version's Quest Vivecraft lives in an OpenCraft-owned repository, with full history. The current `vivecraft/` folder holds only 26.3, which is also in the fork as `opencraft/26.3`. Two ways to hold the rest:
  - **A separate repository** with one branch per game version, forked from upstream Vivecraft. This keeps upstream's history and makes merging upstream fixes easy. Recommended.
  - **One folder per version inside this repository.** Simpler to find, but it makes this repository very large.
- **Mirror the upstream branches we start from.** Keep copies of upstream Vivecraft's branches (`Multiloader-*`, `openxr`, `openxr-legacy`) and QuestCraft's `OpenXR-*` branches in our fork. A clone keeps full history, so these survive even if the originals are deleted.
- **Host our own builds.** Publish each version's Vivecraft jar ourselves, for example as GitHub releases, and point `mods.json` at those, not at QuestCraft's releases. Vivecraft is LGPL-3.0, so publishing modified builds is allowed as long as the source is published too.
- **The same for other downloads.** Anything the launcher downloads from a QuestCraft-owned location gets moved to an OpenCraft-owned location, or rebuilt from open source. Today that includes:
  - the Vivecraft jars
  - the Java 21 runtime, from QuestCraft's build repository, which has no license file. One option is to use the same open-source Android JDK builds we already use for Java 25.

  Third-party mods (Sodium, Lithium and others) can keep downloading from Modrinth. Hosting copies of them ourselves needs each mod's license checked first.

### What to fork

The rule: fork anything run by a small team or one person that the build or the game can't do without. Skip big, long-lived projects. A fork that only mirrors upstream costs almost nothing; it's changing it that costs effort.

**Fork:**

| What | Why |
|---|---|
| Vivecraft: upstream, plus QuestCraft's `OpenXR-*` branches | Every version's Quest build starts from these |
| QuestCraft's Pojlib (based on PojavLauncher) | Our copy in `pojlib/` has the source but not the history. Keeping the history makes merging their later fixes easier. |
| QuestCraft's Unity app (QCXR-XR-Wrapper) | Same reason, for `wrapper/` |
| QuestCraft's `lwjgl3` fork | Vivecraft gets its OpenXR library from it at build time. If it goes, Vivecraft stops building. Highest risk. |
| The Java runtime builds: QuestCraft's (Java 21) and AngelAuraMC's (Java 25) | The game can't run without them, and both are small projects |
| MobileGlues | We commit a prebuilt copy but not its source |
| PojavLauncher | Lower priority: Pojlib already holds what we use. Kept as a reference. |
| Small libraries built through JitPack: bHaptics `tact-java`, `android_gamepad_remapper` | JitPack builds them from GitHub on demand. If the GitHub repo goes, our build breaks. |

**Done 2026-12-14:** forked under the Tennessene account, every branch included:
- VivecraftMod (from upstream Vivecraft)
- Pojlib and QCXR-XR-Wrapper (from QuestCraft)
- lwjgl3 (from QuestCraft)
- angelauramc-openjdk-build, MobileGlues, PojavLauncher, tact-java and android_gamepad_remapper

They can move to an OpenCraft organisation later; GitHub redirects the old addresses.

QuestCraft's VivecraftMod and android-openjdk-build-multiarch are in the same families as two of those forks, so their branches and tags were copied in under a `questcraft/` prefix:
- into Tennessene/VivecraftMod (for example `questcraft/OpenXR-1.21.5`)
- into Tennessene/angelauramc-openjdk-build

**Still to do:**
- the sync job
- the sources mirror

**Don't fork:** LWJGL, SDL, the Khronos OpenXR loader, Fabric, Gradle, Unity. They're large and well established. The Mojang, Microsoft and Modrinth services can't be forked anyway.

**Services we can't fork:** skin images (minotar, starlight) and log uploads (mclo.gs). These are minor, so the launcher should keep working when they're down.

Two caveats:
- **A fork only helps if we can rebuild from it.** For every prebuilt file we commit (MobileGlues, the Java runtimes, the OpenXR library jar), there should be a way to rebuild it from our fork, ideally a script like `pojlib/scripts/build-sdl3.sh`. Otherwise we'd own the source but still depend on someone else's binary.
- **GitHub forks are mostly but not entirely safe.** If an upstream repository is deleted, its forks survive. If it's taken down for legal reasons, forks can go with it. For the critical ones (Vivecraft, `lwjgl3`, the Java runtimes), also keep a backup copy outside GitHub.

A scheduled GitHub Action can keep the forks in sync with upstream, so we keep getting their fixes without anyone having to remember.

### How forks and the sources mirror work together

OpenCraft protects its outside sources in two ways. They solve different problems, and we need both.

| | Forks | Sources mirror |
|---|---|---|
| What it is | A full copy of another project's repository, with all its history and branches | One GitHub repository whose releases hold exact copies of every file OpenCraft downloads |
| What it's for | **Working on** other projects' code: Vivecraft per version, Pojlib, MobileGlues | **Keeping** the exact files we depend on, so a download can never vanish or change |
| What it holds | Source code only | Finished files: jars, Java runtimes, native libraries, source archives |
| What it can't do | Doesn't copy release downloads. If upstream is taken down for legal reasons, forks in its family can go too. | Can't be worked on: it's a shelf of files, not code |

#### Forks

A fork is our own copy of a repository, under our account, with everything up to the moment it was made.

1. **Keeping up with upstream.** A scheduled GitHub Action pulls upstream's new commits into our fork, for example once a day. Our fork only gains: if upstream deletes a branch or rewrites history, our copy keeps what it had.
2. **Our own changes** go on our own branches, never on upstream's. For Vivecraft, each game version gets an `opencraft/<version>` branch, made by merging upstream's branch for that version, upstream's `openxr` branch and QuestCraft's Quest changes. Upstream's branches stay untouched copies, so syncing never collides with our work.
3. **QuestCraft's branches.** GitHub allows one fork per family of related repositories, and QuestCraft's VivecraftMod is in the same family as upstream Vivecraft. So QuestCraft's branches are copied into our Vivecraft fork under a `questcraft/` prefix (for example `questcraft/OpenXR-1.21.5`), and the sync job copies those too. The same applies to QuestCraft's Java 21 build repository and AngelAuraMC's, which share a family.
4. **Building from forks.** Where OpenCraft's build pulls source from GitHub (for example `lwjgl3` through JitPack), it points at our fork, not the original.

#### Sources mirror

A separate public repository, `Tennessene/opencraft-sources`, holds every pinned file in its releases:
- our Vivecraft builds for each version
- the Java 21 and Java 25 runtimes
- the OpenXR library jar
- the SDL source archive
- any mods whose licences allow redistribution

The Minecraft game files are never mirrored: they come only from Mojang.

1. **Every download has a checksum.** Each entry in `mods.json`, each Java runtime and each build input records the file's SHA-256 (or Modrinth's published SHA-512). A file that doesn't match is rejected. This is worth doing even without the mirror: today, mods and Java runtimes are installed without any check.
2. **Fallback.** The downloader tries the original link first. If it fails, it tries the same file in the mirror. Because the checksum must still match, the mirror can never slip in a different file. This applies in two places:
   - **Pojlib's downloader**, on the headset, for mods, Vivecraft and the Java runtimes
   - **the build scripts**, for build inputs
3. **Adding a file.** When something new is pinned (a new mod version, a new Vivecraft build), it gets uploaded to the mirror with its checksum in the same change.
4. **A CI check** fails if any pinned file isn't in the mirror, or its checksum doesn't match. So nothing gets forgotten.
5. **Licences.** Only files we're allowed to redistribute go in the mirror. Each mod's licence gets checked first. Mods that can't be redistributed still download from Modrinth only, checked by checksum.

#### Backups outside GitHub

Both the forks and the mirror live on GitHub. So for the critical ones (Vivecraft, `lwjgl3`, the Java runtimes and the sources mirror), we also keep a backup copy somewhere else. That could be a regular backup of the forks' history and the mirror's files, or a second git host.

## Replacing closed-source parts

Anything that's really closed source gets reimplemented in the open. Known items:

| Item | Status |
|---|---|
| LightThinWrapper | Not included. OpenCraft's app replaces it. |
| `pojlib/libs/unity-classes.jar` | Unity's own jar, needed only to compile. Replace with small stub classes. |
| `qcxr` native library | Loaded by QuestCraft's 1.20.1, 1.21.11 and 26.2 Vivecraft branches. Where it comes from is unknown. If it's closed, our builds keep using the open `vloader` from Pojlib, extended where needed. |
| Java 21 runtime download | Unlicensed (see above). Replace with an open build. |
| Microsoft sign-in app ID | Not closed source, but it's QuestCraft's. OpenCraft needs its own Azure app ID, approved by Mojang. |

## The version menu

Make it work like the official launcher:
1. List every release from Mojang's version manifest (`version_manifest_v2.json`). Pojlib already reads this file to download the game. The menu just doesn't use it yet.
2. For the version picked, look up Fabric Loader, OpenCraft's Vivecraft build, Fabric API, Sodium and the other default mods automatically, so new versions don't need hand edits.
3. Mark versions with no Vivecraft build as unavailable for VR.
4. Pick the Java runtime from the manifest's `javaVersion` field. Pojlib already does this.

Listing and downloading versions this way is what every third-party launcher does, and it's allowed. The game files come from Mojang's servers, for a player who owns the game. OpenCraft never hosts or bundles them.

## Default mods on 26.x

Install Sodium automatically on 26.3 and 26.4, as on the older versions. Releases exist: Sodium `0.9.4` and Fabric API `0.169.4` for both. Add Sodium only after 26.3 runs without it, so a failure can be traced to the right change. What needs checking on the headset: Sodium on the Quest's graphics path (MobileGlues), and alongside our ported Vivecraft.

## Testing checklist

Go one version at a time, using the `mc-26.3` build. Close every other app first:

```bash
adb shell am force-stop <app id>
```

For each version:
1. Create an instance with default mods on. Everything downloads without errors.
2. Press Play. The game launches into VR.
3. Create a single-player world, then load it again.
4. Controllers, menus and the keyboard work.
5. The frame rate is acceptable with the default mods.
6. Quitting returns to the lobby.
7. Launching a second time works.

At every step, read three logs:
- the log shown in the launcher
- `latestlog.txt` (in `/sdcard/Android/data/<app id>/files/`)
- `adb logcat -b crash`

Problems get explained, and fixed only once a fix is agreed.

## Order of work

1. **Without the headset:**
   - finish the forks: copy QuestCraft's branches in and add the sync job
   - set up the sources mirror, with checksums in `mods.json`
   - merge upstream's Vivecraft 1.3.19 into the 26.3 port (done 2026-12-16)
2. **On the headset, existing versions:** test 1.21.11 (the known-good version), then 1.21.5, then the rest of the current list.
3. **26.3:** keep fixing until it launches and plays. Then add Sodium.
4. **Fill the gaps:** build Quest Vivecraft for the versions QuestCraft never covered, starting with the easiest (1.19.1, then the other versions next to an existing branch).
5. **Version menu:** switch it to the manifest, with automatic mod lookup.
6. **26.4:** start from upstream's `Multiloader-26.4` branch once it's finished, or port from our 26.3.
7. **Replace closed-source and QuestCraft-hosted parts**, as each one comes up.

## Later: versions before 1.18.2

Before 1.18.2, Vivecraft wasn't a Fabric mod. It was a separate patched copy of the game, built on OptiFine (closed source) and SteamVR, for PC only. These versions also use an older Java and, before 1.13, an older game library. Each would be its own port with no Quest version to start from.

When everything newer works, the realistic route is to bring *modern* Vivecraft back to one popular old version, most likely 1.16.5 or 1.12.2, and go from there.
