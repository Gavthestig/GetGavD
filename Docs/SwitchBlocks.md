# Switch Blocks

Switch Blocks adds 48 paintable switches styled after Scrap Mechanic’s building materials. Each switch takes up one block space. Place it flush with the surrounding blocks to line up the texture. Press **E** to toggle it and use the **Connect Tool** to wire it.

This build targets **Scrap Mechanic 1.0.7a, build 903, on Windows**. The ZIP includes both the Creative mod and the adapter for the stock Challenge Builder and Challenge Mode.

## Download

Open the [Switch Blocks v2 release](https://github.com/Gavthestig/GetGavD/releases/tag/switch-blocks-v2), download **Switch-Blocks-v2.zip** from **Assets**, and extract it.

## Install for Challenge Mode

1. Exit Scrap Mechanic completely.
2. In Steam, right-click **Scrap Mechanic** and select **Manage → Browse local files**. Copy the folder path from File Explorer’s address bar.
3. Open the extracted **Switch Blocks → Challenge** folder. Click the File Explorer address bar, type `powershell`, and press **Enter**.
4. Run the command below. Replace the quoted game path with the folder you copied if Steam is installed elsewhere.

   ```powershell
   .\Install-SwitchBlocksChallenge.ps1 -GameDirectory "C:\Program Files (x86)\Steam\steamapps\common\Scrap Mechanic"
   ```

5. Start the game and open **Play → Challenge → Challenge Builder**. In a level, press **I**, choose **All** or **Interactive**, and search for **switch**. Drag a switch onto your hotbar.

The first game launch after setup rebuilds the game’s data cache. Everyone playing a challenge that uses the switches needs to run the adapter on their own PC. To let players paint during a challenge, enable the **Paint Tool** in the challenge settings.

## Install for Creative

1. Exit Scrap Mechanic. Open `%APPDATA%\Axolot Games\Scrap Mechanic\User` in File Explorer.
2. Open your `User_...` folder, then open or create its `Mods` folder.
3. Copy the extracted **Switch Blocks** folder into **Mods**. Keep `description.json` directly inside the copied folder.
4. Launch the game, enable **Switch Blocks** in your Creative world’s **Mods** menu, and search for **switch** in the inventory.

## Update or remove the Challenge adapter

Exit the game and run this from the **Challenge** folder. Use the same Steam game path as when installing.

```powershell
.\Install-SwitchBlocksChallenge.ps1 -GameDirectory "C:\Program Files (x86)\Steam\steamapps\common\Scrap Mechanic" -Uninstall
```

To update, extract the new ZIP and run its installer after uninstalling the old adapter. If Steam or another mod has changed a patched file, the uninstaller reports the conflict and keeps its backups in `ChallengeData\SwitchBlocks\Originals`. Keep those backups and note the reported file when asking for help.

## Testing status

The switch variants and their icons were seen in the stock Challenge Builder backpack on build 903. The adapter’s install and uninstall were checked against a test copy of the game files. Painting during Challenge play and multiplayer have yet to be re-tested on this build.
