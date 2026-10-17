# The Circle

A battle-royale circle closing in on tonight's location, as an OBS overlay. Dark map,
drifting fog, countdown to go live — a "find the streamer" treasure hunt for your chat.

![Country scale](docs/effect.jpg)

It opens country-wide and narrows over the hours before you go live, naming one rung at a
time — **country → state → city → suburb**, and never anything more specific. Street names
are stripped from the map and the venue's own name is never shown.

![City scale](docs/city.jpg)

The camera stops at roughly a city block, so viewers get the neighbourhood and have to work
out the rest.

![Final approach, running late](docs/late.jpg)

## Install

**[⬇ Download the latest release](https://github.com/AdamChesters/obs-the-circle/releases/latest)**,
unzip it anywhere, and:

| | |
|---|---|
| **Windows** | double-click `start.cmd` |
| **macOS** | double-click `start.command` |
| **Linux** | run `./start.sh` |

A window opens and the control panel appears in your browser. Leave that window running
while you stream.

Then in OBS — no plugin, nothing to compile:

1. **Sources → + → Browser** → `http://localhost:7333/overlay?layout=full`, 1920×1080.
   Untick *Shutdown source when not visible*.
2. **Docks → Custom Browser Docks…** → name it `Circle`, URL `http://localhost:7333/control`.

Both URLs sit in the control panel with copy buttons, so you never have to type them.

### Or let OBS start it for you

If you'd rather not start anything by hand, add the bundled script once:

**Tools → Scripts → +** → pick `obs/the-circle.lua`, then set **App folder** to where you
unzipped it.

From then on The Circle starts when OBS starts and stops when OBS stops — nothing runs
while OBS is closed. OBS has Lua built in, so there's still no plugin to install and
nothing to compile. If OBS is force-quit, a heartbeat makes the server shut itself down
within about 90 seconds rather than lingering.

You still add the browser source and dock as above; the script's description panel in OBS
shows both URLs.

The only requirement is [Node.js](https://nodejs.org) (take the LTS installer). The
release bundles everything else — there's no `npm install`.

<details>
<summary>Running from a clone instead</summary>

```bash
npm install
npm start
```
</details>

## Control panel

<img src="docs/control.jpg" width="360" alt="Control panel">

**Running late?** Hit +5 through +60. The circle **holds** where it is instead of jumping
backwards, then resumes closing once the new schedule catches up. Past go-live the clock
keeps counting *negative*, so it's obvious you're behind rather than frozen.

Move the location and it eases back out to country scale and starts again.

## Handy

- The server prints a **LAN URL** on start — open the panel on your phone and push a delay
  from the location itself.
- `?layout=panel` gives a compact corner widget instead of a full screen.
- `?at=<iso>&speed=600` fast-runs the whole sequence in seconds, for testing.
- `npm test` checks the schedule maths — monotonic closure, the delay hold, the zoom floor,
  and that the venue name never leaks at any radius.

Everything renders from `(config, wall clock)` with no stored animation state, so
refreshing the source or restarting OBS mid-stream picks up exactly where it left off.

---

Maps © OpenStreetMap contributors, tiles by [OpenFreeMap](https://openfreemap.org).

## Feedback and support

<p align="center">
  <a href="https://discord.gg/fs4WyaQPA"><img src="assets/support/social-discord.svg" width="38" height="38" alt="Discord" title="Discord"></a>
  <a href="https://www.reddit.com/r/AdamChsLab/"><img src="assets/support/social-reddit.svg" width="38" height="38" alt="Reddit" title="Reddit"></a>
  <a href="https://github.com/AdamChesters"><img src="assets/support/social-github.svg" width="38" height="38" alt="GitHub" title="GitHub"></a>
  <a href="https://www.linkedin.com/in/adamchesters/"><img src="assets/support/social-linkedin.svg" width="38" height="38" alt="LinkedIn" title="LinkedIn"></a>
  <a href="https://adamch.com"><img src="assets/support/social-website.svg" width="38" height="38" alt="AdamCh.com" title="AdamCh.com"></a>
</p>

<p align="center">Thanks for using The Circle. I like to fix bugs and implement features rapidly. Issue? Idea? Let's work on it! Contact me anywhere you prefer.</p>

<h3 align="center">Support</h3>

<p align="center">I love making things to have fun, share fun, and make life a lil better. If you got value out of one of them, feel free to buy us a coffee. Or a house. Push comes to shove, I prefer Aston Martin. Supporters get golden crowns on the Discord / tags on the subreddit!</p>

<p align="center">
  <a href="https://github.com/sponsors/AdamChesters"><img src="assets/support/support-github.svg" width="220" height="86" alt="GitHub Sponsors" title="GitHub Sponsors"></a>
  <a href="https://buymeacoffee.com/adamch"><img src="assets/support/support-buymeacoffee.svg" width="220" height="86" alt="Buy Me a Coffee" title="Buy Me a Coffee"></a>
  <a href="https://www.paypal.com/donate/?business=KLHSZPXTSVSAU&amp;no_recurring=0&amp;item_name=I%27ve+donated+to+lots+of+small+creators+for+their+useful+little+tools%2C+now+I+create+them.+Dig+one?+I%27d+love+your+support.&amp;currency_code=AUD"><img src="assets/support/support-paypal.svg" width="220" height="86" alt="Support with PayPal" title="Support with PayPal"></a>
</p>
