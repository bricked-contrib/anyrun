# Power

Execute power commands.

## Usage

Simply search for the power command you want to run.

## Configuration

```ron
// <Anyrun config dir>/power.ron
Config (
  actions: [
    // Power off the device using `systemctl poweroff`.
    // Refer to `man systemctl` for more system commands.
    Action(
      title: "Power off",
      description: Some("Power off the device"),
      keywords: ["power off", "shut down", "turn off"],
      icon: Some("system-shutdown"),
      command: "systemctl",
      args: ["poweroff"],
    ),
    // Log out of a UWSM session using `uwsm stop`.
    // Refer to your compositor's documentation for how to log out.
    Action(
      title: "Log out",
      description: Some("Log out of this session"),
      keywords: ["log out"],
      icon: Some("system-log-out"),
      command: "uwsm",
      args: ["stop"],
    ),
    // Lock the screen using `hyprlock`.
    Action(
      title: "Lock screen",
      description: Some("Lock the screen"),
      keywords: ["lock screen"],
      icon: Some("system-lock-screen"),
      command: "hyprlock",
      args: [],
    ),
  ],
)
```
