> This guide is a WIP. <3 - ry

**Lumoria** and **Final Fantasy XI** generally work great on **SteamOS**! However, there are a few tweaks that you will need to make if you would like to run the game in **Gaming Mode**.

1. Switch to **Desktop Mode**.
2. Open **Discovery** and search for **Lumoria**. Install.
3. Create a new prefix in **Lumoria**.
   - **Important:** For now it is recommended to install to the default sandboxed directories. Steam Deck hardware has a hard time managing the XDG Desktop Files Portal for a lot of little files, which XI has a lot of. Investigating solutions still.
4. Configure [gamepad support](https://github.com/Windower/Lumoria/wiki/Gamepad-Configuration).
5. Run **PlayOnline Viewer** and **perform the version update**.
   - **Important:** It is generally recommended that you update **PlayOnline**, **Final Fantasy XI**, and can make it to the **character selection screen** before launching the game with **Windower**. Sometimes **PlayOnline** does silly things, even on Windows!
6. Launch and configure **Windower** with the addons and plugins you would like. Close.
7. Follow the guide on [Shortcuts](https://github.com/Windower/Lumoria/wiki/Shortcuts) to add either **Windower** or the **Windower Default Profile**. The **Default** profile will skip past **Windower** and launch directly into **PlayOnline Viewer**.
    - **Important:** While you can run **Lumoria** from **Gaming Mode** to configure prefixes, **it is not recommended** to launch the game from the **Lumoria** user interface while in **Gaming Mode**. Steam does some really weird things that cause double input. Skipping **Lumoria's** user interface at launch time resolves this issue.
8. Open **Steam**.
9. Click **Add a Game** in the bottom left of the window, then **Add a Non-Steam Game...**.
10. Scroll the list until you find entries related to **Lumoria** and choose the ones you would like to use.

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img
        src="https://github.com/user-attachments/assets/fa120e1a-e354-4d71-8b02-5914930fd1f1"
        alt="Add Non-Steam Game"
        width="420"
      />
      <br />
      <sub><strong>Add Non-Steam Game</strong></sub>
    </td>
  </tr>
</table>

11. Switch back to **Gaming Mode** and navigate to **Library** > **Non-Steam Games**. The **shortcuts** should be listed here.
12. For each of the **shortcuts** you added, go into its **details screen**, select the **cog** on the right, then go to **Properties** in the dialog that appears.
13. Go to **Controller** and **Disable Steam Input**.

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img
        src="https://github.com/user-attachments/assets/d3e22d3d-29a8-4ebe-bc80-ae346b48b509"
        alt="Game Mode Screen"
        width="420"
      />
      <br />
      <sub><strong>Game Mode Screen</strong></sub>
    </td>
    <td align="center" width="50%">
      <img
        src="https://github.com/user-attachments/assets/566c1f4a-f558-4940-85e3-65e56f81e6e4"
        alt="Controller Settings"
        width="420"
      />
      <br />
      <sub><strong>Controller Settings</strong></sub>
    </td>
  </tr>
</table>

14. At this time, you can also go to **Shortcut** and rename it from the very long systematically generated name.
15. If you use [Decky](https://decky.xyz/) and the [SteamGridDB](https://www.steamgriddb.com/) plugin, you can modify the artwork to match **Final Fantasy XI**.


todo:
- instructions on pinning wine versions for gaming mode.