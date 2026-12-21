<p align="center"><img src="icon.png" width="128" alt="First Person Body icon"></p>

# First Person Body (Horizon mod)

See your own body in first person. Look down and your torso, legs and feet are there, moving as you walk, crouch and
fight, instead of the floating hand alone.

<p align="center"><img src="screenshots/walking.jpg" width="49%" alt="Your leg mid-step, looking down"> <img src="screenshots/armour.jpg" width="49%" alt="Your diamond chestplate in first person"></p>

Client side only: it works in single player and on any server.

## What it does

- Draws your own player model in first person, with your skin, armour and cape.
- Hides your head, hat and helmet, and anything worn on the head, so the camera never looks out of your skull.
- Moves the body a little behind the camera so you don't see into your chest, a little more when you look down
  or crouch.
- Keeps the vanilla first-person hand and items by default, or shows the model's own arms instead.
- Steps aside while you swim, crawl, glide with an elytra, use a riptide spin or sleep, and for spectators.

## Settings

Options > Mods > First Person Body > **Config**. Each button steps through its values.

| Setting | Values | Default |
|---|---|---|
| First Person Body | OFF, ON | ON |
| Arms | Vanilla hand, Model arms | Vanilla hand |
| Body offset | None, Small, Normal, Large | Normal |
| While riding | OFF, ON | ON |
| Lean back looking down | OFF, ON | ON |
| Helmet in first person | Hidden, Shown | Hidden |

A worn helmet sits around the camera, so it is hidden from your own first-person body by default; the rest of
your armour shows, and third person and the inventory keep the helmet.

A **Toggle First Person Body** key turns it on and off in game; it starts unbound, set it in Options > Controls.

First Person Body 2.0 is made for Horizon's mod API, so its settings start from the defaults again once: the 1.x
settings files aren't read.

## Install

Since 3.0.0 it uses only Horizon's mod API (no game patches), first built for **Nightly 2026-12-06 · 11cd443**. 3.0.1 is built
for **Nightly 2026-12-20 · c666da0**. It carries over to later Nightlies by itself while the API items it uses stay the
same.

From GitHub:

1. Download the `first_person_body-….hmod` file from the [latest release](https://github.com/selfmonoraque5/first-person-body/releases/latest).
2. Put it in the `horizon-native-mods` folder of your game folder, not in `mods`. On Windows that is
   `%APPDATA%\horizon\horizon-native-mods`.
3. In the launcher, open the Mods page and click **Build** (the first build downloads the mod SDK and takes a few
   minutes). After a build the launcher can look stuck for a while as it cleans its cache: let it finish.
4. When it says **Up to date**, play.

Once it is listed in the Horizon registry: Mods, find **First Person Body**, Install.

To build a local copy: `horizon-launcher native-build <this folder> --instance <instance> --trust-native-code`.

## Compatibility

Since 3.0.0 the mod uses only Horizon's mod API: no game patches. The hooks:

- `render_first_person_body` asks the game to draw your own model in first person, places it a little behind the
  camera (more when looking down or crouching, with **Lean back looking down**), and leaves out the head, a worn
  pumpkin or skull, the ears and cosmetics (and, with **Helmet in first person: Hidden**, the helmet). With the
  vanilla hand, the model's arms and what they hold are left out too.
- `render_hand` and `render_arm` leave out the vanilla hand with the model's arms.
- `render_frame_pre`, `register`, `setting_changed` and `client_tick_post` keep the settings and the toggle key.

Everything acts only on your own first-person model: other players and mobs are untouched, and third person is
unchanged. The mod has no network, file or process access beyond Horizon's own settings for the mod.

```sh
cargo test    # settings, the body offset and when the body shows
```

## Credits

Inspired by [First-person Model](https://modrinth.com/mod/first-person-model) by tr7zw. First Person Body is written
from scratch for Horizon and contains none of its code or assets; it is not made or endorsed by tr7zw.

## License

MIT, see [LICENSE](LICENSE).
