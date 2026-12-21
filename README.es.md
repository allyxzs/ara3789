# Calendarios antiguos · Guía de rutina · ARA 3789

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Planifica una rutina leve de tiempo para ciclos de calendarios antiguos: sesiones, hitos, repaso y meta de 4 semanas.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Planifica una rutina leve de tiempo para ciclos de calendarios antiguos: sesiones, hitos, repaso y meta de 4 semanas. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Las sesiones cortas repetidas vencen a las heroicas que se saltan.
- En el repaso se construye el sentido del tiempo: redibuja la semana de memoria.
- Cuenta hitos comprobados, no horas estimadas.
- Termina cada sesión eligiendo el primer hito de mañana.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:37890> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Sesiones de rutina por semana** = `3.0`
- **Minutos por sesión** = `55.0`
- **Hitos por sesión** = `8.0`
- **Parte de repaso (%)** = `25.0`

Salidas:

- **Horas de rutina por semana**: `2.75`
- **Hitos por semana**: `24.0`
- **Minutos de repaso por semana**: `41.25`
- **Meta de sesiones en 4 semanas**: `12.0`

```console
$ ./bin/ara3789 demo
Ancient Calendars Routine Coach
{"agent": "ara3789", "name": "Ancient Calendars Routine Coach", "inputs": [3.0, 55.0, 8.0, 25.0], "result": [2.75, 24.0, 41.25, 12.0]}
$ ./bin/ara3789 calculate 3.0 55.0 8.0 25.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3789","port":37890}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Ayuda de planificación, no reloj en vivo: este agente no tiene sincronización de calendario, base de zonas horarias ni datos en vivo: cada período, ciclo, zona y hora es un número que escribes, y la demo usa fechas fijas (día del año inicial 15, hora 9) para resultados deterministas sin conexión. El cálculo de fechas es conteo gregoriano proléptico en el modelo declarado; feriados reales, horario de verano, calendarios históricos y astronomía piden fuentes oficiales.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (37xx · Time, Calendars & Cycles).
