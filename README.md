# ConnectQueue

[![Version](https://img.shields.io/github/v/release/MedveMarci/ConnectQueue?label=Version&color=d500ff)](https://github.com/MedveMarci/ConnectQueue/releases/latest) [![LabAPI Version](https://img.shields.io/badge/LabAPI_Version-1.1.7-51f4ff)](https://github.com/northwood-studios/LabAPI/releases/tag/1.1.7) [![SCP:SL Version](https://img.shields.io/badge/SCP:SL_Version-14.2.8-e5b200)](https://store.steampowered.com/app/700330/SCP_Secret_Laboratory/) [![Downloads](https://img.shields.io/github/downloads/MedveMarci/ConnectQueue/total?label=Downloads&color=ffbf00)](https://github.com/MedveMarci/ConnectQueue/releases) [![License](https://img.shields.io/github/license/MedveMarci/ConnectQueue?label=License&color=2ea44f)](LICENSE)

An SCP: Secret Laboratory [LabAPI](https://github.com/northwood-studios/LabAPI) plugin which holds connections in a
queue when the server is full, ordered by the ranks.

---

## Features

- When the server is full, joining players are held instead of being kicked. As soon as a
  slot frees up, the player at the front of the queue is let in.
- Queue order comes from `config_remoteadmin.txt`.
- Reserved slot holders and Northwood Staffs skip the queue.
- Waiting players get a hint showing their position and how many people are ahead of them.
- **[CedMod](https://cedmod.nl/) integration** - when CedMod is installed, ranks and reserved slots are read
  from it.

---

## Installation

1. Download `ConnectQueue.dll` and `0Harmony.dll` from
   the [latest release](https://github.com/MedveMarci/ConnectQueue/releases/latest).
2. Move `ConnectQueue.dll` to:
    - Windows: `%AppData%\SCP Secret Laboratory\LabAPI\plugins\global\`
    - Linux: `~/.config/SCP Secret Laboratory/LabAPI/plugins/global/`
3. Move `0Harmony.dll` to:
    - Windows: `%AppData%\SCP Secret Laboratory\LabAPI\dependencies\global\`
    - Linux: `~/.config/SCP Secret Laboratory/LabAPI/dependencies/global/`
4. Start the server once to generate the config, then edit it and restart.

---

## Support

<a href="https://discord.gg/KmpA8cfaSA"><img src="https://www.allkpop.com/upload/2021/01/content/262046/1611711962-discord-button.png" height="80"></a>

---

## Credits

- Made by [MedveMarci](https://github.com/MedveMarci)
