# 🌉 Sensitive Bridge

**Reemplazo web de Hairless MIDI.** Sin instalación. Sin drivers extra. Solo abrís una URL, elegís el puerto serie, elegís el puerto MIDI de salida, y tu placa empieza a sonar en el DAW.

Lee los bytes MIDI crudos que manda tu microcontrolador (ESP32, Arduino, Teensy, lo que sea) por **Web Serial** y los reenvía a un puerto MIDI virtual (`loopMIDI`, `IAC Driver`, etc.) vía **Web MIDI**.

---

## 🎯 El problema que resuelve

<img width="1005" height="853" alt="image" src="https://github.com/user-attachments/assets/c7beb7ef-0a2c-452b-b0e8-2d945ba880d9" />


Hairless MIDI → Serial Bridge es la herramienta clásica para conectar placas que mandan MIDI por USB-CDC. Pero:

- Hay que **descargarla e instalarla**
- Es de **2012**, no tiene updates
- Se cuelga con facilidad
- En Windows, cada vez que desconectás la placa hay que **reiniciarla**
- No muestra los mensajes de forma clara
- No tiene heartbeat para saber si la placa sigue viva
- No permite forzar canal

- https://midi-web-bridge.vercel.app/

**Sensitive Bridge** reemplaza todo eso con **una sola pestaña del navegador**. Cero instalación. Cero drivers. Cero fricción.

---

## ✨ Features

- 🌐 **Cero instalación** — es un `.html`, corre en el navegador
- 🔌 **Web Serial API** — lee del puerto serie USB nativo de la placa
- 🎹 **Web MIDI API** — envía a `loopMIDI`, `IAC`, o cualquier puerto MIDI virtual
- 🥁 **Meter de 16 pads** — visualiza los golpes de batería en tiempo real (nombres GM: KICK, SNARE, HAT…)
- 💓 **Heartbeat de placa** — detecta CC 119 cada 500ms para saber si la placa está viva
- 🔁 **Bidireccional** — puede mandar MIDI del DAW a la placa también (opcional)
- 🎚️ **Forzar canal MIDI** — si tu VST escucha en canal 1, lo cambiás sin tocar el sketch
- 🧠 **Parser MIDI completo** — running status, tiempo real, SysEx, note on/off, CC, pitch bend, program change
- 💾 **Config persistente** — guarda puerto, canal, baudios en `localStorage`
- 🔁 **Auto-reconexión** — reconecta solo cuando reconectás la placa
- 🎛️ **Filtros de log** — no te llena la pantalla de Note Off si no querés
- ⏱️ **Botón de nota de prueba** — verifica que el DAW reciba sin tocar la placa
- 🎨 **Dark mode neón** — porque sí

---

## 🚀 Quick start

### 1. Requisitos

| Requisito | Detalle |
| --- | --- |
| **Navegador** | Chrome o Edge (desktop). **NO funciona en Firefox ni Safari.** |
| **HTTPS** | Web Serial requiere contexto seguro. `localhost` también sirve. |
| **loopMIDI** (o similar) | El navegador **no puede crear puertos MIDI virtuales**. Necesitás uno. |
| **Placa conectada** | ESP32-C3, Arduino, Teensy, etc. mandando bytes MIDI por serie. |

### 2. Crear el puerto MIDI virtual (una vez)

- **Windows**: [loopMIDI](https://www.tobias-erichsen.de/software/loopmidi.html) → **Create** → nombre `midi` → dejarlo corriendo.
- **macOS**: abrir **Audio MIDI Setup** → **Window → Show MIDI Studio** → doble clic en **IAC Driver** → tildar **Device is online**.
- **Linux**: `sudo modprobe snd-virmidi`.

### 3. Abrir la app

**Opción A — usar la versión hosteada** (si está deployada):
