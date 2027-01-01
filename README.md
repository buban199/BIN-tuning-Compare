# Bin Compare

Compare two ECU firmware files on Windows. Bin Compare shows which bytes changed, where they are, and how much the values changed. When it recognises the firmware layout, it also shows whether the changes affect calibration data, program code or both.

**[Download Bin Compare 1.70 for Windows](https://github.com/buban199/BIN-tuning-Compare/releases/download/v1.70/BinCompare.exe)** · [Release notes](https://github.com/buban199/BIN-tuning-Compare/releases/tag/v1.70) · [SHA-256](download/BinCompare.exe.sha256) · [Описание на русском](README.ru.md)

Windows 10 and 11 (64-bit) · Single portable EXE under 7 MB · English and Russian

## Compare two files

1. Run `BinCompare.exe`. No installation is required.
2. Select the original firmware as **File 1** and the modified firmware as **File 2**, then click **Compare**. You can also drag both files into the window.
3. In **Simple** mode, check the summary and the table of changes. Double-click a change to see the bytes at that address.
4. Save the report as a TXT file or export the changed address ranges to CSV.

![Simple mode showing a comparison with changes in the calibration area](screenshots/simple.png)

## Explore calibration maps in 1.70

After comparing the files, switch to **Full → Maps**. Select a table or address range, then click a cell to see the original value, the new value and the address.

- **Heatmap** shows increases in orange and decreases in blue. Choose **Open HEX** to inspect the underlying bytes.
- **2D plot** compares a row or range across both files. Rotate the **3D surface** to see how the shape of a table changed.
- **Find same %** looks for similar changes elsewhere. For example, a target of +3% with a tolerance of 0.25 percentage points matches increases from 2.75% to 3.25%.
- **Copies** shows whether repeated tables or data blocks in the first file were changed consistently in the second.

File 1 is the baseline. A change from 100 to 110 is +10%. Reversing the files gives about −9.1%. Values with a zero baseline are excluded from percentage searches.

Table detection works on files of the same size. Bin Compare estimates table dimensions and axes from the data. It cannot determine a map’s function or convert raw values to physical units. You can still inspect changed ranges when no table is detected.

## Inspect bytes and values

In **Full** mode, use `F7` and `F8` to move between changes. Search for bytes or text, set a base address, or view signed and unsigned 8-, 16- and 32-bit values in either byte order.

![Full mode showing both files in the hex viewer](screenshots/full.png)

The overall difference is the number of changed bytes divided by the size of the larger file. For equal-sized partial reads, Bin Compare tries to skip unread regions. Check that the addresses you care about are present in both files before drawing conclusions from a zero difference.

## Check firmware IDs

Open **Identification** to compare ECU types, part numbers and software versions read from the files. You can copy the results or save them as text.

Version 1.70 reads identifiers from supported Nissan and Infiniti Hitachi files and distinguishes Ford ECU part numbers (`12A650`) from software numbers (`12K532`) when both records are present. It also checks VAG part numbers and four-digit versions against matching PCMflash filenames and TXT reports in the same folder. The displayed IDs always come from the BIN data.

![Firmware identifiers from two files side by side](screenshots/identification.png)

## Find a matching file in your archive

Select **File 1**, click **Find similar** and choose a folder. Bin Compare checks files of the same size, including those in subfolders, regardless of name or extension. You can also search by software number. A close match alone cannot establish that a file is stock.

![Archive search results grouped by similarity](screenshots/find-similar.png)

## Supported firmware

You can compare any two BIN files byte by byte. Identification and calibration boundaries depend on the firmware format. Examples of recognised families include the following.

| Family | Examples |
|---|---|
| Bosch EDC15, EDC16, EDC17 | EDC15P+, EDC16C31, EDC16CP34, EDC17C46, EDC17C50, EDC17C74, EDC17CP20, EDC17CP46 |
| Bosch ME7, MED17, MEV17 | ME7.1.1, MED17.1, MED17.2, MED17.5, MED17.7.5, MED17.9.8, MEV17.4 |
| Bosch MD1, MG1 | MD1CP002, MD1CP004, MD1CS001, MD1CS003, MG1CS003, MG1CS201, MG1UA008 |
| Siemens, Continental | MSV80, Simos 3, 12, 16, 18 |
| Delphi | DCM6.2, DCM7.1AP |
| Other ECUs | Marelli 4HV, Denso |
| Gearboxes | DQ200, DQ250, DL501, AL551, AL552, ZF 8HP |

Bin Compare can compare the raw bytes of encrypted containers such as `.frf`, `.sgo`, `.mmf` and `.pcm`. It cannot decrypt them or read the identifiers inside.

## Settings and privacy

- Comparisons and searches run locally. Bin Compare opens firmware files for reading only. It does not upload files, edit firmware or correct checksums.
- On first launch, the interface uses Russian on Russian-language Windows systems and English elsewhere. **Settings** lets you change the language and switch between light and dark themes.
- Bin Compare stores settings and the paths of the last 30 file pairs in `%APPDATA%\CompareBIN`. It tries to reopen the last pair on startup.
- The executable is unsigned, so Windows SmartScreen may show a warning. Run `Get-FileHash .\BinCompare.exe -Algorithm SHA256` in PowerShell and compare the result with the [published checksum](download/BinCompare.exe.sha256).

![Bin Compare in the light theme](screenshots/light.png)

## Feedback

[Open an issue](https://github.com/buban199/BIN-tuning-Compare/issues) or contact TorqueXpert on [Telegram](https://t.me/chip_esp). Only share firmware you have permission to distribute.

---

[Bin Compare by TorqueXpert](https://torquexpertsd.com/) · [Third-party licences](THIRD_PARTY_LICENSES.txt)

This repository distributes the Windows executable and documentation. The application source code is private. ECU and manufacturer names belong to their respective owners and are used to describe compatibility.
