<div align="center">

# 🎮 StickCheck

**See every button, stick and trigger on your gamepad, live, and find out whether it's actually healthy.**

Drift, circularity, latency and button mapping tests in a single HTML file. No install, no build, no dependencies.

[![License: PolyForm Noncommercial](https://img.shields.io/badge/license-PolyForm%20Noncommercial%201.0.0-8A2BE2)](LICENSE)
![Dependencies](https://img.shields.io/badge/dependencies-zero-3ddc97)
![Build](https://img.shields.io/badge/build%20step-none-3ddc97)
![Single file](https://img.shields.io/badge/single%20file-index.html-f5c451)
<br>
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/Vanilla%20JS-F7DF1E?logo=javascript&logoColor=black)
![Gamepad API](https://img.shields.io/badge/Gamepad%20API-1a1f26?logo=googlechrome&logoColor=white)

[Quick start](#-quick-start) · [Features](#-features) · [The tests](#-the-tests) · [Browser support](#-browser-support) · [FAQ](#-faq)

<br>

<img src="docs/screenshot.png" alt="StickCheck showing the live controller view, latency, drift and circularity panels" width="900">

</div>

---

## ⚡ Quick start

```bash
git clone https://github.com/JEwaldt27/StickCheck---Controller-Testing.git
cd StickCheck---Controller-Testing
# then just open index.html in Chrome or Edge
```

1. 🔌 **Plug in** a controller over USB or pair it over Bluetooth.
2. 🌐 **Open** `index.html` in your browser.
3. 👆 **Press any button.** Browsers only show a controller to a page after it sends an input.

That's it. No server, no `npm install`, nothing to configure.

---

## ✨ Features

| | Feature | What you get |
|---|---|---|
| 🕹️ | **Live view** | A controller drawing with every button, bumper and D-pad direction, analog triggers that fill as you pull them, and sticks with motion trails |
| 📊 | **Raw readout** | Every axis and button value to three decimals, including extra buttons the drawing doesn't have |
| 🎯 | **Deadzone slider** | Drawn on both sticks so you can see it |
| 📳 | **Rumble test** | A light and a strong vibration, where supported |
| 📜 | **Input log** | Every press and release with a timestamp and analog value |
| 🌀 | **Stick drift test** | Measures each stick at rest, rates the drift and suggests a deadzone |
| ⏱️ | **Latency & timing** | Report rate, a reaction test, trigger response and switch-chatter detection |
| ⭕ | **Circularity test** | Plots each stick's real outer shape against a perfect circle |
| 🗺️ | **Button mapping test** | Finds non-standard layouts and fixes them for every other panel |
| 👥 | **Multiple controllers** | Switch between connected controllers from a dropdown |

---

## 🧪 The tests

<details>
<summary><b>🌀 Stick drift test</b>: is your stick moving when you aren't?</summary>

<br>

Put the controller down, click **Run drift test** and keep your hands off. After a 2-second countdown it samples both sticks for 4 seconds.

- **Rest X / Y:** where the stick actually sits when centred.
- **Max off:** the furthest it wandered from centre.
- **Jitter:** how much it shakes while resting.
- **Rating:** 🟢 No drift (under 0.05), 🟡 Slight drift (under 0.12), 🔴 Drift detected.

It also suggests a deadzone, which you can apply with one click.

</details>

<details>
<summary><b>⏱️ Latency & timing</b>: how responsive is it?</summary>

<br>

- **Report rate:** how often the controller sends updates, in Hz, with the shortest, typical and longest gap between them. Keep moving a stick while it measures.
- **Reaction test:** 5 rounds of "press as soon as it turns green". Pressing early counts as a false start.
- **Trigger response:** for LT and RT separately:
  - **Starts reading at:** how far in the trigger is before it reports anything (dead travel).
  - **Registers press at:** how far in it is when it counts as a button press.
  - **Time to full press** and **time to register**.
  - **Steps seen:** how many distinct values it reports, i.e. its resolution.
- **Chatter detection:** flags a button that registers a new press within 30 ms of being released, a sign of a worn switch.

Timing runs on its own fast timer, so it isn't limited by your screen's 60 fps.

</details>

<details>
<summary><b>⭕ Stick circularity test</b>: does your stick reach the edge evenly?</summary>

<br>

Click **Start recording** and slowly roll each stick around its outer edge 2–3 times.

The circle is split into 72 slices of 5° each. The furthest the stick reached in each slice is drawn as a yellow outline over a perfect circle, and the average gap between them is the **error score**:

- 🟢 **Very round:** under 6%
- 🟡 **Normal:** under 12%
- 🔴 **Poor circularity:** 12% and above

A reach above 100% means the stick reports past full in that direction. That's common at the diagonals.

</details>

<details>
<summary><b>🗺️ Button mapping test</b>: are your buttons where the browser thinks they are?</summary>

<br>

Third-party and older controllers often report their buttons in a different order. The mapping test walks you through all 21 inputs, highlighting each one on the drawing, then shows what your controller reported next to the standard layout.

It handles:
- ✅ buttons numbered in a different order
- ✅ triggers that report as an axis instead of a button
- ✅ D-pads that report as a single "hat" axis
- ✅ sticks on different axis numbers or pointing the opposite way

If anything differs, a corrected mapping is saved for that controller in your browser, and every panel and test uses it from then on. **Reset to default mapping** undoes it.

</details>

---

## 🌐 Browser support

| Browser | Live view | Tests | Rumble |
|---|:---:|:---:|:---:|
| <img src="https://img.shields.io/badge/-Chrome-4285F4?logo=googlechrome&logoColor=white"> | ✅ | ✅ | ✅ |
| <img src="https://img.shields.io/badge/-Edge-0078D7?logo=microsoftedge&logoColor=white"> | ✅ | ✅ | ✅ |
| <img src="https://img.shields.io/badge/-Firefox-FF7139?logo=firefoxbrowser&logoColor=white"> | ✅ | ✅ | ⚠️ limited |
| <img src="https://img.shields.io/badge/-Safari-000000?logo=safari&logoColor=white"> | ✅ | ✅ | ⚠️ limited |

Developed and tested in Chromium. Firefox and Safari support the Gamepad API but have patchier vibration support. Xbox and PlayStation controllers map cleanly in Chromium browsers. For anything else, run the [button mapping test](#-the-tests).

---

## 🚀 Host it free on GitHub Pages

Because the whole app is `index.html` at the repo root:

1. Go to **Settings → Pages** in your GitHub repository.
2. Under **Build and deployment**, set **Source** to *Deploy from a branch*, then choose `main` and `/ (root)`.
3. It will be live at `https://jewaldt27.github.io/StickCheck---Controller-Testing/` in a minute or two. 🎉

---

## ❓ FAQ

<details>
<summary><b>My controller isn't showing up.</b></summary>
<br>
Press a button. Browsers hide controllers from a page until they receive an input, as a privacy measure. Also check that no other app has taken exclusive control of the controller, as some game launchers do.
</details>

<details>
<summary><b>Is the latency number my real input lag?</b></summary>
<br>
No. A browser can't see the moment a switch physically closes, so true end-to-end latency needs external hardware. The numbers are great for <b>comparing</b> controllers on the same PC and browser. The reaction test also includes your own reaction time and your display's lag.
</details>

<details>
<summary><b>Why does my 1000 Hz controller show 250 Hz?</b></summary>
<br>
Browsers read controllers at about 250 Hz at most, so anything faster shows as roughly 250.
</details>

<details>
<summary><b>Where is my button mapping stored?</b></summary>
<br>
In your browser's local storage, keyed by the controller's ID. It never leaves your machine. It isn't saved when the page is opened from a <code>data:</code> URL.
</details>

<details>
<summary><b>Are the drift and circularity ratings official?</b></summary>
<br>
No. They're rule-of-thumb thresholds, not an industry standard. Use the raw numbers to compare controllers.
</details>

---

## 📄 License

Licensed under the [**PolyForm Noncommercial License 1.0.0**](LICENSE).

✅ Personal projects, hobbies, research, education, nonprofits: go for it.
❌ Commercial use requires separate permission from the author.

<div align="center">
<br>
<sub>Built with nothing but HTML, CSS, vanilla JavaScript and the Gamepad API. 🎮</sub>
</div>
