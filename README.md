# Maliit Dark Keyboard

A black theme, a settings window and tablet-mode fixes for the **Maliit on-screen keyboard** on
**KDE Plasma 5.27 (Wayland)**, made for 2-in-1 / convertible touchscreen laptops.

Tested on a Lenovo Yoga 6 13ALC7 with Zorin OS 18.

[Türkçe açıklama aşağıda](#türkçe)

> **See also:** [Plasma Tablet Tweaks](https://github.com/onurhanerk/plasma-tablet-tweaks): swipe in from the screen edge
> to go Back, and auto-rotation that turns the screen once instead of leaving apps half drawn.

## Features

- **Black keyboard** with softly rounded, bordered keys, so every key is easy to see.
- **Settings window** ("Keyboard Appearance"). Open it from the keyboard's language menu (**Settings…**) or from the app menu:
  - colors, border width, corner radius
  - row spacing, key spacing, keyboard height
  - number row on/off (works for every layout)
  - shortcut row on/off
  - word suggestions (suggestion bar) on/off
  - key click sound on/off and volume
  - typing languages and default typing language
  - window language (English / Türkçe)
- **Shortcut row** on top of the keyboard: **Esc · Tab · Fn · Ctrl · Super · Alt · Del · ← ↑ ↓ → · hide keyboard**.
  - Ctrl, Alt, Super and Fn are one-tap modifiers: tap one (a blue line lights up under it), then tap a key. Several can be
    combined, e.g. Ctrl, Alt, T. If Shift is on, it is added too (Shift + ← selects text, Ctrl + Shift + T reopens a tab).
  - **Fn** turns the number row into **F1–F12**, ← → into **Home / End**, ↑ ↓ into **PgUp / PgDn**, Del into **Insert**
    and Esc into **PrtSc**.
  - Tapping **Super** twice presses Super on its own (opens the app menu).
  - Arrows and Del repeat while held.
  - The row is also there in browser address bars, search and e-mail fields, and on the symbols (?123) page.
  - Next to the hide key there is a **key sound on/off** key.
- **Key click sound** that actually plays: a short, deep "tock" with adjustable volume. Maliit's own click (Qt5
  QSoundEffect) makes no sound on PipeWire, so the click is played by `maliit-tus-sunucu`. Holding **Backspace** clicks
  on every deleted character.
- **No accidental hiding:** dragging down on the keys (or between them) no longer slides the keyboard away. Use the hide
  key instead; the keyboard still hides by itself in laptop mode.
- **Readable suggestion bar:** with the extra rows the suggestion text had shrunk to a few pixels; it is now normal size
  and not bold. The settings gear on the emoji key's corner reminds you that holding it opens **Settings…**.
  - These keys are pressed through a small virtual keyboard (`maliit-tus-sunucu`, uinput), so they work in every app and
    trigger system shortcuts too. Maliit's own key path on Wayland can't send Del, F keys or system shortcuts, and Tab
    came out as a letter in some apps.
- **Tablet mode:** the keyboard appears when you fold the screen, and it hides by itself when you go back to laptop mode.
- **Dock fix:** on a touchscreen the pointer stays where you last tapped. That is usually the Enter key, right above the dock,
  so a dock such as Latte Dock stayed visible over the window. When the keyboard closes in tablet mode, the pointer is now
  moved to the middle of the screen.
- **Latte Dock zoom off in tablet mode:** a finger tap left the tapped icon zoomed (touch never sends a "pointer left"), and
  the oversized icon could get cut off and look like it vanished. The parabolic zoom is now switched off in tablet mode and
  restored in laptop mode (Latte restarts for a couple of seconds on each switch).
- **Working "Settings…" button:** Maliit's own Settings menu entry did nothing on the desktop. It now opens the settings window.
- The screen-rotation animation is turned off, so rotation happens instantly.

## Install

Open a terminal (for example Konsole) and run:

```sh
sudo apt install git
git clone https://github.com/onurhanerk/maliit-dark-keyboard.git
cd maliit-dark-keyboard
./install.sh
```

The installer asks for your password to install the required packages. When it finishes, **log out and log back in**.

To update, run this in the same folder:

```sh
git pull
./install.sh
```

Your color settings are kept.

## Uninstall

```sh
./uninstall.sh
```

## Requirements

- KDE Plasma 5.27, Wayland session
- A Debian / Ubuntu based distribution (Zorin OS, Kubuntu, KDE neon, …), 64-bit x86
- Maliit keyboard 2.3 (the installer installs it)

## Installed files

| File | Purpose |
|---|---|
| `~/.local/bin/maliit-keyboard-dark` | Starts Maliit with the dark style and your settings |
| `~/.local/bin/maliit-siyah-ayarlar` | Settings window |
| `~/.local/bin/maliit-rakam-satiri` | Adds the shortcut row and the number row to the keyboard layouts |
| `~/.local/bin/maliit-tus-sunucu` | Presses the shortcut-row keys on a virtual keyboard and plays the key click (user service `maliit-tus`) |
| `/etc/udev/rules.d/70-maliit-uinput.rules` | Lets your session create that virtual keyboard |
| `~/.local/bin/maliit-settings-url` | Sends Maliit's "Settings…" entry to the settings window |
| `~/.local/bin/maliit-tablet-izle` | Watches tablet mode and the keyboard (starts at login) |
| `~/.local/bin/imlec-tasi` | Moves the pointer to a screen position (KWin fake input) |
| `~/.local/share/maliit-siyah/style/` | Key look (QML style) |
| `~/.config/maliit-siyah/stil.conf` | Your settings |

## Notes

- The shortcut keys listen only on `127.0.0.1` and need a random key stored in `~/.config/maliit-siyah/tus-anahtari`.
- Ctrl + letter combinations are mapped for the Turkish Q layout; on other QWERTY layouts Latin letters work the same way.

- Touch scrolling in Konsole and other Qt apps works with **one finger**. Two-finger scrolling on the touchscreen is not supported.
- Settings take effect when you press **Apply**, which restarts the keyboard through KWin. Do not restart Maliit with
  `pkill`: KWin counts that as a crash, and after 5 crashes it stops starting the keyboard until you log in again.

## License

MIT

---

## Türkçe

KDE Plasma 5.27 (Wayland) için, dokunmatik ekranlı 2'si 1 arada dizüstü bilgisayarlarda Maliit sanal klavyesine siyah tema,
ayar penceresi ve tablet modu düzeltmeleri.

**Özellikler:** yuvarlak köşeli, çerçeveli siyah tuşlar; klavyenin üstünde **kısayol satırı** (Esc, Tab, Fn, Ctrl, Super,
Alt, Del, oklar, klavyeyi gizle; Ctrl/Alt/Super/Fn tek dokunuşla sonraki tuşa uygulanır, Fn ile F1–F12, Home/End,
PgUp/PgDn, Insert ve PrtSc; tarayıcı adres çubuğunda ve semboller sayfasında da görünür); ses seviyesi ayarlanabilen tok
tuş sesi (Sil basılı tutulunca her silmede çalar) ve gizle tuşunun yanında ses aç/kapa tuşu; tuşların üstünden aşağı
kaydırınca klavyenin yanlışlıkla kapanmaması; okunur, kalın olmayan öneri satırı ve ayarlardan kapatılabilmesi; renk, satır/tuş aralığı, klavye yüksekliği, rakam ve kısayol satırı ve yazma
dilleri için ayar penceresi (Türkçe / English); ekran katlanınca açılan, dizüstü moduna dönünce kapanan klavye; klavye
kapandığında dock'un pencerenin üstünde açık kalması sorununa düzeltme; tablet modunda Latte Dock'un büyütme efektini kapatma (dokununca simge büyük kalıyordu); çalışan "Ayarlar…" menüsü; animasyonsuz ekran döndürme.

**Kurulum:** bir terminal aç ve şunları yaz:

```sh
sudo apt install git
git clone https://github.com/onurhanerk/maliit-dark-keyboard.git
cd maliit-dark-keyboard
./install.sh
```

Kurulum bitince oturumu kapatıp yeniden aç. Güncellemek için aynı klasörde `git pull` ve `./install.sh`, kaldırmak için
`./uninstall.sh` yeterli.

**Ayrıca bak:** [Plasma Tablet Tweaks](https://github.com/onurhanerk/plasma-tablet-tweaks): ekranın kenarından içeri
kaydırınca geri gitme ve uygulamaları yarım bırakmayan, ekranı tek seferde döndüren otomatik döndürme. Ayarlar, klavyenin dil menüsündeki **Ayarlar…** ya da uygulama menüsündeki **Klavye Görünümü** ile açılır.
