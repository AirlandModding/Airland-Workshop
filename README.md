<p align="center">
  <a href="https://airlandmodding.com"><img src="airland-a3.webp" width="228" alt="Airland A3 emblem"></a>
</p>

<h1 align="center">Airland Modding Workshop</h1>

<p align="center">
  <strong>Wonsan Harbour for Wargame: AirLand Battle</strong><br>
  <a href="https://github.com/AirlandModding/Airland-Workshop/releases/tag/v1.0.1">Download v1.0.1 for Windows x64</a> · <a href="https://airlandmodding.com">Airland Modding</a>
</p>

> **Before you install** — [Read the Workshop licence and disclaimer](https://github.com/AirlandModding/Airland-Workshop/blob/v1.0.1/LICENSE.txt). Workshop is free for personal, non-commercial use. Please share the official download link. Rehosting requires prior written permission.
>
> Wonsan Harbour Build 53 adds one map and replaces seven shared AirLand Battle archives. Back up your game files, saves and profiles independently before installing. Installation and recovery can fail. Playing may affect career statistics. Workshop is supplied as is, subject to your statutory rights. Third-party licences apply separately.

Airland Modding Workshop is a community map installer for **Wargame: AirLand Battle**. Our first release brings **Wonsan Harbour** to Skirmish, with a harbour minimap and seven bridges to fight over.

Workshop builds Wonsan on your PC using files from your own AirLand Battle and Red Dragon installations. **There’s no separate map download.** Install it once, close Workshop and play through Steam as usual. The map stays installed until you remove it.

| First release | Wonsan Harbour · Build 53 |
|---|---|
| In the map list | **wonsan0:36** · 0:36 is the catalogue number |
| Map code | `W53-D9A9A9FD-F50BF524` |
| Download | Windows x64 · 21.51 MB |

## Before you start

- Install **Wargame: AirLand Battle** and **Wargame: Red Dragon** through Steam. Wonsan is based on a Red Dragon map. Workshop reads that installation and leaves it unchanged.
- You’ll need 64-bit Windows, Microsoft Edge WebView2 Runtime and compatible original game files. This release supports AirLand Battle Steam build **4179611**.
- Allow **6.43 GB** of free space if everything is on one drive. Workshop shows the space required on each drive.
- Let Steam finish any updates and close both games. If an earlier Workshop version installed Wonsan, use that version to uninstall it first.

## Install Wonsan

1. Open the [v1.0.1 release](https://github.com/AirlandModding/Airland-Workshop/releases/tag/v1.0.1). Under **Assets**, download the Windows x64 ZIP. You can [check the download](#check-the-download) before extracting it.
2. Extract the entire ZIP to a folder outside both games. Keep **WonsanBuilder** beside **AirlandModdingWorkshop.exe** and open the executable.
3. Check that both games show **Located**. If either is missing, open **Game folders** and choose **Browse**.
4. Select **Prepare map**. If Workshop already has a prepared copy, select **Verify map** instead.
5. Choose **Review files**. Workshop lists one new map and seven AirLand archive replacements. Check the paths and select **Read licence and disclaimer**. A copy of the terms is also in `LICENSE.txt` in the extracted folder.
6. If you agree, choose **Back to review**. Tick the licence and file-change boxes separately, then select **Install map**. **Decline and cancel** leaves both games unchanged.
7. When you see **Map installed**, close Workshop. Start AirLand Battle normally, open **Skirmish** and choose **wonsan0:36**.

The **Field guide** in Workshop shows each step.

## Backups and removal

Workshop saves the seven original archives before replacing them. These copies do not include your saves or profiles. You can uninstall or recover without accepting the licence. **Keep the extracted installer, its backups and its installation record** while Wonsan is installed. You can see the recovery locations under **Game folders**.

To uninstall, close AirLand Battle and reopen the same Workshop version. Select **Uninstall → Check files**. Review the changes, tick the approval box and choose **Uninstall map**. Workshop removes its map and verifies the seven restored originals. The prepared map and local history stay on your PC.

Uninstall before switching Workshop versions or asking Steam to verify AirLand Battle’s game files.

### If installation is interrupted

- Reopen the same Workshop version before playing. Choose **Uninstall → Check files**, review the proposed repairs and confirm **Restore originals**.
- If Workshop cannot open, run **Restore originals.cmd** from the extracted folder. Check the paths before confirming.
- If Workshop reports unexpected changes or a missing backup, stop and keep the files in place. Check **Logging** before trying anything else.

## Check the download

To verify the ZIP’s SHA-256 checksum, download the matching `.zip.sha256` file from the same release. Keep both files in the same folder with their original names. Open PowerShell in that folder and run the following commands.

```powershell
$zip = 'airland-modding-workshop-v1.0.1--airland-workshop.wonsan-b53-win-x64.zip'
$expected = (Get-Content -LiteralPath "$zip.sha256" -Raw -ErrorAction Stop).Trim().Split(' ')[0]
$actual = (Get-FileHash -LiteralPath $zip -Algorithm SHA256 -ErrorAction Stop).Hash
$actual -eq $expected -and $actual -eq 'ee00d28ff8ca628ff58975536c0d44fd601aa852f1941c1b02bc35224e774b15'
```

**True** means the ZIP matches both the checksum file and the v1.0.1 digest above. If you see **False** or an error, leave the ZIP unopened, check the filenames and download both files again from the release.

## Known limitations

- Version 1.0.1 includes one map version. The optional map code helps players compare versions in a lobby. A match does not guarantee synchronised play. Multiplayer between two PCs and replay playback remain unverified.
- Water, lighting and building outlines can differ from Red Dragon. Single-player matches can affect career statistics.
- The installer is unsigned. A game update or another mod may change files that Workshop needs to verify.

If you report a problem, include the Workshop version, map build, last step and exact error message. For a crossing problem, include the bridge, unit and order. Remove personal details from screenshots or log excerpts before sharing them.

## Acknowledgements and copyright

Thank you to Eugen Systems for the Wargame series, to the players who helped test Wonsan, and to the contributors behind the third-party software listed in **Third-party notices.txt**.

[Airland Modding](https://airlandmodding.com) is an independent fan project. It is unaffiliated with and has no endorsement from Eugen Systems or the games’ publishers. The original games, trademarks and game content belong to their respective owners. The Workshop download contains no game archives. Third-party software remains subject to its own licences.
