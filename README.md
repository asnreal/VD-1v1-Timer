> [!IMPORTANT]
> **IF YOU WANT THE FULL MAINTAINED EXPERIENCE OF VD SHADERS, GO TO [VD SUITE](https://github.com/asnreal/VD-Suite)**

<p align="center">
  <img src="https://raw.githubusercontent.com/asnreal/VD-Suite/main/assets/Unishade.png" width="104" alt="VD icon"/>
</p>

<h1 align="center">VD 1v1 Timer</h1>

<p align="center">
  A chase timer for 1v1s in the Roblox game <b>Violence District</b>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows-a8121f" alt="Windows"/>
  <img src="https://img.shields.io/badge/python-3.10%2B-a8121f" alt="Python 3.10 or newer"/>
</p>

It watches the survivor's portrait in the HUD and times the round by itself: time in chase, time off chase and time after the first hit. It stops when the survivor goes down. It only reads the screen and doesn't change the game.

> [!TIP]
> [VD Suite](https://github.com/asnreal/VD-Suite) has this timer built in, with a Setup and no Python needed.

## What it shows

| | |
|---|---|
| ⏱️ **Total** | The whole round |
| 🔴 **In chase** | Time in chase, with the length of the current chase |
| 🔵 **Off chase** | Time out of chase |
| 🟠 **After hit** | Time since the survivor was first hit, and when the hit happened |
| 📊 **Stats** | Number of chases, the longest chase, and your last 5 rounds |

Every round is also saved to `results.csv`.

## How to install

1. Install [Python](https://www.python.org/downloads/) 3.10 or newer. In the installer, tick **Add python.exe to PATH**.
2. Click **Code > Download ZIP** on this page and unzip it.
3. Open a terminal in the unzipped folder and run:

   ```
   python -m pip install -r requirements.txt
   ```

## How to use

1. Double-click `Start VD Timer.bat`.
2. In a match, click **Area** on the timer and drag a box around the survivor's portrait in the bottom-left of the screen. Include the avatar, the name and the bar under it.
3. Press **F6** to start. The round stops by itself when the survivor is downed.
4. Press **F6** again for the next round, or **F7** to reset.

Play the game in windowed or borderless mode, and don't minimize it.

<details>
<summary><b>How it reads the portrait</b></summary>

| Portrait shows | Means |
|---|---|
| White glow around the avatar | In chase |
| Black outline | Idle |
| Red claw slashes | Injured (hit) |
| Red background, and the bar under the name turns yellow | Downed: the round ends |

A hit only counts after the claw has shown for over half a second, so a one-frame flash can't trigger it. A grey wall behind the HUD isn't mistaken for the chase glow. The timer also learns what each survivor looks like when idle, so grey or white clothes don't count as a chase. Press F6 while the survivor is idle, not mid-chase.

</details>

<details>
<summary><b>Manual mode</b></summary>

Click **AUTO** in the top-left of the timer to switch to **MANUAL**. It's a plain stopwatch: **F6** starts and stops it, and **F8** marks a chase on or off.

</details>

<details>
<summary><b>Hotkeys</b></summary>

| Key | Does |
|---|---|
| F6 | Start, stop, next round |
| F7 | Reset |
| F8 | Chase on or off (manual mode) |

To change them, click **⚙ > Change hotkeys…**, click a key, then press the new one. If an F-key does nothing, your keyboard may need **Fn** held for it, so pick a different key.

</details>

<details>
<summary><b>Settings (⚙)</b></summary>

- **Auto-start when the first chase begins**: starts the timer without F6.
- **Beep when the survivor is downed**
- **Chase sensitivity**: raise it if chases aren't picked up. Lower it if idle counts as chase.
- **Show detection details**: shows the live numbers behind each reading. These help when something reads wrong.

</details>

## The other apps

| App | What it is |
|---|---|
| [VD Suite](https://github.com/asnreal/VD-Suite) | This timer, VD Shaders and callouts that switch to the map by themselves, in one app |
| [VD Shaders](https://github.com/asnreal/VD-Shaders) | Brighter, clearer maps |
| [ImageOverlay](https://github.com/asnreal/ImageOverlay) | Map callouts |

## Credits

Made by **asnreal**.

## License

VD 1v1 Timer is free to use, but you may not republish or redistribute it. Share the link to this page instead. See [LICENSE](LICENSE) for the details.
