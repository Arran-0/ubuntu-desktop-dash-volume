**⚠️ 🛑 ABSOLUTE DISCLAIMER & INTENDED USE ONLY 🛑 ⚠️**

***This extension was developed solely for my personal, internal use on a specific environment (Ubuntu 26.04 Desktop within a VM). It is experimental, unverified in any environment other than the stated one, and no guarantee of functionality, stability, or compatibility exists.***

*   **NO WARRANTY:** Use entirely at your own risk. I assume zero responsibility for data loss, system instability, unexpected behavior, or hardware interaction resulting from use.
*   **SUPPORT:** There is no support provided. Troubleshooting requires the user to possess advanced knowledge of GNOME Shell, PipeWire (`wpctl`), and shell scripting.
*   **DISTRIBUTION NOTE:** The code was made public only for ease of sharing/distribution; it does not imply any endorsement, tested compatibility, or readiness for general use.

---

### 🛠️ Installation Guide (Ubuntu 26.04 / GNOME 50+)

**Prerequisites:** Access to the terminal (Ctrl + Alt + T) and a system running Ubuntu 26.04 with GNOME Shell 50+.

**Step 1: Create the Extension Directory**
```bash
mkdir -p ~/.local/share/gnome-shell/extensions/volume-buttons@local
```

**Step 2: Create metadata.json**
(Registers the extension for Ubuntu 26.04 / GNOME 50)
```bash
cat << 'EOF' > ~/.local/share/gnome-shell/extensions/volume-buttons@local/metadata.json
{
  "uuid": "volume-buttons@local",
  "name": "Panel Volume Plus Minus",
  "description": "Adds clickable + and - volume buttons to the status area",
  "shell-version": [ "46", "47", "48", "49", "50" ]
}
EOF
```

**Step 3: Create extension.js**
(The script that places the buttons and connects them using `wpctl` for PipeWire control.)
```bash
cat << 'EOF' > ~/.local/share/gnome-shell/extensions/volume-buttons@local/extension.js
import St from 'gi://St';
import Gio from 'gi://Gio';
import * as Main from 'resource:///org/gnome/shell/ui/main.js';
import {Extension} from 'resource:///org/gnome/shell/extensions/extension.js';

export default class VolumeButtonsExtension extends Extension {
    _createButton(iconName, label, command) {
        const btn = new St.Button({
            style_class: 'panel-button',
            reactive: true,
            can_focus: true,
            track_hover: true,
            accessible_name: label,
        });

        btn.set_child(new St.Icon({
            icon_name: iconName,
            style_class: 'system-status-icon',
        }));

        btn.connect('clicked', () => {
            Gio.Subprocess.new(command, Gio.SubprocessFlags.NONE);
        });

        return btn;
    }

    enable() {
        this._upBtn = this._createButton(
            'list-add-symbolic',
            'Volume Up',
            ['wpctl', 'set-volume', '-l', '1.0', '@DEFAULT_AUDIO_SINK@', '5%+']
        );

        this._downBtn = this._createButton(
            'list-remove-symbolic',
            'Volume Down',
            ['wpctl', 'set-volume', '@DEFAULT_AUDIO_SINK@', '5%-']
        );

        // Insert directly into the right-hand status area box
        Main.panel._rightBox.insert_child_at_index(this._downBtn, 0);
        Main.panel._rightBox.insert_child_at_index(this._upBtn, 0);
    }

    disable() {
        this._upBtn?.destroy();
        this._upBtn = null;
        this._downBtn?.destroy();
        this._downBtn = null;
    }
}
EOF
```

**Activation Steps:**

1.  **Logout/Relogin:** Must log out and log back in (essential on Wayland for GNOME Shell to detect the new extension folder).
2.  Open the terminal and enable it:
    ```bash
    gnome-extensions enable volume-buttons@local
    ```
