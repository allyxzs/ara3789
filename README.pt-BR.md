# Calendários antigos · Guia de rotina · ARA 3789

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Planeja uma rotina leve de tempo para ciclos de calendários antigos: sessões, marcos, revisão e meta de 4 semanas.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Planeja uma rotina leve de tempo para ciclos de calendários antigos: sessões, marcos, revisão e meta de 4 semanas. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Sessões curtas repetidas vencem sessões heroicas puladas.
- É na revisão que o senso de tempo se constrói: redesenhe a semana de memória.
- Conte marcos conferidos, não horas estimadas.
- Termine cada sessão escolhendo o primeiro marco de amanhã.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:37890> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Sessões de rotina por semana** = `3.0`
- **Minutos por sessão** = `55.0`
- **Marcos por sessão** = `8.0`
- **Parcela de revisão (%)** = `25.0`

Saídas:

- **Horas de rotina por semana**: `2.75`
- **Marcos por semana**: `24.0`
- **Minutos de revisão por semana**: `41.25`
- **Meta de sessões em 4 semanas**: `12.0`

```console
$ ./bin/ara3789 demo
Ancient Calendars Routine Coach
{"agent": "ara3789", "name": "Ancient Calendars Routine Coach", "inputs": [3.0, 55.0, 8.0, 25.0], "result": [2.75, 24.0, 41.25, 12.0]}
$ ./bin/ara3789 calculate 3.0 55.0 8.0 25.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3789","port":37890}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

Auxílio de planejamento, não relógio ao vivo: este agente não tem sincronização de calendário, banco de fusos nem dados ao vivo - cada período, ciclo, fuso e hora é um número que você digita, e a demo usa datas fixas (dia do ano inicial 15, hora 9) para resultados determinísticos offline. A conta de datas é contagem gregoriana proléptica no modelo declarado; feriados reais, horário de verão, calendários históricos e astronomia pedem fontes oficiais.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (37xx · Time, Calendars & Cycles).
