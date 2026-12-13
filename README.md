# DragonAge‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0284c7?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-7c3aed?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-0d9488?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-ea580c?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-16a34a?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
</div>

*A lightweight, user‑friendly tool for managing in‑game adjustments in *Dragon Age: Inquisition* and *Dragon Age II*.
---

## Quick Pitch

Ever found yourself stuck on a hard level, or simply wanting to experiment with character builds without the usual grind? DragonAge‑Cheats lets you tweak combat stats, unlock abilities, and adjust item properties on the fly—all while keeping your game state intact and reversible. Built with a clean CLI interface, the tool works on Windows and Linux, and it respects the original game files by creating a backup before any changes are applied.

---

## What You Get

| Feature | Description |
|---------|-------------|
| **Stat Boosts** | Increase or decrease attributes such as Strength, Intelligence, or Agility by a specified amount. |
| **Ability Unlocks** | Grant any skill or talent to a character instantly. |
| **Item Modification** | Alter weapon damage, armor rating, or add special effects. |
| **Batch Editing** | Apply the same change to multiple characters or items with a single command. |
| **Undo System** | Revert the last change or restore the original game files from the backup. |
| **Cross‑Platform** | Runs natively on Windows, macOS, and Linux (requires Python 3.8+). |
| **Extensible** | Add custom patches via the `--script` option, allowing community‑written modifications. |
| **Logging** | A detailed log file records every action, facilitating troubleshooting. |
| **Documentation** | The tool ships with a comprehensive help system and example scripts. |

---

## First Run

1. **Clone the repository**
   ```bash
 git clone https://github.com/YourUsername/DragonAge-Cheats.git
 cd DragonAge-Cheats
   ```

2. **Create a virtual environment (recommended)**
   ```bash
 python3 -m venv .venv
 source .venv/bin/activate # On Windows use `.venv\Scripts\activate`
   ```

3. **Install dependencies**
   ```bash
 pip install -r requirements.txt
   ```

4. **Locate your game data folder**
 The tool needs the `Data` directory inside your Dragon Age installation.
 Example paths:
 - Windows: `C:\Program Files (x86)\Steam\steamapps\common\Dragon Age Inquisition\Data`
 - Linux: `/home/username/.local/share/Steam/steamapps/common/Dragon Age Inquisition/Data`

5. **Run the help command to see available options**
   ```bash
 python dragonage_cheats.py --help
   ```

6. **Apply a quick test change**
   ```bash
 python dragonage_cheats.py --game-path "/path/to/Data" \
                              --character "Varric" \
                              --stat "Strength" \
                              --increase 5
   ```

 *The tool will back up the original files to `backups/`, apply the change, and log the operation.*

---

## Command Reference Table

| Flag | Short | Purpose | Example |
|------|-------|---------|---------|
| `--game-path` | `-g` | Path to the game's `Data` folder | `-g "/mnt/games/DragonAgeII/Data"` |
| `--character` | `-c` | Target character name | `-c "Morrigan"` |
| `--stat` | `-s` | Attribute to modify | `-s "Intelligence"` |
| `--increase` | `-i` | Additive increase to the stat | `-i 10` |
| `--decrease` | `-d` | Additive decrease to the stat | `-d 3` |
| `--unlock` | `-u` | Unlock a skill or talent | `-u "Fireball"` |
| `--item` | `-I` | Target item ID or name | `-I "Longbow"` |
| `--damage` | `-D` | Set item damage | `-D 42` |
| `--armor` | `-A` | Set armor rating | `-A 15` |
| `--batch` | `-b` | Apply changes to all listed entities | `-b` |
| `--undo` | `-r` | Revert the most recent change | `-r` |
| `--restore` | `-R` | Restore from the latest backup | `-R` |
| `--script` | `-S` | Path to a custom patch script | `-S "patches/extra_abilities.py"` |
| `--log` | `-l` | Path to custom log file | `-l "logs/cheats.log"` |
| `--verbose` | `-v` | Increase output verbosity | `-v` |
| `--help` | `-h` | Display help information | `-h` |

### Typical Usage Scenarios

1. **Boost a character’s defense**
   ```bash
 python dragonage_cheats.py -g "/Data" -c "Alistair" -s "Agility" -increase 8
   ```

2. **Grant a new ability to all party members**
   ```bash
 python dragonage_cheats.py -g "/Data" -b -u "Divine Shield"
   ```

3. **Change the damage of a weapon**
   ```bash
 python dragonage_cheats.py -g "/Data" -I "Dragon Slayer Sword" -D 60
   ```

4. **Undo the last applied change**
   ```bash
 python dragonage_cheats.py -r
   ```

5. **Restore the entire game to its original state**
   ```bash
 python dragonage_cheats.py -R
   ```

---

## Update Notes

| Version | Date | Highlights |
|---------|------|------------|
| 1.0.0 | 2026‑11‑01 | Initial release – core stat, item, and ability manipulation. |
| 1.1.0 | 2026‑11‑15 | Added batch editing and undo functionality. |
| 1.2.0 | 2026‑12‑02 | Introduced custom script support and enhanced logging. |
| 1.3.0 | 2026‑12‑10 | Fixed path resolution on macOS, added verbose mode. |
| 1.4.0 | 2026‑12‑20 | Minor bug fixes, updated dependency list, improved error handling. |

*All updates are fully backward compatible. The tool will automatically migrate older backups to the new format when the first command is executed after an upgrade.*

---

## Frequently Asked Questions

**Q1: Does this tool break my game or cause crashes?**
A1: No. Every modification is applied to a copy of the original files, and a full backup is created before the first change. If you experience instability, simply run the `--restore` command to revert to the original state.

**Q2: Can I use this on a shared or cloud‑synced installation?**
A2: Yes. The tool works with any local copy of the `Data` folder. If you use a cloud service that syncs the folder, the backups will also be uploaded, preserving your changes.

**Q3: Is it possible to automate daily adjustments?**
A3: Absolutely. The CLI can be scripted in a batch file, PowerShell script, or shell script. The `--script` option allows you to define a set of changes in a Python file that the tool executes sequentially.

**Q4: What happens if I accidentally delete the backup folder?**
A4: Without the backup, the tool cannot revert changes automatically. However, you can manually restore the original files from your own copy of the game installation or from a system snapshot.

**Q5: Can I contribute new features or bug fixes?**
A5: Yes! Fork the repository, make your changes, and open a pull request. Please include unit tests and documentation updates whenever possible.

**Q6: Does this affect multiplayer or online sessions?**
A6: The tool modifies local game data only. It does not interact with any online servers, so multiplayer sessions remain unaffected. Nonetheless, avoid modifying files while an online session is active to prevent potential desynchronization.

---

## Contributing

1. **Fork the repository** and create a new branch for your feature or fix.
2. **Write tests** for any new functionality; the test suite uses `pytest`.
3. **Update documentation** if your changes alter usage or add new commands.
4. **Open a pull request** with a clear description of the problem solved and the approach taken.

All contributions are welcome, from small bug patches to new feature ideas. The community thrives on collaboration, so feel free to discuss improvements in the Issues tab.

---

## License

DragonAge‑Cheats is distributed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

## Acknowledgements

- **Python Community** – for the robust ecosystem of libraries that make this tool possible.
- **Open‑Source Contributors** – whose projects inspired parts of the command‑line interface and data‑handling logic.
- **Dragon Age Fans** – for inspiring the development of a flexible, community‑driven adjustment tool.

---