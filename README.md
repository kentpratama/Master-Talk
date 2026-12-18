# Master Talk

Master Talk is a small web app for practicing public speaking. It gives you a random topic title and nothing else. You look it up yourself, then explain it out loud until the timer runs out.

I built it because I wanted to get better at talking without a script. There's no recording and nobody grades you. It's just you and a timer.

**Live site:** https://kentpratama.github.io/Master-Talk/

## Features

- **Random topics:** over 1,800 titles in 10 groups (History, Figures, Biology, Astronomy, Geography, Science, Technology, Mystery, World Facts, Economy). Topics don't repeat until the groups you picked run out.
- **Topic of the day:** one topic that changes with the date.
- **Speaking timer:** 2, 4, 6, 8 or 10 minutes. Space or the Finish button ends a session early.
- **Study time:** optional 5, 10 or 15 minutes to read up before you talk.
- **Notes:** write down key points for each topic.
- **History and favorites:** see past sessions, star topics, and replay them.
- **Stats:** sessions, minutes spoken and a last-7-days view.
- **Streak flame:** one session a day keeps it lit. The color changes at day 1, 7, 14, 30 and 50.
- **Sound and look:** four sound styles, a volume slider, light/dark/auto theme and six accent colors.
- **Backup:** copy a backup code and paste it back to restore your data.

## How it works

- It's one `index.html` with plain HTML, CSS and JavaScript. No framework, no build step and no backend.
- Everything is saved in your browser's `localStorage`. Nothing is sent to a server, so clearing site data erases it. That's what the backup code is for.
- Sounds are generated with the Web Audio API. There are no audio files.
- The screen stays awake during a session when the browser supports the Wake Lock API.
- Hosted on GitHub Pages.

## Run it locally

Clone the repo and serve the folder:

```
git clone https://github.com/kentpratama/Master-Talk.git
cd Master-Talk
python3 -m http.server 8000
```

Then open http://localhost:8000. Double-clicking `index.html` works too.

There's nothing to configure. The fonts load from Google Fonts, so offline you'll get system fonts instead.

## Credits

- Fonts from Google Fonts, all under the SIL Open Font License 1.1: Bricolage Grotesque (Mathieu Triay), Instrument Sans (Rodrigo Fuenzalida and Jordan Egstad) and IBM Plex Mono (IBM, Bold Monday).

No other third-party assets.

## About me

I'm Christopher Kent Pratama, but most people call me Kent. I build small web projects like this one.

- LinkedIn: https://www.linkedin.com/in/christopher-kent-pratama/
- GitHub: https://github.com/kentpratama
