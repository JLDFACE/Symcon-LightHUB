# LightHUB – IP-Symcon-Modul

Bindet [LightHUB](https://github.com/facegmbh/LightHUB) (FACE GmbH) in IP-Symcon ein: jeder
LightHUB-Player wird ein Gerät mit Variablen, KNX-Anbindung und skriptbaren Funktionen für
Automationen. LightHUB selbst spielt aufgezeichnete Art-Net-Lichtstimmungen (z. B. aus Madrix)
autark ab und läuft auf einem Catan C1, einer Synology oder als Windows-Dienst.

> **Umbenannt 09/2026:** vormals „Art-Net DMX Player“ (Repo `Symcon-ArtNetPlayer`, GitHub leitet
> weiter). **GUIDs, Klassennamen und die Funktions-Präfixe `ANP_`/`ANPP_` sind unverändert** –
> bestehende Instanzen, Skripte und Ereignisse laufen nach dem Update ohne Anpassung weiter.

## Voraussetzungen

- IP-Symcon ab 6.0
- LightHUB (mit Anmeldung) **oder** der Vorgänger Art-Net DMX Player 1.x (ohne Anmeldung)

## Installation / Update

*Kern-Instanzen → Modules* bzw. Module-Verwaltung: `https://github.com/JLDFACE/Symcon-LightHUB`
hinzufügen. Update: `MC_RevertModule` → `MC_UpdateModule` → `MC_ReloadModule`.

## Aufbau

```
Madrix / Art-Net-Quelle ──Aufnahme──▶ LightHUB ──Art-Net / RS485──▶ LED-Nodes, Leuchten
                                        ▲
                                        │ REST (HTTP, Basic Auth)
IP-Symcon: LightHUB Controller ──┬── LightHUB Player (je Player eine Instanz)
                                 ├── LightHUB Cue-Liste (je freie Cue-Liste eine Instanz)
                                 └── …          ▲ KNX · WebFront · Skripte · Melder
```

| Modul | Präfix | Rolle |
|---|---|---|
| LightHUB **Controller** | `ANP` | Verbindung zu LightHUB (Host, Port, Anmeldung), Status-Abfrage, Player-Discovery |
| LightHUB **Player** | `ANPP` | je LightHUB-Player eine Geräte-Instanz mit Variablen, KNX, Funktionen |
| LightHUB **Cue-Liste** | `LHC` | je freie Cue-Liste eine Instanz: Go, Zurück, Release, Stopp, Cue-Auswahl, Master, KNX |

GUIDs: Controller `{AE7C1A00-0001-47AE-B000-0000000000C1}` · Player
`{AE7C1A00-0002-47AE-B000-0000000000D2}` · Cue-Liste `{AE7C1A00-0004-47AE-B000-0000000000F4}` ·
Datenschnittstelle `{AE7C1A00-0003-47AE-B000-0000000000E3}`.

LightHUB läuft autark weiter, auch wenn Symcon neu startet; Aufnahmen und Einstellungen liegen in LightHUB.

## Einrichtung

1. **Konto in LightHUB anlegen** (Web-Oberfläche → *Benutzer*), z. B. `symcon`, mit Rolle
   **Automation** – siehe [Rechte](#rechte-in-lighthub).
2. Instanz **LightHUB Controller** anlegen: Host (IP von LightHUB; läuft LightHUB auf demselben
   Catan: `127.0.0.1`), Port (Standard 8000), **Benutzer/Passwort**, Abfrage-Intervall (z. B. 3 s).
   Für den alten Art-Net DMX Player 1.x Benutzer leer lassen – eingetragene Zugangsdaten stören
   ihn aber nicht, das Modul kann also **vor** einem Umstieg aktualisiert werden.
3. Im Controller **„Fehlende Player-Instanzen anlegen“** – je LightHUB-Player eine verbundene Instanz.
4. In jeder Player-Instanz **Player-ID**, **On-/Off-Programm**, Fade-Zeiten und optional KNX setzen.
5. Für Cue-Listen im Controller **„Fehlende Cue-Listen-Instanzen anlegen“** – siehe [Cue-Listen](#cue-listen).

## Rechte in LightHUB

Das Modul ruft diese LightHUB-Funktionen auf:

| Aufruf | Wofür | Recht in LightHUB |
|---|---|---|
| `GET /status`, `GET /player/{id}/programs`, `GET /cuelists` | Zustand, Programmliste, Cue-Namen | Ansehen (jedes Konto) |
| `POST /player/{id}/play`, `play_off`, `on`, `off`, `stop`, `pause` | Szenen, Ein/Aus | Bedienen |
| `POST /player/{id}/master`, `/group`, `/dim` | Helligkeit, Gruppen-Dimmer, Rel. Dimmen | Bedienen |
| `POST /playbacks/{id}/go`, `back`, `release`, `stop`, `master` | Cue-Listen bedienen | Bedienen |
| `POST /player/{id}/config` | Fade-Zeiten der Instanz übertragen, Loop schalten | Player einstellen |

Das Konto für Symcon daher mit Rolle **Automation** anlegen (Bedienen + Player einstellen). Mit
*Bediener* funktioniert alles außer dem Übertragen der Fade-Zeiten und dem Loop-Schalter.
Ist das Konto in LightHUB auf bestimmte Player oder Cue-Listen **beschränkt** (Bereich), sieht und
bedient Symcon nur diese – die Discovery im Controller legt dann auch nur diese an.

Ältere LightHUB-Versionen (vor 09/2026) kennen nur *Admin* und *User*: dort Rolle **Admin** nehmen;
die Cue-Auswahl zeigt mit *User* „Cue 1“, „Cue 2“ … statt der Namen.

## Variablen der Player-Instanz

| Variable | Ident | Typ | Funktion |
|---|---|---|---|
| Ein/Aus | `Power` | Bool | schaltet über On-/Off-Programm |
| Master | `Master` | 0–100 % | Gesamthelligkeit |
| Speed | `Speed` | 10–400 % | Tempo von Aufnahme und Cue-Liste des Players (100 = Original; Fades bleiben) |
| Farbe 1 … n | `Color{n}` | Farbe (`~HexColor`) | Player-Farben – Platzhalter wie *Global Colors* in MADRIX: Cues/Effekte mit „Farbe n“ und umgefärbte Aufnahmen wechseln weich (auto angelegt, Anzahl in LightHUB) |
| Farbwechsel | `ColorFade` | 0–10 s | Überblendzeit beim Ändern einer Farbe (Standard 0,5 s; 0 = sofort) |
| Umfärben | `Recolor` | aus / 3 Platzhalter / Einfärben | Aufnahme umfärben: *3 Platzhalter* = in MADRIX mit Global Color 1/2/3 = Rot/Grün/Blau aufnehmen; *Einfärben* = Farbton aus Farbe 1 |
| Programm | `Program` | Auswahl | Szene direkt wählen |
| Position | `Position` | 0–100 % | Wiedergabe-Fortschritt (Anzeige) |
| Loop | `Loop` | Bool | Loop des aktuellen Programms |
| Gruppe … | `Grp{id}` | 0–100 % | je Gruppe ein Dimmer (auto angelegt/entfernt) |

**Verhalten:**
- *Helligkeit schaltet ein* — Master > 0 % schaltet einen ausgeschalteten Player ein (auch während die Aus-Szene läuft).
- *Aus über die Aus-Szene* — Ausschalten spielt das Off-Programm einmal durch und schaltet am Ende wirklich aus,
  **aber nur von der On-Szene aus**. Auf anderen Szenen (z. B. „TV") → direkt aus.

## KNX-Anbindung (je Instanz)

| Feld | Richtung | DPT | Funktion |
|---|---|---|---|
| Schalten | ein | 1.001 | Ein/Aus über On-/Off-Programm |
| Abs. Dimmen | ein | 5.001 | Master 0–100 % |
| Rel. Dimmen | ein | 3.007 | Heller/dunkler (4-bit): Start beim Drücken, Stopp beim Loslassen |
| Status Dimmwert | aus | 5.001 | aktueller Master (0 wenn aus) |
| Status Ein/Aus | aus | 1.001 | läuft ein Programm? |
| Gruppen-KNX | ein/aus | 5.001 | je Gruppe optional Abs-Dimmen + Status (Liste im Formular) |

**Relatives Dimmen** läuft in LightHUB selbst: Symcon schickt nur *Start* (heller/dunkler) und
*Stopp*, LightHUB dimmt dazwischen stufenlos mit jedem Bild – unabhängig von Netz und Symcon-Last.
Die Dimmgeschwindigkeit stellt *Rel. Dimmen: Zeit 0 → 100 %* ein (Standard 5 s). Verhalten wie ein
KNX-Dimmer: aus + heller dimmt von 0 % hoch, aus + dunkler bleibt aus, auf 0 % gedimmt schaltet aus;
das nächste Ein kommt mit der Helligkeit von vor dem Herunterdimmen. Am alten Art-Net DMX Player 1.x
dimmt das Modul automatisch wie bisher in Schritten (*Schritt %* alle 0,7 s).
Die Helligkeitskurve (linear, quadratisch, DALI) wird je Player in LightHUB eingestellt.

> Steuerst du einen Melder über ein **Symcon-Ereignis** (Sonderlogik), verknüpfe ihn **nicht** zusätzlich
> mit „Schalten" der Instanz — sonst doppelte Reaktion.

## Cue-Listen

Cue-Listen legst du in LightHUB unter *Cues* an. Eine Cue-Liste, die einem **Player zugeordnet**
ist, erscheint in dessen Programmauswahl und wird über die Player-Instanz bedient. **Freie
Cue-Listen** (keinem Player zugeordnet) bekommen eine eigene Instanz *LightHUB Cue-Liste*: im
Controller zeigt die Liste *Cue-Listen im Tool* alle Cue-Listen, der Button legt die fehlenden
freien an (Name aus LightHUB, Cue-Listen-ID gesetzt).

| Variable | Ident | Typ | Funktion |
|---|---|---|---|
| Steuerung | `Action` | Knöpfe | Go · Zurück · Release · Stopp |
| Läuft | `Running` | Bool | Ein = Go (wenn sie nicht schon läuft), Aus = Release |
| Cue | `Cue` | Auswahl | aktueller Cue; Auswahl springt direkt dorthin (0 = keiner) |
| Aktueller Cue | `CueName` | Text | Name des laufenden Cues |
| Nächster Cue | `NextName` | Text | was das nächste Go bringt |
| Master | `Master` | 0–100 % | Helligkeit der Cue-Liste |

*Release* blendet mit der Release-Zeit der Cue-Liste aus, *Stopp* schaltet sofort aus. Am Ende einer
Liste ohne Loop bleibt Go auf dem letzten Cue stehen. Fehler (z. B. Liste ohne Cues, Cue-Nummer zu
groß) stehen im Debug der Instanz.

**KNX je Cue-Liste:** *Go* und *Zurück* (Bool, nur die 1 zählt – passt zu Tastern), *Schalten*
(Ein = Go, Aus = Release), *Master* (0–100 %) sowie die Status *läuft* (DPT 1.001), *Master %*
(DPT 5.001) und *Cue-Nummer* (Integer, 0 = keiner).

## Disco-/DJ-Aufbau (FACE-Standard)

So bauen wir Disco- und DJ-Anlagen immer auf (Muster seit Arnolds Hof, 12/2026). Die Bau-Skripte in LightHUB
liegen im Repo *artnet-player* unter `tools/disco-muster/`. Die Ebenen sind **getrennt wählbar und frei
kombinierbar**, alle Effekte laufen **am Tap** (Taktgeber in LightHUB).

| Ebene | In LightHUB | In Symcon |
|---|---|---|
| **Bewegung** | Programme (Cue-Listen) am Player der Moving Lights: Kreis, Kreis versetzt, Tilt Welle, Tilt Gegenlauf, Fächer, Acht, Statisch. Pan/Tilt relativ um das Positions-Preset „Center“, dazu **Grundfarbe Farbe 1/2 über Kreuz** | Player-Instanz (z. B. „Washer“): Programmauswahl, Ein/Aus |
| **Farbwahl** | Player-Farbe 1 und 2 des Moving-Light-Players | Variablen *Farbe 1*, *Farbe 2* der Player-Instanz (`~HexColor`), *Farbwechsel* = Überblendzeit beim Umstellen (Disco: 0–0,5 s) |
| **Farbe** | 4 freie Listen, Priorität *hoch*, Exklusiv-Gruppe „Farbe …“: *Farbe 1* (statisch), *Chaser* (hart je Beat), *Fade* (weich je Beat), *RGB* (Regenbogen je Takt) | je Liste eine Instanz *LightHUB Cue-Liste*, Taste = Variable *Läuft* |
| **Helligkeit** | „Voll“ (normal) + Chaser als einzelne Listen, Priorität *hoch*, Exklusiv-Gruppe „Chaser“: Puls, Puls Lauf, Lauflicht, 2er Chaser, Gegentakt, Zufall | je Liste eine Instanz, *Läuft*; *Master* der Instanz „Voll“ = Grundhelligkeit, jeder Chaser hat seinen eigenen *Master* |
| **Zoom** | eigene Listen, Priorität *hoch* | je Liste eine Instanz |
| **Strobe** | Flash-Liste, Priorität *super*, nur Moving Lights, ohne Fade | Instanz, als Tipptaste: Drücken = *Läuft* Ein, Loslassen = Aus |
| **LED-Streifen/Vorhang** | eigener Player, Programme Farbe 1 / Chaser / Fade / RGB | Player-Instanz (z. B. „Vorhang“), Programmauswahl, Farbe 1/2 |

**Regeln für die Symcon-Seite**

- **Jede Funktion ist eine eigene Cue-Liste** – also eine eigene Instanz und eine eigene Taste in IPSView. Nie
  mehrere Looks als Cues in einer Liste über `LHC_GoCue` bedienen.
- **Gegenseitig ausschließen macht LightHUB** (Exklusiv-Gruppe, ab LightHUB 2.2): *Läuft* = Ein auf „2er Chaser“
  lässt „Puls“ sofort los. In Symcon nichts selbst abschalten; der Status der anderen Instanz folgt beim nächsten
  Abgleich.
- **Nochmal tippen = aus**: Taste in IPSView auf *Läuft* umschalten (Ein/Aus). Ohne gewählte Farbe zeigen die
  Moving Lights die Grundfarbe 1/2.
- **Cue-Listen-IDs bleiben stabil**: In LightHUB Listen nur überschreiben, nicht löschen und neu anlegen – sonst
  zeigt die *Cue-Listen-ID* der Instanz ins Leere. Nach einem Umbau im Controller *Cue-Listen im Tool* prüfen und
  mit dem Button die fehlenden Instanzen anlegen; verwaiste Instanzen löschen und IPSView neu verknüpfen.
- **Tempo** kommt vom Tap in LightHUB (Dashboard „DJ“, Taste *Tap*). Der Speed-Master der Player wirkt nicht auf
  Effekte, die am Tap hängen.
- **IPSView-Seite DJ** (iPad quer) in dieser Reihenfolge: Bewegungsprogramme + Ein/Aus · Farbwahl Farbe 1/2 ·
  Farbe (4 Tasten) · Chaser (Voll + 6 Tasten) · Strobe (groß, Tipptaste) · Zoom · Vorhang (Programme, Farbwahl).

## Funktionsreferenz

`$id` = Instanz-ID der Player-Instanz.

| Funktion | Wirkung |
|---|---|
| `ANPP_On($id)` | Ein über On-Programm |
| `ANPP_Off($id)` | Aus über die Aus-Szene (nur von On-Szene, sonst direkt aus) |
| `ANPP_TurnOff($id)` | sofort aus, ohne Aus-Szene |
| `ANPP_PlayProgram($id, "Name")` | Programm/Szene starten |
| `ANPP_PlayProgramOff($id, "Name")` | Programm als Aus-Szene: einmal durch, dann echtes Aus |
| `ANPP_SetMasterValue($id, 0..100)` | Helligkeit (schaltet bei >0 ein) |
| `ANPP_SetSpeed($id, 10..400)` | Speed-Master in % (100 = Originaltempo), ohne Sprung |
| `ANPP_SetColor($id, n, 0xFF8800)` · `ANPP_SetColorHex($id, n, "#ff8800")` | Player-Farbe n setzen |
| `ANPP_SetRecolor($id, 0..2)` | Umfärben: 0 aus, 1 drei Platzhalter, 2 einfärben |
| `ANPP_SetColorFade($id, 2.0)` | Überblendzeit der Farbwechsel in s (0–10) |
| `ANPP_StartDim($id, true/false)` | heller/dunkler dimmen, bis `ANPP_StopDim` (z. B. für Taster am iPad) |
| `ANPP_StopDim($id)` | Dimmen anhalten (bei 0 % aus) |
| `ANPP_Stop($id)` | Wiedergabe anhalten |
| `ANPP_Refresh($id)` | Status sofort neu holen |
| `ANP_SyncPlayers($ctrlId)` | fehlende Player-Instanzen anlegen |
| `ANP_SyncCuelists($ctrlId)` | fehlende Instanzen für freie Cue-Listen anlegen |
| `ANP_GetStatus($ctrlId)` | komplettes `/status` als JSON-String |

Cue-Listen (`$id` = Instanz-ID der Cue-Listen-Instanz):

| Funktion | Wirkung |
|---|---|
| `LHC_Go($id)` | nächster Cue |
| `LHC_GoCue($id, 3)` | Cue 3 direkt anfahren |
| `LHC_Back($id)` | vorheriger Cue |
| `LHC_Release($id)` | ausblenden (Release-Zeit der Cue-Liste) |
| `LHC_Stop($id)` | sofort aus |
| `LHC_SetMasterValue($id, 0..100)` | Helligkeit der Cue-Liste |
| `LHC_Refresh($id)` | Status sofort neu holen |

## Automations-Rezepte

Bewegungsmelder mit Kontext (Beamer an → TV):

```php
if (GetValueBoolean($_IPS['VARIABLE'])) {              // BWM ausgelöst
    if (GetValueBoolean($beamer)) ANPP_PlayProgram($player, "TV");
    else                         ANPP_On($player);
} else {
    if (GetValueFormatted($progVar) === "TV") ANPP_TurnOff($player);
    else                                      ANPP_Off($player);
}
```

Treppe mit Laufrichtung (je Melder ein Ereignis, hier „unten" → startet „Unten An"):

```php
if (GetValueBoolean($_IPS['VARIABLE'])) {
    $cur = GetValueFormatted($progVar);
    $ausSzene = ($cur === "Unten Aus" || $cur === "Oben Aus");
    if (!GetValueBoolean($powerVar) || $ausSzene) ANPP_PlayProgram($player, "Unten An");
} else {                                               // erst wenn BEIDE Melder ruhig
    if (!GetValueBoolean($bwmU) && !GetValueBoolean($bwmO) && GetValueBoolean($powerVar)) {
        $cur = GetValueFormatted($progVar);
        if     ($cur === "Unten An") ANPP_PlayProgramOff($player, "Unten Aus");
        elseif ($cur === "Oben An")  ANPP_PlayProgramOff($player, "Oben Aus");
    }
}
```

Tag/Nacht + Lux-Schwelle (Einstellwerte als Variablen an der Instanz anlegen):

```php
$istTag = GetValueBoolean($tagNacht);
if ($istTag && GetValueFloat($luxVar) > GetValueFloat($schwelle)) return; // hell genug → nichts
ANPP_PlayProgram($player, "An");
ANPP_SetMasterValue($player, (int)GetValue($istTag ? $vTagHell : $vNachtHell));
```

## Versionen

| Build | Änderung |
|---|---|
| 109 | Variable *Farbwechsel* (Überblendzeit 0–10 s) und `ANPP_SetColorFade` |
| 108 | Player-Farben *Farbe 1 … n* (`~HexColor`) und *Umfärben*, `ANPP_SetColor`/`SetColorHex`/`SetRecolor` – braucht LightHUB mit Player-Farben |
| 107 | Variable *Speed* (Speed-Master je Player, 10–400 %), `ANPP_SetSpeed` – braucht LightHUB mit Speed-Master |
| 106 | Hinweise auf die LightHUB-Rolle *Automation* (Rechteverwaltung); Bereiche je Konto werden beachtet |
| 105 | Neues Modul *LightHUB Cue-Liste* für freie Cue-Listen (Go/Zurück/Release/Stopp, Cue-Auswahl, Master, KNX); Cue-Listen-Discovery im Controller |
| 104 | Rel. Dimmen als Start/Stopp in LightHUB (stufenlos, Zeit einstellbar), `ANPP_StartDim`/`ANPP_StopDim`; Schritte nur noch am alten Player |
| 103 | Umbenennung in LightHUB (Anzeige); GUIDs/Präfixe unverändert |
| 102 | Anmeldung an LightHUB (Benutzer/Passwort im Controller), Status „Anmeldung abgelehnt“ |
| 101 | Art-Net DMX Player 1.x: Controller, Player, KNX, Gruppen-Dimmer, Aus-Szenen |

## Fehlersuche

| Symptom | Lösung |
|---|---|
| Controller: „Anmeldung abgelehnt" | Benutzer/Passwort des LightHUB-Kontos prüfen; nach 10 Fehlversuchen ist die IP 15 min gesperrt |
| „Datenfluss inkompatibel" | Controller-Verbindung prüfen; Instanzen über den Controller-Button anlegen |
| Licht geht nicht aus | Off-Programm sollte schwarz enden; sonst greift der Blackout-Tail; „einfach aus" = `ANPP_TurnOff` |
| Bewegung schaltet doppelt | Melder ist gleichzeitig an „Schalten" *und* in einem Ereignis — einen entfernen |
| Tagsüber geht nichts an | Lux über Tag-Schwelle (beabsichtigt) — Schwelle anpassen |
| Kein Art-Net am Node | Ziel-IP prüfen (Broadcast vs. Node-IP), Host-Networking aktiv? |

---

© FACE GmbH · Am Bahnhof 5 · 48455 Bad Bentheim · info@face-gmbh.com · face-gmbh.com
