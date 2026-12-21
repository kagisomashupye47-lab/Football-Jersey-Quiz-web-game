# Football Jersey Quiz

Test your football knowledge: who wore the number, what number did a player wear, and a few trivia questions on top. Pick a mode, beat the clock, build streaks and earn XP.

![Football Jersey Quiz screenshots: home, mode select and a question](docs/screenshots.jpg)

## Features

- **Four modes**
  - **Classic**: 10 questions against the clock
  - **Chill**: 10 questions, no time limit
  - **Sudden Death**: one miss and it's game over
  - **Daily Challenge**: a new quiz every day, worth +50 XP
- **Five difficulty levels**: Rookie, Normal, Hard, Ultra and Legendary (shorter timers and trickier squads as you go up)
- **Question types**: "Who wore number X?", "What number did this player wear?" and football trivia
- **Hints**: a Hint button rules out one wrong answer
- **Scoring**: points, time bonuses, combo and streak bonuses, XP and levels
- **Local leaderboard** (all time, weekly, monthly, daily), **6 achievements** and a profile with career stats
- **Pass-the-device play**: add local players and compare scores with friends
- **Settings**: sound effects, background music, vibration, reduce motion, and dark / light / auto theme
- **Keyboard controls**: `A` `B` `C` or `1` `2` `3` to answer, `H` for a hint, `P` or `Esc` to pause
- **Works offline**: no accounts, no network requests, no tracking

## Play

The whole game is a single file, so there is nothing to install.

- **Locally:** open `index.html` in a browser (it is designed for phone-sized screens, so a mobile view looks best).
- **Over HTTP:** `python3 -m http.server` in this folder, then visit <http://localhost:8000>.

### Host it on GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
4. After a minute the game is live at `https://<your-username>.github.io/<repo-name>/`.

## About this repo

`index.html` is a production web build of an [Expo](https://expo.dev) / React Native app (exported with React Native Web). It is minified and has its images, fonts and sound effects embedded, which is why it is about 5.5 MB and runs from one file. It is not meant to be edited by hand.

The original Expo source project is not included here. If you want to change the game, make the changes in that project and re-export the web build to replace `index.html`.

| Embedded asset | Count |
| --- | --- |
| Images (WebP / PNG) | 25 |
| Fonts (TTF) | 7 |
| Sound effects (MP3) | 6 |

Player progress, scores and settings are stored in your browser's local storage on your own device.

### Build notes

- The original Settings screen also lists **Install app**, **Download Android APK**, **Save to SD card** and **Download HTML**. Those need password-protected files from the original host, so they cannot work on a plain GitHub Pages site. They are hidden in this build by replacing `/^https?:$/.test(window.location.protocol)&&(0,p.jsx)(u.Downloads,{})` with `null` in `index.html`.
- The only other changes to the export are in `<head>`: the `httpEquiv` attribute is now the valid `http-equiv`, and a favicon and Open Graph title/description were added.

## Credits and third-party software

- Fonts: [Inter](https://github.com/rsms/inter) (© The Inter Project Authors) and [Barlow Semi Condensed](https://github.com/jpt/barlow) (© The Barlow Project Authors), both under the [SIL Open Font License 1.1](https://openfontlicense.org)
- Icons: [Ionicons](https://github.com/ionic-team/ionicons) and [Feather](https://github.com/feathericons/feather), both MIT
- Built with [Expo](https://expo.dev), [React](https://react.dev), [React Native Web](https://necolas.github.io/react-native-web/), [React Navigation](https://reactnavigation.org) and [React Native Reanimated](https://docs.swmansion.com/react-native-reanimated/), all MIT

Team and player names appear for quiz purposes only. This project is not affiliated with or endorsed by any club, federation or player.

## License

[MIT](LICENSE) © Kagiso Entertainment
