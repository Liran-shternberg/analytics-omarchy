# Analytics

CPU and RAM usage for the [Omarchy](https://omarchy.org) Quattro bar.

![Preview](preview.png)

Two readings sit side by side in the bar: CPU usage as a percentage and RAM
usage in GB. Each value is tinted by load, either following the active theme or
using a green → yellow → red ramp. The whole widget is one click target that
opens [btop](https://github.com/aristocratos/btop).

![Demo](Analytics-omarchy-demo.GIF)

## Install

Requires Omarchy Quattro (the `omarchy plugin` command and the Quattro shell).

```bash
omarchy plugin add https://github.com/Liran-shternberg/analytics-omarchy.git --enable
```

## Manage

```bash
omarchy plugin list                        # confirm it is enabled
omarchy plugin disable analytics-omarchy
omarchy plugin enable analytics-omarchy
omarchy plugin update analytics-omarchy    # pull a newer version
```

Move it on the bar:

```bash
omarchy bar move analytics-omarchy --section right
omarchy bar set analytics-omarchy colorMode theme
```

## Configuration

| Option      | Values            | Default | Meaning                                   |
| ----------- | ----------------- | ------- | ----------------------------------------- |
| `colored`   | `true` / `false`  | `true`  | Tint the readings, or use plain bar text. |
| `colorMode` | `theme` / `heat`  | `theme` | Which palette colors the readings.        |

```bash
omarchy bar set analytics-omarchy colored false
omarchy bar set analytics-omarchy colorMode heat
```

- `theme` — bar text when idle, the theme accent from 60 %, the theme urgent
  color from 85 %. Follows `omarchy theme set` live.
- `heat` — the classic green → yellow → red load ramp.

The font always follows the bar's theme font.

## Requirements

- Omarchy Quattro.
- `btop` for the click target (`omarchy pkg add btop`).
- `omarchy-system-stats`, which ships with Omarchy — the widget reads CPU and
  memory from it every 3 seconds.

## Troubleshooting

Check the plugin is discovered and enabled:

```bash
omarchy plugin list | grep analytics
omarchy plugin validate ~/.config/omarchy/plugins/analytics-omarchy
```

If the readings are empty, the stats helper is not returning data:

```bash
omarchy-system-stats          # expect "cpu  12%" and "memory  9.0GB / 31GB"
```

If clicking does nothing, `btop` is missing from `PATH`.

## Uninstall

```bash
omarchy plugin remove analytics-omarchy
```

## How it works

- Polls `omarchy-system-stats` every 3 seconds.
- Uses the reported CPU percentage directly and derives RAM percentage from the
  reported used/total pair.
- Tints both values through one `usageColor()` ramp, chosen by `colorMode`.

## License

MIT — see [LICENSE](LICENSE).
