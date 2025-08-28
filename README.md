# xremap-german-keyboard

This is a simple key remapping configuration file for Linux that maps  
**Left Ctrl + Left Alt** combinations to **AltGr (Right Alt)** combos.  
It allows you to use **Windows-style third layer shortcuts** on German keyboards.  
The config works under **Wayland** and **X11** through [xremap](https://github.com/xremap/xremap).

- *For German instructions see the [Deutsch section](#deutsch) below.*

---

## Compatibility

* Works on **any X11 compositor**
* Works under **Wayland compositors** (KDE, GNOME, Sway, Hyprland, etc.)
* For more information, check: [xremap repository](https://github.com/xremap/xremap)

---

## Installation

### Install Requirements

You need `xremap` installed.  
For that see the official [xremap installation guide](https://github.com/xremap/xremap#installation).

---

### Download the Configuration File

Recommended location:

```
~/.config/xremap/windows-third-layer-compat-map.yml
```

Download via `curl`:

```bash
mkdir -p ~/.config/xremap
curl -o ~/.config/xremap/windows-third-layer-compat-map.yml \
    https://codeberg.org/marvin1099/xremap-german-keyboard/raw/branch/main/windows-third-layer-compat-map.yml
```

[Or click here, download it manually](https://codeberg.org/marvin1099/xremap-german-keyboard/src/branch/main/windows-third-layer-copat-map.yml) and place the file in `~/.config/xremap/`.

---

## First Time Setup

Since `xremap` needs low-level input access, follow this guide to run it without `sudo`:
- [Running xremap without sudo](https://github.com/xremap/xremap?tab=readme-ov-file#running-xremap-without-sudo)

---

## Running

### Run for first tests

Run the following:
```bash
xremap ~/.config/xremap/windows-third-layer-compat-map.yml
```

If the mappings work correctly, continue to autostart setup.

---

### Add to autostart (recommended)

You can autostart `xremap` using a `.desktop` file in
`~/.config/autostart/`.

#### Generate automatically

Run the following:
```bash
mkdir -p ~/.config/autostart
cat > ~/.config/autostart/xremap.desktop << 'EOF'
[Desktop Entry]
Type=Application
Exec=xremap ~/.config/xremap/windows-third-layer-compat-map.yml
Hidden=false
NoDisplay=false
X-GNOME-Autostart-enabled=true
Name=Xremap Key Remapper
Comment=Enable Ctrl+Alt as AltGr mappings
EOF
```

#### Or create manually

Create a file at:

```
~/.config/autostart/xremap.desktop
```

with the following content:

```ini
[Desktop Entry]
Type=Application
Exec=xremap ~/.config/xremap/windows-third-layer-compat-map.yml
Hidden=false
NoDisplay=false
X-GNOME-Autostart-enabled=true
Name=Xremap Key Remapper
Comment=Enable Ctrl+Alt as AltGr mappings
```

Now `xremap` will start automatically on login.

---

## Mapped Combinations

| Keys (Press)               | Mapped To           | Output Symbol |
| -------------------------- | ------------------- | ------------- |
| Ctrl+Alt+Q                 | AltGr+Q             | `@`           |
| Ctrl+Alt+E                 | AltGr+E             | `€`           |
| Ctrl+Alt+M                 | AltGr+M             | `µ`           |
| Ctrl+Alt+1                 | AltGr+1             | `¹`           |
| Ctrl+Alt+2                 | AltGr+2             | `²`           |
| Ctrl+Alt+3                 | AltGr+3             | `³`           |
| Ctrl+Alt+4                 | AltGr+4             | `¼`           |
| Ctrl+Alt+5                 | AltGr+5             | `½`           |
| Ctrl+Alt+6                 | AltGr+6             | `¬`           |
| Ctrl+Alt+7                 | AltGr+7             | `{`           |
| Ctrl+Alt+8                 | AltGr+8             | `[`           |
| Ctrl+Alt+9                 | AltGr+9             | `]`           |
| Ctrl+Alt+0                 | AltGr+0             | `}`           |
| Ctrl+Alt+Less              | AltGr+Less          | `\|`          |
| Ctrl+Alt+ß                 | AltGr+ß             | `\`           |
| Ctrl+Alt+plus              | AltGr+plus          | `~`           |
| Ctrl+Alt+Grave             | AltGr+Grave         | `` ` ``       |


**Important:** In the configuration file we use **raw key names** as required by xremap.  
On German keyboard layouts, the **physical keys** are displayed differently:

* The key labeled `"<"` (called `"Less"` in xremap) is actually `KEY_102ND`
* The key labeled `"ß"` is actually `KEY_MINUS`
* The key labeled `"+"` (called `"Plus"` in xremap) is actually `KEY_RIGHTBRACE`

---

If you want, I can **also add this directly as a small “Key Naming Notes / Hinweise zu Tastennamen” section** at the bottom of your README, so it’s right next to the mapping table and clearly visible. Do you want me to do that?


---

# Deutsch

Dies ist eine einfache **xremap**-Konfigurationsdatei für Linux, die  
**Linke Strg + Linke Alt** Kombinationen auf **AltGr (Rechte Alt)** Kombinationen abbildet.
Sie ermöglicht die Nutzung von **Windows-ähnlichen Dritt-Ebenen-Kurzbefehlen**  
auf einer deutschen Tastatur unter **Wayland** und **X11**.

*For English instructions see the [English section](#xremap-german-keyboard) above.*

---

## Kompatibilität

* Funktioniert auf **allen X11 Compositors**
* Funktioniert unter **Wayland Compositors** (KDE, GNOME, Sway, Hyprland, etc.)
* Weitere Informationen: [xremap repository](https://github.com/xremap/xremap)

---

## Installation

### Anforderungen

`xremap` muss installiert sein.  
Weitere Informationen: [xremap Installationsanleitung](https://github.com/xremap/xremap#installation)

---

### Konfigurationsdatei herunterladen

Empfohlener Speicherort:

```
~/.config/xremap/windows-third-layer-compat-map.yml
```

Mit `curl` herunterladen:

```bash
mkdir -p ~/.config/xremap
curl -o ~/.config/xremap/windows-third-layer-compat-map.yml \
    https://codeberg.org/marvin1099/xremap-german-keyboard/raw/branch/main/windows-third-layer-compat-map.yml
```

[Oder klick hier, lade es manuell herunter](https://codeberg.org/marvin1099/xremap-german-keyboard/src/branch/main/windows-third-layer-compat-map.yml) und lege es in `~/.config/xremap/` ab.

---

## Erste Schritte

Da `xremap` Zugriff auf Eingabegeräte benötigt, erklärt diese Anleitung erklärt wie es **ohne sudo** geht:

* [xremap ohne sudo ausführen](https://github.com/xremap/xremap?tab=readme-ov-file#running-xremap-without-sudo)

---

## Ausführen

### Für erste Tests

Führe folgenden Befehl aus:
```bash
xremap ~/.config/xremap/windows-third-layer-compat-map.yml
```

Wenn die Belegung korrekt funktioniert, fortfahren mit Autostart.

---

### Autostart hinzufügen (empfohlen)

Verwenden Sie eine `.desktop` Datei in `~/.config/autostart/`.

#### Automatisch generieren

Führe folgende Befehle aus:
```bash
mkdir -p ~/.config/autostart
cat > ~/.config/autostart/xremap.desktop << 'EOF'
[Desktop Entry]
Type=Application
Exec=xremap ~/.config/xremap/windows-third-layer-compat-map.yml
Hidden=false
NoDisplay=false
X-GNOME-Autostart-enabled=true
Name=Xremap Tastenbelegung
Comment=Aktiviert Ctrl+Alt als AltGr
EOF
```

#### Oder manuell erstellen

Datei anlegen:

```
~/.config/autostart/xremap.desktop
```

mit folgendem Inhalt:

```ini
[Desktop Entry]
Type=Application
Exec=xremap ~/.config/xremap/windows-third-layer-compat-map.yml
Hidden=false
NoDisplay=false
X-GNOME-Autostart-enabled=true
Name=Xremap Tastenbelegung
Comment=Aktiviert Ctrl+Alt als AltGr
```

---

## Belegte Kombinationen

| Tasten (Drücken) | Belegt für  | Symbol  |
| ---------------- | ----------- | ------- |
| Ctrl+Alt+Q       | AltGr+Q     | `@`     |
| Ctrl+Alt+E       | AltGr+E     | `€`     |
| Ctrl+Alt+M       | AltGr+M     | `µ`     |
| Ctrl+Alt+1       | AltGr+1     | `¹`     |
| Ctrl+Alt+2       | AltGr+2     | `²`     |
| Ctrl+Alt+3       | AltGr+3     | `³`     |
| Ctrl+Alt+4       | AltGr+4     | `¼`     |
| Ctrl+Alt+5       | AltGr+5     | `½`     |
| Ctrl+Alt+6       | AltGr+6     | `¬`     |
| Ctrl+Alt+7       | AltGr+7     | `{`     |
| Ctrl+Alt+8       | AltGr+8     | `[`     |
| Ctrl+Alt+9       | AltGr+9     | `]`     |
| Ctrl+Alt+0       | AltGr+0     | `}`     |
| Ctrl+Alt+Less    | AltGr+Less  | `\|`    |
| Ctrl+Alt+ß       | AltGr+ß     | `\`     |
| Ctrl+Alt+Plus    | AltGr+Plus  | `~`     |
| Ctrl+Alt+Grave   | AltGr+Grave | `` ` `` |

**Wichtig:** In der Konfigurationsdatei werden die **rohen Tastennamen** verwendet, wie von xremap gefordert.  
Auf deutschen Tastaturlayouts sehen die **physisch beschrifteten Tasten** jedoch anders aus:

* Die Taste mit der Beschriftung `"<"` (in xremap `"Less"`) ist tatsächlich `KEY_102ND`
* Die Taste mit der Beschriftung `"ß"` ist tatsächlich `KEY_MINUS`
* Die Taste mit der Beschriftung `"+"` (in xremap `"Plus"`) ist tatsächlich `KEY_RIGHTBRACE`

---
