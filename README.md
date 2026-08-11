# Morning Dashboard — Glass Home

A Home Assistant Lovelace dashboard styled after the Apple Home app: dark
glassmorphism cards with real `backdrop-filter` blur, a room grid, a
favorites strip, and dedicated views for Lights, Climate, and Security.

Preview of the structure (not a live render — see [Screenshots](#screenshots)):

- **Home** — greeting header, favorites chip row (lights on / alarm / thermostat / lock / blinds), room grid, scene shortcuts.
- **Lights** — every light grouped by room with brightness/color sliders.
- **Climate** — thermostat dial card + 24h temperature/humidity graph.
- **Security** — alarm panel, locks, door sensor, front-door camera.

## Files

```
themes/glass_home.yaml     # "Glass Home (Dark)" and "Glass Home (Light)" themes
dashboards/home.yaml        # the dashboard itself (YAML-mode Lovelace)
```

## Requirements (install via HACS → Frontend)

| Component | Why |
|---|---|
| [card-mod](https://github.com/thomasloven/lovelace-card-mod) | Applies the real frosted-glass blur (`backdrop-filter`) globally via the theme file |
| [mushroom](https://github.com/piitaya/lovelace-mushroom) | Rounded, minimal tile cards used for rooms, lights, climate, locks, alarm |
| [mini-graph-card](https://github.com/kalkih/mini-graph-card) | Temperature/humidity history graph on the Climate view |

HACS itself must already be installed — if it isn't, see the
[HACS install guide](https://hacs.xyz/docs/use/download/download/).

## Setup

1. **Install the three custom cards above** via HACS → Frontend → search
   each by name → Download → reload the frontend when prompted.

2. **Install card-mod as an integration too** (not just the frontend
   resource) so the theme file's `card-mod-theme` block works:
   Settings → Devices & Services → Add Integration → search "card-mod".

3. **Copy the theme file** into your HA config's `themes/` folder (create
   it if it doesn't exist) and make sure `configuration.yaml` loads themes:
   ```yaml
   frontend:
     themes: !include_dir_merge_named themes
   ```
   Restart Home Assistant, then go to Settings → Appearance → Theme and
   pick **Glass Home (Dark)** (or **Glass Home (Light)**).

4. **Add the dashboard.** Easiest path — create a new dashboard from the
   UI, then paste `dashboards/home.yaml` into its YAML editor:
   Settings → Dashboards → **+ Add Dashboard** → "New dashboard from
   scratch" → open it → overflow menu (⋮) → **Edit in YAML** → replace
   contents with `dashboards/home.yaml`.

   Alternatively, reference the file directly as a YAML-mode dashboard so
   it's version-controlled straight from this repo:
   ```yaml
   lovelace:
     dashboards:
       glass-home:
         mode: yaml
         title: Home
         icon: mdi:apple
         filename: dashboards/home.yaml  # path relative to your HA config dir
   ```

5. **Swap in your real entities.** Every entity id in `dashboards/home.yaml`
   is a placeholder (e.g. `light.living_room`, `climate.living_room_thermostat`,
   `lock.front_door`, `alarm_control_panel.home`, `scene.good_morning`).
   Find-and-replace them with your actual entity ids from
   Settings → Devices & Services → Entities. Delete any card whose domain
   you don't have (e.g. no alarm panel → remove the Security view's
   `mushroom-alarm-control-panel-card`).

## Connecting to your live Home Assistant instance

This repo ships config *files* — it doesn't itself hold your HA URL or a
token, and it shouldn't: those are per-install secrets. To go live:

1. Log into your running Home Assistant instance's web UI directly (its
   local URL or your remote/Nabu Casa URL).
2. Follow the Setup steps above from inside that UI — HACS, themes, and
   dashboards are all managed there, not via API calls from this session.
3. If you'd rather manage this dashboard as code long-term, copy this
   repo's `themes/` and `dashboards/` folders into your HA config
   directory (e.g. via Samba/SSH add-on) so they load exactly as authored
   here, then keep editing them in this repo and re-syncing.

I don't have your HA URL or a long-lived access token, and generating or
storing one isn't something to do sight-unseen — if you want live API
integration (e.g. a future custom card or automation calling out to HA),
share the token through HA's own UI (Profile → Security → Long-Lived
Access Tokens) when you're ready, not pasted in plain chat.

## Customizing the look

All the glass styling lives in `themes/glass_home.yaml`:

- `ha-card-border-radius` — corner roundness (default `22px`)
- `card-mod-card` → `backdrop-filter: blur(24px)` — blur strength
- `card-background-color` / `ha-card-background` — glass tint + opacity
- `lovelace-background` — the soft multi-color gradient behind everything
  (mirrors Apple Home's ambient color wash)

Bump the blur value or opacity to taste — heavier blur (`blur(40px)`) reads
more "iOS control center", lighter (`blur(12px)`) reads more subtle.

## Screenshots

Not included yet — Lovelace themes render inside a live Home Assistant
frontend, so the best way to see this is to install it (steps above) and
open it in your browser. Once it's running, I'm happy to help iterate on
spacing, colors, or add more rooms/views based on how it actually looks
on your instance.
