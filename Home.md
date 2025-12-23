# Usage Guide - Nightbot SR Plugin for OBS

This plugin integrates the Nightbot **Song Request (AutoDJ)** system directly into OBS Studio, allowing you to control music, manage the queue, and display what's playing without leaving the OBS interface.

## Images
1. Dock:  
![Screenshot_24](https://github.com/user-attachments/assets/e817f61a-0c7e-4c77-a74a-6e4fd51facb6)

1. Song Request dialog:  
![Screenshot_25](https://github.com/user-attachments/assets/bfb1028e-2c25-4425-a91e-708ddbf52b3b)

1. Settings:  
![Screenshot_26](https://github.com/user-attachments/assets/5b17f765-5c76-41c2-82e2-01ce170dc785)

---

## Installation

1. Go to the **[Releases](../../releases)** tab of this repository.
2. Download the appropriate installer for your operating system:
   - **Windows:** `*-windows-x64-setup.exe`
   - **macOS:** `*-macos-universal.pkg`
   - **Linux (Ubuntu):** `*-ubuntu-*-x86_64.deb`
3. Run the installer and follow the instructions.
4. Open (or restart) OBS Studio.

---

## Initial Configuration

### 1. Open the Dock
After installing, the plugin adds a new "Dock" (Panel) to OBS.
- Go to the top menu: **Docks** > **Nightbot SR**.
- A new window will appear. You can drag and pin it anywhere in the OBS interface.

### 2. Authentication
To let the plugin control your Nightbot, you need to connect your account:
1. In the Nightbot SR dock, click the **Settings** button (gear icon ⚙️) or go to **Tools** > **Nightbot SR Settings**.
2. Click the **Connect** button.
3. A page will open in your default browser. Log in with your Nightbot account and authorize the application.
4. After confirmation, the plugin will be connected.

### Important Requirement (Audio)
The plugin acts as a **remote control**. The audio does **not** come from within the plugin; it comes from the Nightbot AutoDJ page in your browser.

1. **Keep the Nightbot AutoDJ page open** in your browser.
2. In OBS, ensure you have an **Audio Output Capture** (or Application Audio Capture) source configured to capture sound from your browser/desktop so the stream can hear the music.

---

## Dock Features

The interface is designed to be simple and direct:

### Playback Controls
- ▶️ **Play/Pause:** Starts or pauses music playback on Nightbot.
- ⏭️ **Skip:** Skips the current song.
- 🔊 **Volume:** Slider to control the Nightbot player volume.
- 🔄 **Refresh:** Manually updates the queue list.

### Request Management (Song Requests)
- ✅/❌ **Toggle SR:** The small button next to the volume enables or disables receiving new song requests from viewers.
- 📂 **Add Song:** Opens a window for you to request a song directly (via YouTube URL or search term).

### Queue List
The table shows upcoming songs.
- **Promote (Up Arrow):** Moves the selected song to be the next one to play.
- **Delete (Trash Can):** Removes the song from the queue.

---

## Displaying "Now Playing" on Stream

The plugin can automatically update a text source in OBS with the current song name.

1. Create a **Text (GDI+)** source (or FreeType 2 on Linux/Mac) in your scene. Name it, for example: `CurrentSong`.
2. Go to **Nightbot SR Settings** (Tools > Nightbot SR Settings).
3. In **Text Source**, select `CurrentSong` from the list.
4. (Optional) Customize the **Text Format**.
   - Available variables:
     - `{music}`: Song title.
     - `{artist}`: Artist/Channel name.
     - `{user}`: Name of the requester.
     - `{time}`: Song duration.
   - *Example:* `🎵 {music} - Requested by: {user}`

### Save to File
If you prefer using a text file (for use in other programs or external widgets):
1. In settings, check **Save 'Now Playing' to file**.
2. Choose the location and name of the `.txt` file.

---

## Hotkeys

You can control Nightbot even with OBS minimized or while gaming using global hotkeys.

1. Go to OBS **Settings** > **Hotkeys**.
2. Search for "Nightbot".
3. Set keys for:
   - `Nightbot SR: Resume Song`
   - `Nightbot SR: Pause Song`
   - `Nightbot SR: Skip Song`

---

## Common Troubleshooting

**Music is playing in the plugin (timer is running), but no sound.**
- Check if the Nightbot AutoDJ page is open in the browser. The plugin only controls that page.
- Check if the browser is not muted in the Windows volume mixer.

**Play/Pause button doesn't work.**
- Ensure you are authenticated.
- Try clicking the "Refresh" button.

**Authentication Error / Token Expired.**
- Go to plugin settings and click **Disconnect**, then connect again to generate a new token.
