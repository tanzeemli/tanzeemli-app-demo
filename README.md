# Tanzeemli web demo

This is the browser version of Tanzeemli, an Arabic-first daily organiser: your
tasks and goals, a monthly budget, a training log and Quran reading, in one app.
The Android demo APK is a separate file in the app repository, not in this one.

**Open it here: <https://tanzeemli.github.io/tanzeemli-app-demo/>**

No sign-up, no install, nothing to download. It opens on a phone-sized screen
and fills a browser window on a laptop.

Three screens from the demo, left to right: today's tasks, the month's budget,
and the training log.

| Today | Wafra | Forma |
| --- | --- | --- |
| <img src="screens/today.png" width="240" alt="Today"> | <img src="screens/wafra.png" width="240" alt="Wafra"> | <img src="screens/forma.png" width="240" alt="Forma"> |

## What this is

A compiled Flutter web build of the real app, opened with a year of sample
data, so every screen has something in it from the first second. There is no
source code in this repository: what you see here is the built bundle
(`main.dart.js`, the CanvasKit renderer, the fonts and the assets) plus the
screenshots in `screens/`. The app source lives in the app repository.

Everything you see belongs to a made-up person. Nothing in it is yours.

## Nothing leaves your browser

There is no account, no server and no sign-in. The demo keeps your changes in
this browser only, so they survive a reload on this device and go away if you
clear site data or open the demo on another device.

## What a browser can and cannot do

- **Everything the app does, except the phone parts.** Tasks, the budget, the
  training log, Quran reading, the focus timer and all the charts work the same
  as they do on Android, because it is the same Dart code compiled to
  JavaScript and WebAssembly.
- **Reminders do not fire here.** Task and focus notifications are Android
  only. Nothing will buzz while you are in the browser.
- **Nothing installs.** This is a preview in a tab, not an app you put on a
  home screen.
- **It needs the page loaded.** There is no offline mode and no service worker.

## What you can try

**Khatwa: your day**

- **Today** - add a task, give it a time, a category and a priority, tick it
  off. Yesterday's unfinished work shows up in a missed list.
- **Plan** - a month calendar with each day's tasks.
- **Goals** - a goal holds the tasks that move it; the percentage comes from
  those tasks, so the number and the steps agree.
- **Habits** - a streak and a dot for each day of the week. The week starts on
  Saturday.
- **Focus** - a timer with a pomodoro mode and a 60-minute deep session. Rest
  is earned from focused time, 20% of it, and each session is saved against the
  goal you were working on.
- **Progress** - this week's completion, your streak, and goal and habit
  progress, as charts.
- **Categories** - make your own, with your own colour.

**Wafra: your money**

One month at a time, in 13 sections behind the ten tabs at the top: overview,
dashboard, report, income, expenses, budget, yearly, savings, net, debts,
bills, accounts and export. Add an expense and watch the month's
balance and the budget bar move. Export copies your transactions as CSV.

**Forma: your training**

A workout system with a month plan, today's workout, gym visits, body
check-ins and an exercise library with images for each movement. A missed
workout asks what to do with it instead of disappearing.

**Khitami: your Quran reading**

A khatmah plan with a target, the surahs you have read, and a review list for
what you want to come back to. Khitami is Arabic-first, so it runs in Arabic
even while the rest of the app is in English.

**Plans and settings**

Plans shows what each module will cost. Everything is free now; when the app
reaches Google Play, Khatwa and Khitami stay free and Wafra and Forma become
$5 a year each. Settings switches the whole app between Arabic, English,
Spanish, French and German, and between light and dark. Arabic flips the
layout direction, not just the words. The theme itself is the moon in the top
bar, on the phone and in the wide layout alike.

The three screens below are the Quran reader, the plans page and settings:

| Khitami | Plans | Settings |
| --- | --- | --- |
| <img src="screens/khitami.png" width="240" alt="Khitami"> | <img src="screens/plans.png" width="240" alt="Plans"> | <img src="screens/settings.png" width="240" alt="Settings"> |

## In a browser window

The phone layout is the shipped layout, and the demo opens in it. Widen the
window past 1100 pixels and the app adds the sidebar and the wide top bar; past
1200 it puts the notebook beside Today and splits Wafra and Forma into two
columns. This is the same demo in a 1400 pixel window:

| The demo in a wide window |
| --- |
| <img src="screens/web-wide.png" width="900" alt="The demo in a wide browser window"> |

## The Arabic layout

The app is built Arabic first, so Arabic is not a translation layer. The
sidebar, cards and charts mirror, and digits follow the language. Today and
Wafra in Arabic:

| Today | Wafra |
| --- | --- |
| <img src="screens/today-ar.png" width="240" alt="Today in Arabic"> | <img src="screens/wafra-ar.png" width="240" alt="Wafra in Arabic"> |

## How this bundle is built and deployed

The bundle is built from the app repository, not from this one:

```
flutter build web --release --dart-define=DEMO_BUILD=true \
  --base-href /tanzeemli-app-demo/
```

`DEMO_BUILD=true` is what turns on the sample data and the demo package name.
`--base-href` has to match the path GitHub Pages serves this repository at.
Built with `/` instead, the page loads its own scripts from the wrong place and
shows a blank screen; that happened once here and the flag is the fix. After
the build, `flutter_bootstrap.js` is pointed at the bundled CanvasKit copy
instead of the Google CDN, so the demo does not depend on a third party to
render.

The output is committed to the `main` branch of this repository and GitHub
Pages serves it as plain static files. There is no build step on the server, no
API and no database.

## Running it locally

Serve the folder over HTTP; opening `index.html` from the filesystem will not
work. Because the bundle was built for `/tanzeemli-app-demo/`, serve it under
that path:

```
mkdir -p /tmp/demo/tanzeemli-app-demo
cp -r ./* /tmp/demo/tanzeemli-app-demo/
python3 -m http.server 8000 --directory /tmp/demo
```

Then open <http://localhost:8000/tanzeemli-app-demo/>. For a build that runs at
the root of a local server, rebuild with `--base-href /`.

## Where the real app lives

Tanzeemli is built for Android, Windows and web. It is not on a store yet.

- **Android** - demo APK in the app repository, installs as a separate app
  (`com.tanzeemli.tanzeemli.demo`) and never touches a normal install's data.
- **Windows** - built in CI, unsigned, so Windows shows a SmartScreen warning
  on first launch (More info, then Run anyway).
- **iOS and sync** - not built. Data stays on the device; there is no account.

The app repository is private for now. Questions about the app go to
Tanzeemli.

---

Sample data only. Nothing you do here is sent anywhere.
