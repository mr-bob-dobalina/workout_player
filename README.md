<img width="1920" height="1080" alt="erg-player-fullscreen-vo2max-dark" src="https://github.com/user-attachments/assets/df4ceb01-6966-4692-8cca-f12bdd38bebc" />
# ERG Workout Player

A single-page web app that loads a workout and holds each power target on a smart trainer
using Web Bluetooth (the standard FTMS protocol). It also records heart rate and a backup
power meter, and saves a .fit file (one lap per block) plus a simple .csv when you finish.

- Works in Chrome, Edge and Opera on desktop and Android. Safari, Firefox and iPhones cannot use Web Bluetooth.
- Runs entirely in your browser. Nothing is uploaded.
- Three themes: Modern, Windows 95, Cyberpunk (top right).
- Power targets are capped at 1000 W. Use at your own risk and check your trainer's limits.
- Example workouts are in `workouts/` (they assume an FTP of 235 W; use the Power scale box to adjust).

## Try it locally

Open `index.html` in Chrome or Edge.

## License

MIT. See `LICENSE`. The Cyberpunk theme embeds the Press Start 2P font under the SIL Open Font License.
