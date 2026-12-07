# power-profiles-daemon-biglinux

BigLinux's build of [power-profiles-daemon](https://gitlab.freedesktop.org/upower/power-profiles-daemon),
the service behind the power profile switch of GNOME, KDE Plasma and other
desktops, plus the brightness restore BigLinux machines need. It replaces the
`power-profiles-daemon` package.

## The daemon

The daemon is built from [biglinux/power-profiles-daemon](https://github.com/biglinux/power-profiles-daemon),
a fork of the upstream main branch with these changes:

- Every machine offers the power-saver, balanced and performance profiles,
  virtual machines included.
- Where a cpufreq governor picks the CPU frequency (Intel P-State in passive
  mode, `acpi-cpufreq`, AMD P-State in passive or guided mode), the
  performance profile selects the `performance` governor and the other
  profiles `schedutil`; in passive mode with HWP, power-saver also caps the CPU
  at 60 % of its top frequency.
- `BatteryAware` in the settings file sets whether the balanced profile leans
  toward power saving on battery when the user never chose.

`PKGBUILD` pins the fork's commit; updating the daemon means moving that pin.

`usr/lib/power-profiles-daemon.conf.d/50-biglinux.conf` turns `BatteryAware`
off: on battery, balanced keeps the same responsiveness as on AC, and the
power-saver profile is the way to save more. It also stops the actions that
follow the power source, such as amdgpu panel power saving, which then sets no
level. To change it, put a drop-in of the same name in
`/etc/power-profiles-daemon.conf.d/`, or run
`powerprofilesctl configure-battery-aware --enable`; installing the package
forgets an enable saved before, since the stock daemon saved its own default
the same way.

## Backlight restore

`biglinux-backlight-save.service` saves each backlight's level at shutdown in
`/etc/bigbacklight/`, and `biglinux-backlight-restore.service` applies it at
boot, three times a second apart, for drivers that register their backlight
late. A level below 1 % of the maximum comes back at 1 %, as systemd-backlight
does.

The session and the login screen run `sudo biglinux-backlight-restore` again
once the display is up, which some laptops need (amdgpu panels that set their
own level after boot); `etc/sudoers.d/biglinux-backlight-restore` lets them run
it without a password. The script takes no arguments and only applies the
levels root saved.

## Upgrading from the scripts version

Versions before 26.12 ran the stock daemon from their own unit, switched the
governor with a script and used the daemon's fake driver where fewer than three
profiles existed. Upgrading stops and disables those units, removes the
script's state files, unmasks `power-profiles-daemon.service` and enables it.
