# MacSleepControl

This procedure creates two desktop shortcuts that enable or disable macOS sleep without requiring a password and automatically close Terminal after execution.

## 1. Create the desktop shortcuts

Open Terminal and run:

```bash
nano ~/Desktop/TurnOffSleep.command
```

Paste the following:

```bash
#!/bin/zsh

sudo -n /usr/bin/pmset -a disablesleep 1
```

Save with `Ctrl+O`, Enter, then exit with `Ctrl+X`.

Create the second shortcut:

```bash
nano ~/Desktop/TurnOnSleep.command
```

Paste the following:

```bash
#!/bin/zsh

sudo -n /usr/bin/pmset -a disablesleep 0
```

Save and exit.

Make both shortcuts executable:

```bash
chmod +x ~/Desktop/TurnOffSleep.command
chmod +x ~/Desktop/TurnOnSleep.command
```

## 2. Configure passwordless sudo

Find your current macOS username:

```bash
whoami
```

Create a custom sudoers configuration:

```bash
sudo visudo -f /etc/sudoers.d/shortcuts
```

Press `i` to enter editing mode and insert:

```text
USERNAME ALL=(root) NOPASSWD: /usr/bin/pmset -a disablesleep 1
USERNAME ALL=(root) NOPASSWD: /usr/bin/pmset -a disablesleep 0
```

**Remember to replace `USERNAME` with your actual macOS username.**

Press `Esc`, type `:wq` and press Enter to save and exit.

Validate the configuration:

```bash
sudo visudo -c
```

This configuration allows passwordless execution of these two specific commands only.

## 3. Configure Terminal to close automatically

Open Terminal and navigate to:

**Settings → Profiles → Default profile → Shell**

Under **When the shell exits**, select:

**Close if the shell exited cleanly**

This automatically closes the shortcut’s Terminal window after successful execution, while keeping the window open if an error occurs. The setting applies to all Terminal windows using that profile.

## 4. Verify the sleep status

At any time, run:

```bash
pmset -g | grep -i disablesleep
```

| Value | Meaning |
|--------|--------|
| `0` | Sleep enabled |
| `1` | Sleep disabled |

## 5. Add custom icons

| Keep the Mac awake | Restore normal sleep |
| --- | --- |
| <img src="TurnOffSleep.png" alt="TurnOffSleep icon" width="112"> | <img src="TurnOnSleep.png" alt="TurnOnSleep icon" width="112"> |
| [Download TurnOffSleep.png](TurnOffSleep.png) | [Download TurnOnSleep.png](TurnOnSleep.png) |

1. Open the PNG for the shortcut in Preview.
2. Press **⌘A**, then **⌘C** to copy the entire image.
3. Select the matching `.command` file on your desktop and press **⌘I** to open **Get Info**.
4. Click the small icon at the top left of the Get Info window, then press **⌘V**.
5. Repeat for the other shortcut.

To restore the original icon, select the small icon in Get Info and press **Delete**. Finder accepts the PNG directly.

## Troubleshooting

- If you see `sudo: a password is required`, check that both sudoers rules use the exact username returned by `whoami` and match the commands in the scripts. Run `sudo visudo -c` again after editing.
- If Finder reports that the file cannot be executed, verify it ends in `.command` and repeat the `chmod +x` commands.
- If Terminal stays open, check the **Shell** setting for the profile in use. With **Close if the shell exited cleanly**, an unsuccessful command leaves the window open so you can read the error.

Double-click **TurnOffSleep.command** to keep the Mac awake and **TurnOnSleep.command** to restore normal sleep. The setting persists across reboots.
