# mpr121-capacitive-midi

> Instrument MIDI USB tactile DIY : 12 électrodes capacitives (Adafruit MPR121) sur une Adafruit ItsyBitsy 32u4, reconnue comme périphérique MIDI USB.

## À quoi ça sert

Jouer des notes MIDI en touchant des surfaces conductrices (fruits, peinture conductrice, feuilles d'alu…), comme une Makey Makey. Chaque électrode du MPR121 envoie une note : un contact déclenche un *note on* (vélocité 127), le relâchement un *note off*. La LED intégrée s'allume pendant le contact.

Le croquis est adapté de [touch-usb-midi-interface de Bare Conductive](https://github.com/BareConductive/touch-usb-midi-interface).

## Matériel et prérequis

- Adafruit ItsyBitsy 32u4 (ATmega32u4, USB natif).
- Carte Adafruit MPR121 (capteur capacitif 12 voies, I2C), adresse `0x5A`.
- Câblage : I2C (SDA/SCL) entre les deux cartes, sortie IRQ du MPR121 sur la broche **4** de l'ItsyBitsy (`MPR121_INT`).
- Arduino IDE avec :
  - le core [arcore](https://github.com/rkistner/arcore), qui fournit la carte « LeonardoMIDI » et `MIDIUSB` ;
  - les bibliothèques `MPR121` et `MPR121_Datastream` de Bare Conductive ;
  - `Wire` (fournie avec l'IDE).

## Installation

1. Installer le core arcore et les bibliothèques MPR121 de Bare Conductive.
2. Ouvrir `Midi_interface.ino`.
3. Choisir la carte **Outils → Type de carte → LeonardoMIDI (arcore)**.
4. Téléverser.

## Utilisation

- Brancher la carte en USB : elle apparaît comme une interface MIDI dans le DAW ou le logiciel de son.
- Au démarrage, la LED s'allume environ 1 s pendant l'auto-calibration des électrodes (`autoSetElectrodes`). Ne pas toucher les électrodes pendant ce temps.
- Toucher une électrode joue sa note sur le canal MIDI 1 (`CHANNEL = 0`).
- Si le MPR121 n'est pas détecté, la cause est écrite sur le port série (115200 bauds) et le programme s'arrête.

## Configuration

Constantes en tête de `Midi_interface.ino` :

| Constante | Défaut | Rôle |
|---|---|---|
| `NOTES[]` | `59 … 48` | note de chaque électrode 0 → 11 (une octave chromatique descendante, de si à do) |
| `CHANNEL` | `0` | canal MIDI (0 = canal 1) |
| `SWITCH_OFF` | `false` | `true` : un contact allume la note, le suivant l'éteint (mode bascule) |
| `MPR121_ADDR` | `0x5A` | adresse I2C du MPR121 |
| `MPR121_INT` | `4` | broche d'interruption |
| `MPR121_DATASTREAM_ENABLE` | `false` | `true` : flux de données série pour l'outil de réglage Bare Conductive, avec les seuils sauvegardés |

Seuils fixés dans `setup()` quand le flux de données est désactivé : contact 40, relâchement 20. Le `CDT_4US` choisi convient aux grandes capacités.

## Structure du dépôt

```
Midi_interface.ino   croquis Arduino (unique fichier source)
LICENSE              GNU GPL v3
README.md
```

## État et notes

- Licences : le dépôt est sous GPL v3 (`LICENSE`), mais l'en-tête du croquis reprend la licence MIT du code Bare Conductive d'origine (© 2016 Bare Conductive).
- Le commentaire du code donne la plage « C3 à B3 ». La numérotation des octaves varie selon les logiciels (48 = C3 ou C2).
