# zenbook-fan-coolercontrol

<img src="assets/banner.png" alt="zenbook-fan-coolercontrol">

> [!TIP]
> **There's a newer, simpler solution: [zenbook-fan](https://github.com/SailorMaya/zenbook-fan).** It installs with one command and needs no CoolerControl, plugin or asus-fan-control-ec. It drives the fan itself, with the same curve. This repo stays up for anyone who prefers the CoolerControl setup.

A working fan curve for the **ASUS ZenBook UX533FN** (i5-8265U, MX150) on Linux, using [CoolerControl](https://gitlab.com/coolercontrol/coolercontrol) and [asus-fan-control-ec](https://github.com/Keyitdev/asus-fan-control-ec).

## Backstory
My Asus laptop just fries itself to death if I have the nvidia card enabled. I used to work around this by disabling the nvidia card in the kernel but it comes with its own problems. I ended up finding some projects that could interface with the fans and made a custom plugin for cooler control along with a fan curve. I did all of this myself I just had Claude make the repo to explain it. I might update this repo or make a new one if I can find a better solution with Claude, but for now this works fine.

## The problem
Linux's `asus` hwmon driver (from `asus_wmi` / `asus_nb_wmi`) only gives this laptop's fan:

- `fan1_input`: the fan speed, read-only
- `pwm1_enable`: the mode switch

There is no `pwm1`, so tools that control fans through hwmon (CoolerControl on its own, fancontrol) can see the fan but have nothing to set a speed with.

## How it works

```
CPU temperature (coretemp)
        │
        ▼
CoolerControl  ── fan curve profile + smoothing function
        │  gives a duty, 0–100 %
        ▼
custom-device plugin  ── runs shell commands as root
        │  set_duty: asus-fan-control-ec setp {duty}
        ▼
asus-fan-control-ec  ── writes the fan duty straight into the embedded controller (EC)
        │
        ▼
      the fan
```

- **asus-fan-control-ec** talks to the laptop's embedded controller directly, through its own I/O ports, bypassing the ASUS driver. That way it can set a real fan duty:
  - `setp 40` sets 40 %
  - `set -1` hands the fan back to the EC's own control
  - `fan-info` prints each fan's duty and RPM
- **[cc-plugin-custom-device](https://gitlab.com/coolercontrol/cc-plugin-custom-device)** is a CoolerControl plugin that turns shell commands into a CoolerControl device. Here it makes one fan channel:
  - `set_duty`: `asus-fan-control-ec setp {duty}`
  - `get_duty`: reads `PWM duty` for fan1 from `asus-fan-control-ec fan-info`
  - `get_rpm`: reads `Fan speed reg` for fan1 from the same output
  - `reset`: `asus-fan-control-ec set -1`, so the EC takes over again when CoolerControl lets go
- **CoolerControl** treats that channel like any other fan and drives it with a graph profile on the CPU temperature. It applies the profile at boot, so there's nothing to start by hand.

The plugin must run **privileged** (as root), because writing to the EC needs root.

## Install

> [!WARNING]
> asus-fan-control-ec writes to the embedded controller directly. The UX533FN works here, but it isn't on [its tested devices list](https://github.com/Keyitdev/asus-fan-control-ec#tested-devices). **Do step 2's compatibility check before anything else**, and stop if it doesn't say `VALIDATED`.

1. **CoolerControl** (in the Arch / CachyOS repos; see [its docs](https://docs.coolercontrol.org) for other distros):

   ```sh
   sudo pacman -S coolercontrol
   sudo systemctl enable --now coolercontrold
   ```

2. **asus-fan-control-ec** (on Arch from the AUR, or build it from [source](https://github.com/Keyitdev/asus-fan-control-ec#build)):

   ```sh
   paru -S asus-fan-control-ec-git
   sudo asus-fan-control-ec fan-info
   ```

   The last line of `fan-info` must read `Result: VALIDATED against the MMIO aperture.` If it does, try the fan by hand:

   ```sh
   sudo asus-fan-control-ec setp 50    # the fan should spin up within a few seconds
   sudo asus-fan-control-ec set -1     # back to the EC's control
   ```

   If `fan-info` can't read the telemetry, boot with `iomem=relaxed` (see [its requirements](https://github.com/Keyitdev/asus-fan-control-ec#requirements)).

   Don't enable `asus-fan-control-ec.service`. That's the tool's own curve daemon, and it would fight CoolerControl over the fan. (It's the [alternative](#alternative-without-coolercontrol) below.)

3. **The custom-device plugin:**

   ```sh
   curl -fsSL https://gitlab.com/coolercontrol/cc-plugin-custom-device/-/raw/main/install.sh | sh
   ```

   In `/etc/coolercontrol/plugins/custom-device/manifest.toml`, set:

   ```toml
   privileged = true
   ```

   Then restart CoolerControl:

   ```sh
   sudo systemctl restart coolercontrold
   ```

4. **The fan channel:** in CoolerControl, go to *Settings → Plugins → custom-device* and open its settings. Add a device with one fan channel and the commands from [`custom-device-config.json`](custom-device-config.json). Or, with CoolerControl stopped, copy the file to `/etc/coolercontrol/plugins/custom-device/config.json` and start it again.

   The commands read **fan1** from `fan-info`, which is what works on the UX533FN here. `fan-info` numbers fans from `fan0`, so on another model, check its output and change `/^fan1:/` if needed. `setp` sets every fan unless you add `--fan N`.

5. **The fan curve:** in CoolerControl, make a *Standard* function and a *Graph* profile on the CPU package temperature (*Intel Core … → temp1*), then apply the profile to the new fan channel. Keep *Apply settings on boot* on. The values that work well here are below, and in [`coolercontrol-profile.toml`](coolercontrol-profile.toml).

6. **Check:** run something CPU-heavy. CoolerControl should show the channel's duty and RPM going up, and you should hear the fan.

## The fan curve used here

| CPU °C | ≤ 50 | 55.7 | 64.3 | 69.9 | 80 | 90 | 95 | 100 |
|---|---|---|---|---|---|---|---|---|
| fan % | 0 | 10 | 30 | 52 | 80 | 92 | 96 | 100 |

It uses a *Standard* function that keeps the fan from hunting up and down:

- **Minimum duty change: 15 %.** The duty only changes when the new value differs by at least 15 %.
- **Slowing down is delayed.** The temperature must drop by 6 °C (*deviance*) and stay there for 30 s (*response delay*). Speeding up isn't delayed (*only downward*).
- **Extremes are exempt.** The 15 % rule is skipped at 0 % and 100 % (*bypass minimum at extremes*), so the fan can still turn fully off or go to full speed.

## Alternative without CoolerControl (Claude suggestion)

asus-fan-control-ec has its own curve daemon. It's simpler, but you can't see or change the curve in a UI.

1. Put a curve in `/etc/asus-fan-curve.conf`, like [`asus-fan-curve.conf`](asus-fan-curve.conf) (`percent,temperature` per line).
2. Check the path in the service: the AUR package installs the binary to `/usr/bin`, while the unit may point to `/usr/local/bin`. Fix it if needed:

   ```sh
   sudo systemctl edit asus-fan-control-ec
   ```

   ```ini
   [Service]
   ExecStart=
   ExecStart=/usr/bin/asus-fan-control-ec curve --silent
   ExecStopPost=
   ExecStopPost=-/usr/bin/asus-fan-control-ec set -1
   ```

3. `sudo systemctl enable --now asus-fan-control-ec`

Use either this or CoolerControl, not both.

## Files

| File | What it is |
|---|---|
| `custom-device-config.json` | the plugin's `config.json`: the shell commands for the fan channel |
| `coolercontrol-profile.toml` | the function and profile above, in CoolerControl's config format, for reference (set them up in the UI) |
| `asus-fan-curve.conf` | a curve for the alternative without CoolerControl |

## Notes

- The commands run once per CoolerControl poll (every second by default). Each run is a short `asus-fan-control-ec` call, which is fine here, but it's more overhead than a native driver.
- Other ASUS laptops without a `pwm1` may work the same way, but only if `fan-info` validates on them.

## Credits

- [asus-fan-control-ec](https://github.com/Keyitdev/asus-fan-control-ec) by Keyitdev (GPL-3.0) does the actual fan control.
- [CoolerControl](https://gitlab.com/coolercontrol/coolercontrol) and its [custom-device plugin](https://gitlab.com/coolercontrol/cc-plugin-custom-device) (GPL-3.0).

Set up by [SailorMaya](https://github.com/SailorMaya), documented together with [Claude](https://claude.com/claude-code) (Anthropic).

## License

[MIT](LICENSE) for the files in this repo. The tools above keep their own licenses.
