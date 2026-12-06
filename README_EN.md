# Azusa 26.2 / 26.3

![icon](icon.png)

> A client-side Minecraft modpack: **26.2** on Fabric **0.19.5** (stable line) / **26.3** on Fabric **0.20.1** (test line) · by **sd_dt**

Install: import the `.mrpack` from Releases with Modrinth App / PCL / HMCL —
**26.3 test build** `Azusa-v2.0.5test-26.3.mrpack` (Pre-release), **26.2 stable build** `Azusa-v2.1.3-26.2.mrpack`;
older versions: <https://github.com/sd-dt/Azusa-v2.0-26.2/releases>.

26.2 line: **126 mods** come from Modrinth; the other **24** cannot be found on Modrinth (self-made, community
re-builds, or released elsewhere) — they are documented below.
26.3 test line: **123 from Modrinth**, **21 shipped inside the pack** (full list in that release's notes).

The recipe viewer is **REI (Roughly Enough Items)**; the 26.2 line ships the self-made patch `azusa_rei_noflash`
that removes the "black flash" when a recipe opens or you press ESC to go back — not yet ported to 26.3.

---

## 🧪 26.3 test line (`v2.0.5test-26.3`)

**Minecraft 26.3 + Fabric 0.20.1**, released as a Pre-release alongside the stable 26.2 line. Mods that have no
26.3 build yet are not included here: `Fuzz`, `MasaGadget`, `screenshot_viewer`, `rtssfix`, `syncmatica`,
`gugle-carpet-addition`, `auto-clicker`, `BridgingMod`, `main-menu-credits`, `azusa-safeshutdown`, `azusa_rei_noflash`.

| Change | What it does |
|---|---|
| **`azusa_patches`** (new; replaces 26.2's `azusa_keyguard` / `bf1-nametag-hider` / exit-crash fix) | ① 26.3's `InputConstants` reads the SDL keyboard state directly, so an invalid key code throws `IndexOutOfBoundsException` when entering a world → such codes are now treated as "not pressed"; ② player nametags are hidden together with BetterF1's second state (HUD + hand hidden); ③ `TextureManager.close()` now iterates over a snapshot, removing the `ConcurrentModificationException` on exit. |
| Class rename | 26.3 renamed `EnderMan` to `Enderman`, so `carpet-ams-addition` must be the 26.3 build — the 26.2 jar's mixin target no longer exists and the game refuses to start. |
| Rendering | Iris 1.11.7 + Sodium 0.9.3-beta.1 + Voxy 0.2.20, all on the **OpenGL** backend; the 26.3 Vulkan path (Vitrail) had too many shader/chunk compatibility problems and is not enabled in this line. |
| New mods | `zoomify`, `UniversalEnchantmentInfo`, `malilibime`, plus 26.3 builds of everything else in the pack. |
| Localisation | 12 CozyBA language JSONs contained `//` comments and trailing commas, which made the whole language load fail and the game fall back to English — all fixed before packing. |

`litematica-printer-EMT-Azusa`, `chunkyfly`, `chord`, `instance-mover`, `mcedia`, `satella`, `TSL-Web` and the other
self-made/re-built mods all ship 26.3 builds.

---

## 📌 Mods NOT on Modrinth (26.2 line, shipped in the pack)

### Self-made

| Mod | What it does |
|---|---|
| **`azusa-safeshutdown`** | **Fixes the crash on every game exit.** Two root causes: ① `TextureManager.close()` threw `ConcurrentModificationException` when another mod/thread touched the texture map during shutdown → now it **takes a snapshot first and closes from it**; ② `TextureManager.tick()` still ran after the GL context was destroyed, causing a native `No context is current` crash → it now **skips the tick once the context is gone**. |
| **`litematica-printer-EMT-Azusa`** | **A rework of the litematica printer** (based on [MoMortis/litematica-printer-EMT](https://github.com/MoMortis/litematica-printer-EMT), AGPL-3.0, full source included). Added/fixed: spherical placing & mining, **plane-unbounded mining** (no longer limited by the schematic selection), a bedrock-breaking tab with its own bedrock logic, **improved fluid clearing** (simple mode auto-scans nearby water sources → places the fill block → after the whole area is covered it **auto-switches to a pickaxe** and mines cell by cell), **automatic tool switching** (with durability protection, and it can **fetch a tool from a shulker box**), packet rate limiting (auto cap / reset button), sign-placement orientation fix, HUD work status, ice-for-water optimisation, offhand placing, and extra-block protection for glass. Source: <https://github.com/sd-dt/litematica-printer-EMT-Azusa> |
| **`bf1-nametag-hider`** | **Hides player nametags together with "Better F1 Reborn".** Press F1 to cycle: on the **second** state (HUD + held item hidden) player nametags disappear too; the first state (HUD only) keeps them, the third restores everything. The injection point is `AvatarRenderer.submitNameDisplay` — in 26.2 the player renderer **overrides that method itself** without calling `super`, so an injection on the parent `EntityRenderer` is **silently bypassed** (not a single warning in the log). That is exactly why other "can't toggle player nametags" mods break. This one only affects players, never mob/entity nametags. |
| **`azusa_rei_noflash`** | **Fixes the "black flash" when REI opens a recipe or when you press ESC to go back.** REI switches screens via `Minecraft.setScreenAndShow()`, which **force-renders one extra frame right after the switch** — the screen background is not filled yet, so you see a translucent black frame. This mod turns that call back into a plain `setScreen` (`@Inject` HEAD + cancel) so the screen shows up on the next frame; in 26.2 no other screen uses that method, so nothing else changes. |

### Self-made resource pack

| Pack | What it does |
|---|---|
| **`Azusa 汉化补充&三叉戟修复`** (Chinese localisation + trident fix) | ① **Keybind localisation**: fills in missing keybind names for many mods, including 26.2's derived `key.category.<namespace>.<path>` keys and `tab.*` keys, and ports entries that only existed in `zh_tw` into `zh_cn` (1300+ entries); ② **Mod-menu localisation** via `modmenu.summaryTranslation.*`; ③ **fixes the flipped trident model** in hand. |

### Community re-builds / non-Modrinth releases

| Mod | What it does |
|---|---|
| **`ModernUI`** (self-compiled 3.13.7.13) | Unofficial 26.2 port of Modern UI. This build **patches the "can only blur once per frame" crash**, the **lost `§` color-code parsing** (letter codes like `§c` were dropped, so text meant to be red showed white), and the **in-world text (signs/nametags) rendering pipeline**. |
| **`tweakermore`** (community fix) | masa's TweakerMore: a huge collection of client tweaks (info lines, XP-bar locator points, enchantment level display, pass-through interaction, fly-speed increments, happy-ghast riding, …) plus the schematic material tool. |
| **`screenshot_viewer`** (fixed build) | Browse and manage screenshots **in-game**, no need to leave the game. |
| **`rtssfix`** | Fixes the OpenGL timer-query crash caused by **RTSS / MSI Afterburner injection**, and stabilises FPS / frame-time display. |
| **`yuimorph`** (0.3.0, ported 26.3→26.2) | Client-side **self-disguise rendering**: morph into any entity, disguise picker UI, keybinds and a status HUD. **The first-person arm subsystem is unavailable on 26.2** (the 26.3-only render classes do not exist there and were removed); everything else works. |
| **`chunkyfly`** | Chunky-like client mod: **flies with an elytra automatically** to load/generate chunks, takes non-explosive fireworks from the inventory/hotbar, flies the fastest route and shows progress in the top-left corner. |
| **`chord`** | **Play held instruments live**; a server plugin broadcasts it, listeners need nothing installed. |
| **`satella`** | **Automated villager trading.** |
| **`FriendWineSpin`** | Wrapper mod for the "friend's wine" drinking feature (`fwspin-wrapper`). |
| **`halfmasa`** | Client-side utility: **Xaero save binding, waypoints, creative tools, inventory screens, JEI/REI lookup history**. |
| **`configured`** | Generates **graphical config screens** for almost every mod, so you don't have to hand-edit config files. |
| **`commandtiles`** | **Command tiles**: turn frequently used commands into clickable tiles. |
| **`disc_jockey`** | **Jukebox automation**: auto-play and auto-switch discs, with configurable track lists. |
| **`gugle-carpet-addition`** | A Carpet extension adding a set of useful rules. |
| **`gpumemleakfix`** | Fixes a **GPU VRAM leak** (VRAM growing over long sessions). |
| **`instance_mover`** | **Instance migration** tool: move a whole instance (worlds/configs/mods) elsewhere. |
| **`litematicapass`** | Renders Litematica schematics into an **independent render target**, so Iris shader packs no longer affect or distort them. |
| **`mapmipmapmod`** | Fixes **mipmaps for map textures** (distant maps no longer shimmer / blur together). |
| **`mcedia-irispass`** | Routes Mcedia's **in-world screens** through an independent render target so shaders no longer distort videos. |
| **`TSL-Web`** | Browse the **TSL community in-game**: feed, comments, posting, daily snippets, multi-account switching. |

---

## 💡 Note: double hotbar (turn it off if you don't like it)

If you notice **two hotbars** on the HUD, that is the mod **`double_hotbar`** — it shows **the third row of your
inventory** as a second hotbar, and holding/double-tapping a key swaps between the two bars. **If you don't want it**:

* find **`double_hotbar-*.jar`** in your `mods` folder and add `.disabled` to its name (or delete it);
* or edit `config/double_hotbar.json5` and set `"disableMod"` to `true`;
* or simply turn it off in its in-game config screen.

---

## 📄 License & credits

* Self-made mods and resource packs: made by **sd_dt**, free to include in modpacks with attribution.
* `litematica-printer-EMT-Azusa` is based on **MoMortis**' `litematica-printer-EMT` (AGPL-3.0); this rework is also released under **AGPL-3.0** with full source included.
* All bundled mods remain copyright of **their respective authors**; special thanks to the masa mods, the Sodium/Iris ecosystem and every upstream author.
* Resource packs such as `CozyUI` and `Neko language pack` are used under their original licenses (this pack **does not** include the redistribution-prohibited CozyBA content).
