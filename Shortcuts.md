# XDG Desktop Portal 

For those with an XDG Desktop Portal that [supports DynamicLaunchers](https://wiki.archlinux.org/title/XDG_Desktop_Portal#List_of_backends_and_interfaces), Lumoria is able to add shortcuts to specific launch entries of a prefix.

> [!NOTE]
> For those without DynamicLauncher support in their XDG Desktop Portal, you might have success installing and configuring `xdg-desktop-portal-gtk` or similar package. This mostly impacts desktop environemnts such as Hyprland, COSMIC, and Sway.

This process might look slightly different depending on which desktop environment you are using. Screenshots below are from KDE Plasma running on SteamOS.

1. Click on **Manage Prefix**.
2. Go to the **Shortcuts** tab.
3. Click the **App Launcher** icon on your desired prefix to create a shortcut.
4. Click **Accept** in dialog that pops up. 
    - **Note:** If the **Accept** button is not there, click on the dialog and hit enter. KDE is silly sometimes.
5. Shortcut will install to your **Application Launcher** or **Desktop** depending on your environments specific implementation. 
   - In KDE you can right click on an **Application Launcher** item and click **+ Add To Desktop** if you would like to have the shortcut on your desktop as well. 

<table align="center">
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/user-attachments/assets/c6c6f69c-887d-4573-94a2-4433817b6236">
        <img
          src="https://github.com/user-attachments/assets/c6c6f69c-887d-4573-94a2-4433817b6236"
          alt="Add Shortcut"
          width="280"
        />
      </a>
      <br />
      <sub><strong>Add Shortcut</strong></sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/user-attachments/assets/8d71e2c7-223e-4049-a2d2-a497fe79e6a9">
        <img
          src="https://github.com/user-attachments/assets/8d71e2c7-223e-4049-a2d2-a497fe79e6a9"
          alt="XDG Desktop Dynamic Launcher Permission Dialog"
          width="280"
        />
      </a>
      <br />
      <sub><strong>XDG Desktop Dynamic Launcher Permission Dialog</strong></sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/user-attachments/assets/b8401276-2f9b-4921-8f3e-bb1fb1269032">
        <img
          src="https://github.com/user-attachments/assets/b8401276-2f9b-4921-8f3e-bb1fb1269032"
          alt="Sample KDE Application Menu"
          width="280"
        />
      </a>
      <br />
      <sub><strong>Sample KDE Application Menu</strong></sub>
    </td>
  </tr>
</table>

# Steam 

Lumoria can add a **Non-Steam Game** shortcut inside of Steam. 

1. Click on **Manage Prefix**.
2. Go to the **Shortcuts** tab.
3. Click the **Steam Icon** icon on your desired prefix to add to steam.
   - **Flatpak:** The first time using this feature, you will be instructed through a process to grant Lumoria permission to modify your **Steam** files. 
      - In file dialog that appears you will need to enable **Show Hidden Files**. This can be different per XDG Desktop Portal, but generally:
        - **Right click** on a folder.
        - **Click Show Hidden Files**
      - Navigate to and select your Steam Installation path. The usual order of locations to check is:
        - /home/your-username/.local/share/Steam
        - /home/your-username/.var/app/com.valvesoftware.Steam/.local/share/Steam
