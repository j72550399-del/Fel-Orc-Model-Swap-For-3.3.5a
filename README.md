# WoW 3.3.5a Playable Fel Orc Male Model Swap (`patch-4.mpq`)

Replaces the standard playable **Orc Male** (`Character\Orc\Male`) in **World of Warcraft 3.3.5a (build 12340)** with a fully player-rigged **Fel Orc Male** model—complete with 3D back/shoulder/forearm spikes, glowing red eyes, full armor/geoset compatibility, and all 40 external `.anim` sequence files so it runs with **zero `ERROR #132` crashes**.

## Features
- **Full 3D Spikes & Glowing Eyes:** Uses Blizzard's full player-geoset `FelOrcMale.m2` + `.skin` files with all `.anim` sequences properly mapped to `OrcMale*`.
- **Three Selectable Skin Variants on Character Creation:**
  - **Crimson Red (`_00`):** Classic Hellfire Citadel / Mannoroth-blood Fel Orc.
  - **Charcoal / Black (`_01`):** Shattered Hand / Blackrock Fel Orc variant.
  - **Green Chaos Hybrid (`_02`):** Green Orc skin with full 3D bone spikes and glowing red eyes.
- **No External Injector Required:** Works with a standard patched `Wow.exe` (`12340`).

---

## Installation

### Step 1: Download `patch-4.mpq`
1. Go to the **[Releases](../../releases)** page of this repository and download `patch-4.mpq`.
2. Place `patch-4.mpq` inside your WoW client's `Data\` folder (e.g., `World of Warcraft\Data\patch-4.mpq`).
   > **Note:** If you already have a `patch-4.mpq` in `Data\`, rename this file to `patch-5.mpq` or `patch-Z.mpq` (requires patch `#21` below).

### Step 2: Patch `Wow.exe` to Load Custom MPQs
A stock 3.3.5a `Wow.exe` will crash or ignore custom `.mpq` archives unless signature checks are removed:
1. Download **[St0ny's AIO WoW EXE Patcher](https://github.com)**.
2. Back up your clean `Wow.exe` (build `12340`), then run the patcher on `Wow.exe`.
3. Enable these exact patch numbers:
   ```text
   1 12 13 14 20 21
   ```
   - `1` — 4GB patch (Large Address Aware)
   - `12` — Disable `Scan.dll`
   - `13` — Disallow client patches from the server
   - `14` — Disallow hardware surveys from the server
   - `20` — Allow unsigned / incorrectly signed MPQs *(required)*
   - `21` — Allow extended MPQ names (e.g., `patch-Z.mpq`)
4. Press **Enter** twice to apply and save, delete your WoW `Cache\` folder, and launch `Wow.exe`.

---

## Troubleshooting
- **Missing spikes or green skin on existing Orcs:** Cycle the **Skin Color** options at a Barber Shop or on the **Create New Character** screen to switch between the **Red**, **Black**, and **Green Chaos** Fel Orc skin variants.
- **`ERROR #132` on launch:** Make sure you are using a clean 3.3.5a (`12340`) `Wow.exe` patched with options `1 12 13 14 20 21` and that your `Cache\` folder was cleared after adding `patch-4.mpq`.

## Disclaimer
This is a client-side cosmetic model swap for educational and private-server use. Always check your server's rules regarding client modifications before using custom MPQs online.
<img width="1152" height="864" alt="image" src="https://github.com/user-attachments/assets/d27c7048-4319-4e23-9228-6365e6940aa9" />
<img width="1152" height="864" alt="image" src="https://github.com/user-attachments/assets/f5f13e64-2c88-4db9-9635-e6ab7aa927e8" />
