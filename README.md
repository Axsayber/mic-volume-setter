# Mic Volume Setter (multi-device)

[![Source code on GitHub](https://img.shields.io/badge/source-GitHub-181717?logo=github&logoColor=white)](https://github.com/Axsayber/mic-volume-setter)
[![Report an issue](https://img.shields.io/badge/issues-welcome-d73a4a?logo=github&logoColor=white)](https://github.com/Axsayber/mic-volume-setter/issues)

A [Windhawk](https://windhawk.net) mod that manages **recording devices**
(microphones) only — it never touches playback device volumes.

![Mic Volume Setter — how it works](mic-volume-setter-how-it-works.png)

## Highlights

- **Per-microphone volumes** — an unlimited list of devices, each with its
  own level; detected mics are offered as a dropdown on Windhawk 2.0+.
- **Global fallback level** for every microphone not in the list (or leave
  unlisted devices untouched).
- **Always in effect** — levels are re-applied on startup, setting changes
  and device connect/disconnect events.
- **Clean restore** — pre-mod volumes are remembered in Windhawk storage and
  put back when the mod is disabled, surviving restarts and crashes.

## Settings

- **Microphones list** — add as many entries as you need; each one names a
  recording device (its ID works too) and sets that device's volume. On
  Windhawk 2.0+ all detected microphones are also offered as a dropdown; on
  older versions type any part of the microphone name — matching ignores case.
- **Global volume (%)** — applies to every other microphone not listed above.
  Leave at -1 to leave unlisted devices untouched (the default).

## When volumes are applied

Volumes are applied when Windhawk starts, whenever settings change, and on
device connect/disconnect events. Because any device event re-applies the
configured levels, a microphone volume you changed by hand can be reset by an
unrelated device connecting or disconnecting — this mod is meant to keep the
configured levels in effect.

## Restoring when disabled

When the mod is disabled cleanly, each microphone's pre-mod level (remembered
in Windhawk's mod storage, so it survives restarts and crashes) is put back
automatically. If a device is unavailable at that moment or the restore call
fails, its volume may stay where this mod last set it; the remembered value is
kept and retried on the next disable. Snapshots of devices that are no longer
configured are restored when the mod starts again.

## Installation

1. Install [Windhawk](https://windhawk.net).
2. In Windhawk, open **Mods** → search for **Mic Volume Setter** (once
   published) or install `mic-volume-setter.wh.cpp` manually via the mod's
   *Install from source* option.

## Links

- **Windhawk mod page:** pending publication via
  [ramensoftware/windhawk-mods#8897](https://github.com/ramensoftware/windhawk-mods/pull/8897)
- **Issue tracker:** <https://github.com/Axsayber/mic-volume-setter/issues>