# Bin Compare

**See exactly what was changed in an ECU firmware file.** Drop in two `.bin` files and get a plain answer: how much differs, where, and whether only the calibration was touched or the program code as well.

**[⬇ Download for Windows](https://github.com/buban199/BIN-tuning-Compare/raw/main/download/BinCompare.exe)** &nbsp;·&nbsp; version 1.66 &nbsp;·&nbsp; [Website](https://torquexpertsd.com/) &nbsp;·&nbsp; [Telegram](https://t.me/chip_esp) &nbsp;·&nbsp; [Описание на русском](README.ru.md)

One small `.exe`, under 7 MB. No installation. Windows 10 and 11, 64-bit.

![Two firmware files compared: only the calibration is changed](screenshots/simple.png)

## What it does

**Compare**

- **Answers in plain words.** "Only the calibration is changed" or "Warning: the program code is changed", with the percentage of the file that differs.
- **Shows every change.** Address, bytes of both files, and what happened: values increased by 8% on average, bytes replaced, and so on.
- **Tells calibration from code.** When the program knows the layout of the file, it shows which area each change is in.
- **Maps the whole firmware.** One picture shows where the changes are.
- **Understands virtual reads.** Blank areas that were never read are not counted as differences.

**Identify**

- **Reads the firmware ID from inside the file.** ECU type, software numbers, dataset and calibration area, even when the file name says nothing.
- **Puts both files side by side.** Numbers that differ are highlighted, and you can copy them or save them to TXT.

**Find**

- **Finds the matching file in your archive.** Pick a folder and it lists identical files, files most likely based on yours, and similar ones. Subfolders are included, file names and extensions do not matter.
- **Searches by number too.** Type a software number instead of using the one from your file.

**Save**

- **Reports** go to TXT, and address lists go to CSV for Excel.
- **The last pair of files** opens again at the next start.

## Two modes

**Simple** shows the result and a table of changes. **Full** adds a hex view, values in 8, 16 and 32 bits, search by bytes or text, a base address and the history of comparisons.

![Full mode with the hex view](screenshots/full.png)

## Know what firmware it is

![Identification of two firmware files side by side](screenshots/identification.png)

## Find the original for a tuned file

![Search results grouped by similarity](screenshots/find-similar.png)

## Supported firmware

Any two `.bin` files can be compared byte by byte. Identification was checked on 166 different unencrypted files from a real archive, and the ECU type or a firmware number was read in every one of them. Among them:

| Family | Examples |
|---|---|
| Bosch EDC15, EDC16, EDC17 | EDC15P+, EDC16C31, EDC16CP34, EDC17C46, EDC17C50, EDC17C74, EDC17CP20, EDC17CP46 |
| Bosch ME7, MED17, MEV17 | ME7.1.1, MED17.1, MED17.2, MED17.5, MED17.7.5, MED17.9.8, MEV17.4 |
| Bosch MD1, MG1 | MD1CP002, MD1CP004, MD1CS001, MD1CS003, MG1CS003, MG1CS201, MG1UA008 |
| Siemens, Continental | MSV80, Simos 3, 12, 16, 18 |
| Delphi | DCM6.2, DCM7.1AP |
| Other ECUs | Marelli 4HV, Denso |
| Gearboxes | DQ200, DQ250, DL501, AL551, AL552, ZF 8HP |

The split into calibration and code is shown when the file contains a layout the program knows. Encrypted containers such as `.frf`, `.sgo`, `.mmf` and `.pcm` are recognised as encrypted: they can be compared, but their numbers cannot be read.

## How to use

1. Download `BinCompare.exe` and run it.
2. Drop two `.bin` files into the window.
3. Read the result. Double-click a change to see its bytes.

The interface is in English and Russian. On the first start it follows the language of Windows: Russian on a Russian system, English on any other. You can change it in **Settings**, and the choice is remembered. There are dark and light themes.

![Light theme](screenshots/light.png)

## What is new in 1.66

Since 1.60:

- Picks English or Russian by the language of Windows on the first start
- Reads more ECUs: Delphi DCM6.2 and DCM7.1AP, BMW Siemens MSV80, PSA MEV17.4, BMW/MINI MED17.2, EDC15P+, EDC16CP34 and more exact Simos types
- Recognises more encrypted containers and says so
- New Settings and About windows, with a short explanation of every option

## Is it safe?

- The program only reads your firmware files and never changes them.
- It does not send your files anywhere. Everything runs on your computer.
- The `.exe` is not digitally signed yet, so Windows SmartScreen may warn you on the first run. You can check the download against its [SHA-256 checksum](download/BinCompare.exe.sha256).

Bin Compare shows differences. It does not edit firmware, fix checksums or name the maps.

## Feedback

Found a file it reads wrong, or missing a feature? Write on [Telegram](https://t.me/chip_esp) or open an [issue](https://github.com/buban199/BIN-tuning-Compare/issues). Please do not attach firmware you have no right to share.

---

By TorqueXpert. This repository holds the ready program and its description, the source code is not published. Licences of the components it uses are in [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt). Names of ECUs and manufacturers belong to their owners and are used only to describe compatibility.
