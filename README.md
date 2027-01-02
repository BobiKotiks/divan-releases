# Divan

**[Download version 0.1.20](https://github.com/BobiKotiks/divan-releases/raw/main/Divan.zip)**

Turns a Windows PC next to your TV into a console. Games, videos, the browser and Windows itself, all from a gamepad.

## Install

1. Unzip the folder where it will stay, for example in Documents. Avoid Program Files, or Divan won't be able to update itself.
2. Run `divan.exe`. Windows will warn about an unknown publisher: choose **More info → Run anyway**. Divan doesn't have a paid
   signing certificate yet, so Windows doesn't recognise it.
3. Installed games from Steam, Epic, Battle.net, EA, Ubisoft, GOG and Xbox appear by themselves. Press **Y** to add anything else.

Divan is in English by default. Russian is in **Settings → System → Language**.

## Controls

| Button | What it does |
|---|---|
| **A** | Play or select |
| **B** | Back |
| **X** | Options for the selected game |
| **Y** | Add a game, an app or a website |
| **Menu** | Settings, power and open windows |
| **LB / RB** | Switch between Home, Steam and Videos |
| **Xbox or PS button** | Divan's menu over any game. Also opens Divan when it's closed |

No such button? Hold **View + Menu**.

## What you can do

**Games.** Press A and Divan opens the launcher, presses Play for you and keeps the launcher out of sight. While the menu is open,
the game is paused. Online games and games with anti-cheat keep running. To keep a game running, go to
**X → More → Launch → Pause while the menu is open**. If one game has two launchers, go to
**X → More → Start with**.

**Notifications.** Messages from your apps show up as a small card in the corner, even over a game, and collect under the bell in the
menu. Press the Xbox button while a card is visible to open the list. Windows pop-ups stay quiet while Divan is open and come back when you
exit. Choose what each app may show, or turn it all off, in **Settings → Notifications**. Texts never leave your PC and aren't logged.

**Steam.** All the games you own, including the ones you haven't installed. Press **Y** to search both your library and the Steam store, with prices and discounts. Install them with the gamepad and watch the progress on the
tile. The store opens in Steam's Big Picture.

**Videos.** Divan looks in your Videos and Downloads folders, and you can add more with **Menu**. Get
[VLC](https://www.videolan.org/vlc/) for pause, seeking, subtitles and resuming where you stopped.

**Browser and apps.** The left stick moves the cursor and A clicks. **Y** opens the keyboard. To copy text, hold **A** and drag over it, then
press **Menu** and **A**.

## Taking a break

- **Power → Turn off the screen**: the PC keeps running and any gamepad button brings the picture back.
- **Power → Sleep**: the PC sleeps. Not every gamepad can wake it, so you may need the keyboard, the mouse or the power button.

Save your game before either one. Pausing and sleep are still being tested.

## Updates

Divan updates itself when it's on the home screen and hasn't been touched for two minutes. If a new version doesn't start, the previous one
comes back. To turn this off, go to **Settings → System → Automatic updates**.

## Uninstall

1. Turn off **Settings → Startup and sleep → Start with Windows**.
2. Turn off **Settings → Gamepad → Xbox or PS button starts Divan**. This removes the small background helper, `divan-button.exe`.
3. Press **Menu**, choose **Exit Divan** and delete the folder.

## Something broke?

Send `divan.log`, `divan.old.log` and `crash.log` from Divan's folder and say what you were doing. The logs are in Russian and contain the
names of your games and windows, and text from launcher windows, so check them for anything private first.
