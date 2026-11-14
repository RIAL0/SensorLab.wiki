# File Manager

Tool 8 of 17 in the main menu.

<img src="https://raw.githubusercontent.com/RIAL0/SensorLab/main/docs/screens/file-manager.jpg" width="360" alt="File Manager">

A file manager for the microSD card. Folders and files have distinct icons, coloured by type.
Opening a file picks the right tool: WAV files play, text files open in the editor, anything else
is shown as a hex dump.

| Key | Action |
|---|---|
| `;` `.` | Move through the list; it wraps, so up from the first item jumps to the last |
| `Enter` | Open the file or folder |
| `,` or `` ` `` | Up one folder |
| `Tab` or `M` | Action menu with everything below |
| `C` / `X` / `V` | Copy / cut / paste here |
| `R` | Rename |
| `N` | New folder |
| `T` | New text file |
| `D` | Delete (asks first; folders are deleted with their contents) |
| `I` | Information about the selected item |
| `H` | Hex view |
| `S` | SD card report |

Pasting where the name already exists creates `name_copy.ext`; nothing is overwritten. The SD card
report covers the card type and capacity, the maker, product name, serial number and manufacture
date read from the card, the filesystem format and cluster size, and used and free space.

---
[[< IMU Motion|IMU-Motion]] &nbsp;|&nbsp; [[All tools|Home#tools]] &nbsp;|&nbsp; [[Text Editor >|Text-Editor]]
