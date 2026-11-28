**⚠️ 🛑 ABSOLUTE DISCLAIMER & INTENDED USE ONLY 🛑 ⚠️**

***This extension was developed solely for my personal, internal use on a specific environment (Ubuntu 26.04 Desktop within a VM). It is experimental, unverified in any environment other than the stated one, and no guarantee of functionality, stability, or compatibility exists.***

*   **NO WARRANTY:** Use entirely at your own risk. I assume zero responsibility for data loss, system instability, unexpected behavior, or hardware interaction resulting from use.
*   **SUPPORT:** There is no support provided. Troubleshooting requires the user to possess advanced knowledge of GNOME Shell, PipeWire (`wpctl`), `Clutter`, and shell scripting.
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
  "description": "Adds clickable and scroll-controlled volume buttons (+/-) plus a live status label to the status area.",
  "shell-version": [ "46", "47", "48", "49", "50" ]
}
EOF
```

**Step 3: Create extension.js**
(The script handles primary volume changes, detailed level reading, and scroll wheel input using `wpctl` for PipeWire control.)
```bash
cat << 'EOF' > ~/.local/share/gnome-shell/extensions/volume-buttons@local/extension.js
import St from 'gi://St';
import Gio from 'gi://Gio';
import Clutter from 'gi://Clutter';
import * as Main from 'resource:///org/gnome/shell/ui/main.js';
import {Extension} from 'resource:///org/gnome/shell/extensions/extension.js';

const CMD_UP = ['wpctl', 'set-volume', '-l', '1.0', '@DEFAULT_AUDIO_SINK@', '5%+'];
const CMD_DOWN = ['wpctl', 'set-volume', '@DEFAULT_AUDIO_SINK@', '5%-'];

// Commands for finer adjustment (mouse wheel)
const CMD_UP_MICO = ['wpctl', 'set-volume', '-l', '1.0', '@DEFAULT_AUDIO_SINK@', '1%+'];
const CMD_DOWN_MICO = ['wpctl', 'set-volume', '@DEFAULT_AUDIO_SINK@', '1%-'];

export default class VolumeButtonsExtension extends Extension {
    _run(command) {
        try {
            const proc = Gio.Subprocess.new(command, Gio.SubprocessFlags.NONE);
            proc.wait_check_async(null, (_proc, res) => {
                try {
                    _proc.wait_check_finish(res);
                    this._updateLabel();
                } catch (_e) {
                    // Ignore transient command errors
                }
            });
        } catch (_e) {
            // Ignore spawn errors
        }
    }

    _updateLabel() {
        if (!this._volLabel)
            return;

        const proc = Gio.Subprocess.new(
            ['wpctl', 'get-volume', '@DEFAULT_AUDIO_SINK@'],
            Gio.SubprocessFlags.STDOUT_PIPE
        );

        proc.communicate_utf8_async(null, null, (_proc, res) => {
            try {
                const [, stdout] = _proc.communicate_utf8_finish(res);
                const match = stdout.match(/Volume:\s*([0-9.]+)/);
                if (!match || !this._volLabel)
                    return;

                const level = parseFloat(match[1]);
                const muted = stdout.includes('[MUTED]');
                this._volLabel.set_text(muted ? 'Mute' : `${Math.round(level * 100)}%`);
            } catch (_e) {
                // Ignore read errors
            }
        });
    }

    _attachScroll(widget) {
        widget.connect('scroll-event', (_actor, event) => {
            // Ignore emulated smooth events paired with discrete mouse wheel ticks
            if (event.is_pointer_emulated())
                return Clutter.EVENT_PROPAGATE;

            const direction = event.get_scroll_direction();

            if (direction === Clutter.ScrollDirection.UP) {
                this._run(CMD_UP_MICO);
                return Clutter.EVENT_STOP;
            }
            if (direction === Clutter.ScrollDirection.DOWN) {
                this._run(CMD_DOWN_MICO);
                return Clutter.EVENT_STOP;
            }
            if (direction === Clutter.ScrollDirection.SMOOTH) {
                const [, dy] = event.get_scroll_delta();
                if (dy < 0) { // Scrolling up on the mouse wheel moves volume up
                    this._run(CMD_UP_MICO);
                    return Clutter.EVENT_STOP;
                }
                if (dy > 0) { // Scrolling down moves volume down
                    this._run(CMD_DOWN_MICO);
                    return Clutter.EVENT_STOP;
                }
            }
            return Clutter.EVENT_PROPAGATE;
        });
    }

    _createButton(iconName, label, clickCommand) {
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
            this._run(clickCommand);
        });

        this._attachScroll(btn);
        return btn;
    }

    enable() {
        // Main buttons use 5% step increase/decrease
        this._upBtn = this._createButton('list-add-symbolic', 'Volume Up (5%)', CMD_UP);
        this._downBtn = this._createButton('list-remove-symbolic', 'Volume Down (5%)', CMD_DOWN);

        // Status label displays current volume level and Mute status
        this._volLabel = new St.Label({
            text: '--%',
            y_align: Clutter.ActorAlign.CENTER,
            style: 'padding: 0 4px; font-weight: bold;',
            reactive: true,
        });
        this._attachScroll(this._volLabel); // Apply scroll logic to the label itself

        // Insert in reverse order at index 0 so they appear as: [ + ] [ % ] [ - ]
        Main.panel._rightBox.insert_child_at_index(this._upBtn, 0);
        Main.panel._rightBox.insert_child_at_index(this._volLabel, 0);
        Main.panel._rightBox.insert_child_at_index(this._downBtn, 0);

        // Initial volume reading
        this._updateLabel();
    }

    disable() {
        this._upBtn?.destroy();
        this._upBtn = null;
        this._volLabel?.destroy();
        this._volLabel = null;
        this._downBtn?.destroy();
        this._downBtn = null;
    }
}
EOF
```

**✅ Activation Steps:**

1.  **Logout/Relogin:** Must log out and log back in (essential on Wayland for GNOME Shell to detect the new extension folder).
2.  Open the terminal and enable it:
    ```bash
    gnome-extensions enable volume-buttons@local
    ```
