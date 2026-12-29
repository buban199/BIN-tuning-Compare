# Bin Compare

**See exactly what was changed in an ECU firmware file.** Drop in two `.bin` files and get a plain answer: how much differs, where, and whether only the calibration was touched or the program code as well.

**[⬇ Download for Windows](https://github.com/buban199/BIN-tuning-Compare/releases/latest/download/BinCompare.exe)** &nbsp;·&nbsp; [All versions](https://github.com/buban199/BIN-tuning-Compare/releases) &nbsp;·&nbsp; [Telegram](https://t.me/chip_esp) &nbsp;·&nbsp; [Описание на русском](README.ru.md)

One small `.exe`, about 6 MB. No installation. Windows 10 and 11, 64-bit.

![Two firmware files compared: only the calibration is changed](screenshots/simple.png)

## What it does

- **Answers in plain words.** "Only the calibration is changed" or "Warning: the program code is changed", with the percentage of the file that differs.
- **Shows every change.** Address, bytes of both files, and what happened: values increased by 8% on average, bytes replaced, and so on.
- **Reads the firmware ID from inside the file.** ECU type, software numbers, dataset and calibration area, even when the file name says nothing.
- **Finds the matching file in your archive.** Pick a folder and it lists identical files, files most likely based on yours, and similar ones. Subfolders are included, file names and extensions do not matter.
- **Understands virtual reads.** Blank areas that were never read are not counted as differences.
- **Maps the whole firmware.** One picture shows where the changes are.
- **Saves reports** to TXT, and address lists to CSV for Excel.

## Two modes

**Simple** shows the result and a table of changes. **Full** adds a hex view, values in 8, 16 and 32 bits, search by bytes or text, a base address and the history of comparisons.

![Full mode with the hex view](screenshots/full.png)

## Find the original for a tuned file

![Search results grouped by similarity](screenshots/find-similar.png)

## Supported firmware

Any two `.bin` files can be compared byte by byte. Identification was checked on a set of 150 real files, and the ECU type or a firmware number was read in 145 of them. Among them:

| Family | Examples |
|---|---|
| Bosch EDC16, EDC17 | EDC16C31, EDC17C46, EDC17C50, EDC17C74, EDC17CP20, EDC17CP46 |
| Bosch ME7, MED17 | ME7.1.1, MED17.1, MED17.5, MED17.9.8 |
| Bosch MD1, MG1 | MD1CP004, MD1CS001, MD1CS003, MG1CS003, MG1CS201 |
| Other ECUs | Simos, Marelli 4HV, Delphi, Denso |
| Gearboxes | DQ200, DQ250, DL501, AL551, AL552, ZF 8HP |

The split into calibration and code is shown when the file contains a layout the program knows. Encrypted files can be compared, but their numbers cannot be read.

## How to use

1. Download `BinCompare.exe` and run it.
2. Drop two `.bin` files into the window.
3. Read the result. Double-click a change to see its bytes.

The interface is in English and Russian. If it opens in Russian, press **Настройки** at the top right and choose **English**. There are dark and light themes.

## Is it safe?

- The program only reads your firmware files and never changes them.
- It does not send your files anywhere. Everything runs on your computer.
- The `.exe` is not digitally signed yet, so Windows SmartScreen may warn you on the first run. The SHA-256 checksum of each version is on its [release page](https://github.com/buban199/BIN-tuning-Compare/releases).

Bin Compare shows differences. It does not edit firmware, fix checksums or name the maps.

## Feedback

Found a file it reads wrong, or missing a feature? Write on [Telegram](https://t.me/chip_esp) or open an [issue](https://github.com/buban199/BIN-tuning-Compare/issues). Please do not attach firmware you have no right to share.

---

By TorqueXpert. This repository holds the ready program and its description, the source code is not published. Licences of the components it uses are in [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt). Names of ECUs and manufacturers belong to their owners and are used only to describe compatibility.
