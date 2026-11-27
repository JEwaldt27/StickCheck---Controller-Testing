# Controller Tester

A browser-based game controller tester. It shows every input live and includes tests for stick drift, stick circularity, latency and button mapping.

Everything is in one file, `index.html`. There's nothing to install and no build step.

## Usage

1. Open `index.html` in Chrome or Edge. Firefox works too, but supports less, for example rumble.
2. Connect a controller over USB or Bluetooth.
3. Press any button. Browsers only show a controller to a page after it sends an input.

## Features

- **Live view:** a controller drawing with buttons, D-pad, bumpers, analog triggers and stick positions with motion trails.
- **Axes and buttons panels:** raw values to three decimals, including extra buttons the drawing doesn't show.
- **Deadzone slider:** drawn on both sticks.
- **Rumble test:** a light and a strong vibration, where the browser and controller support it.
- **Input log:** every press and release with a timestamp and analog value.
- **Stick drift test:** samples both sticks at rest for 4 seconds. It shows where each stick rests, how far it wanders and how much it shakes, then rates the drift and suggests a deadzone.
- **Latency & timing:**
  - Report rate (Hz).
  - A 5-round button reaction test.
  - Trigger response: where the trigger starts reading, where it registers a press, time to full press and how many distinct steps it reports.
  - Button chatter detection.
- **Stick circularity test:** roll each stick around its edge to see its real outer shape against a perfect circle, with an average error score.
- **Button mapping test:** a guided step for every input. It finds non-standard layouts, including triggers on axes and D-pads that report as a single "hat" axis, and saves a corrected mapping for that controller in the browser's local storage.
- **Multiple controllers:** a dropdown appears when more than one is connected.

## Limitations

- A browser can't see the moment a switch physically closes, so true end-to-end latency needs external hardware. The latency numbers are for comparing controllers on the same PC and browser.
- Browsers read controllers at about 250 Hz at most, so controllers that report faster show as roughly 250 Hz.
- The drift and circularity ratings use rule-of-thumb thresholds, not an industry standard.
- Saved mappings are stored per browser and per controller ID. They aren't saved when the page is opened from a `data:` URL.

## License

Licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE). You're free to use, modify and share it for any noncommercial purpose, such as personal projects, research, education or nonprofits. Commercial use isn't allowed without separate permission from the author.
