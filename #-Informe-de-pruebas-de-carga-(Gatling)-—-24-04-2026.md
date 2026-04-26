
Este informe resume 5 ejecuciones de Gatling a partir de los PDFs de **“Global Information”**:

_- [Gatling Stats - gameboardloadsimulation 25 users - Global Information.pdf](https://github.com/user-attachments/files/27099474/Gatling.Stats.-.gameboardloadsimulation.25.users.-.Global.Information.pdf)_

_- [Gatling Stats - friendsloadsimulation - Global Information.pdf](https://github.com/user-attachments/files/27099475/Gatling.Stats.-.friendsloadsimulation.-.Global.Information.pdf)_

_- [Gatling Stats - webappsmokesimulation - Global Information.pdf](https://github.com/user-attachments/files/27099476/Gatling.Stats.-.webappsmokesimulation.-.Global.Information.pdf)_

_- [Gatling Stats - modeselectorloadsimulation - Global Information.pdf](https://github.com/user-attachments/files/27099477/Gatling.Stats.-.modeselectorloadsimulation.-.Global.Information.pdf)_

_- [Gatling Stats - gameboardloadsimulation 250 users - Global Information.pdf](https://github.com/user-attachments/files/27099478/Gatling.Stats.-.gameboardloadsimulation.250.users.-.Global.Information.pdf)_

## Notas de lectura

- Las métricas de tiempos están en **ms**.
- `Cnt/s` corresponde al **throughput medio** (peticiones/segundo) reportado por Gatling.
- En el resumen se reportan los percentiles **globales** (mezclando todas las peticiones de la simulación).

## Resumen ejecutivo

- **Errores (KO):** 0% en todas las ejecuciones.
- **Asserts:** todas las simulaciones cumplen el umbral de éxito configurado (≥ 98% o ≥ 99% según el caso).
- Los escenarios más exigentes por latencia son los de **gameboard** (25 y 250 usuarios), con **P95 global > 1.6s** y **P95 global > 2.2s** respectivamente.

## Tabla resumen (Global Information)

| Simulación | Fecha/hora inicio | Duración | Total | OK | KO | %KO | Cnt/s | Mean | P95 | P99 | Max | Assert |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| webappsmokesimulation | 2026-04-24 16:44:59 (+02:00) | 11s | 20 | 20 | 0 | 0% | 2.000 | 42 | 161 | 283 | 313 | ≥ 99% OK |
| modeselectorloadsimulation | 2026-04-24 16:59:50 (+02:00) | 50s | 560 | 560 | 0 | 0% | 11.429 | 14 | 22 | 34 | 67 | ≥ 99% OK |
| gameboardloadsimulation (25 users) | 2026-04-24 17:44:18 (+02:00) | 46s | 525 | 525 | 0 | 0% | 11.667 | 319 | 1675 | 1911 | 1997 | ≥ 98% OK |
| gameboardloadsimulation (250 users) | 2026-04-24 17:49:32 (+02:00) | 53s | 5250 | 5250 | 0 | 0% | 102.941 | 699 | 2241 | 2689 | 3926 | ≥ 98% OK |
| friendsloadsimulation | 2026-04-24 23:20:22 (+02:00) | 36s | 3000 | 3000 | 0 | 0% | 85.714 | 205 | 707 | 1374 | 2148 | ≥ 98% OK |

## Detalle por simulación

### 1) webappsmokesimulation

**Global**

- Total: 20 (OK 20, KO 0) — `Cnt/s`: 2.000
- Tiempos: mean 42ms, P95 161ms, P99 283ms, max 313ms
- Assert: **≥ 99% OK**

**Peticiones destacadas (por P95)**

- `GET /health` (total 10): mean 71ms, P95 241ms, max 313ms
- `GET /api...ot-modes` (total 10): mean 14ms, P95 20ms, max 24ms

### 2) modeselectorloadsimulation

**Global**

- Total: 560 (OK 560, KO 0) — `Cnt/s`: 11.429
- Tiempos: mean 14ms, P95 22ms, P99 34ms, max 67ms
- Assert: **≥ 99% OK**

**Peticiones destacadas (por P95)**

- `GET /health` (total 80): mean 19ms, P95 26ms, max 67ms
- `GET /api...s #{idx}` (total 480): mean 13ms, P95 20ms, max 47ms

### 3) gameboardloadsimulation (25 users)

**Global**

- Total: 525 (OK 525, KO 0) — `Cnt/s`: 11.667
- Tiempos: mean 319ms, P95 1675ms, P99 1911ms, max 1997ms
- Assert: **≥ 98% OK**

**Peticiones destacadas (por P95, con muestra ≥ 10)**

- `POST /ad...egister)` (total 25): mean 230ms, P95 334ms, max 339ms
- `POST /lo...(cookie)` (total 25): mean 200ms, P95 241ms, max 378ms
- `POST /ap...rProfile` (total 25): mean 29ms, P95 63ms, max 171ms
- `POST /ap.../start 0` (total 25): mean 33ms, P95 48ms, max 79ms
- `POST /ap.../start 1` (total 25): mean 27ms, P95 37ms, max 39ms

**Nota**

- El **P95 global** (1675ms) es sensiblemente superior a los P95 de las peticiones con mayor muestra: en este escenario aparecen llamadas con **poca muestra** (p. ej. acciones puntuales) y latencias elevadas, como `POST /ap...bot) 0-0` / `POST /ap...bot) 0-1` (1 muestra, ~1.3–1.4s).

### 4) gameboardloadsimulation (250 users)

**Global**

- Total: 5250 (OK 5250, KO 0) — `Cnt/s`: 102.941
- Tiempos: mean 699ms, P95 2241ms, P99 2689ms, max 3926ms
- Assert: **≥ 98% OK**

**Peticiones destacadas (por P95, con muestra ≥ 10)**

- `POST /ad...egister)` (total 250): mean 827ms, P95 1511ms, max 2305ms
- `POST /lo...(cookie)` (total 250): mean 789ms, P95 1430ms, max 2176ms
- `POST /ap.../start 0` (total 250): mean 479ms, P95 1079ms, max 2060ms
- `GET /api...ot-modes` (total 250): mean 387ms, P95 1070ms, max 2103ms
- `POST /ap...rProfile` (total 250): mean 365ms, P95 819ms, max 1460ms

**Nota**

- En el PDF también aparecen operaciones puntuales de baja muestra (por ejemplo `POST /ap...bot) 0-0`, total 1) con latencias en el orden de ~1.6s.

### 5) friendsloadsimulation

**Global**

- Total: 3000 (OK 3000, KO 0) — `Cnt/s`: 85.714
- Tiempos: mean 205ms, P95 707ms, P99 1374ms, max 2148ms
- Assert: **≥ 98% OK**

**Peticiones destacadas (por P95, con muestra ≥ 10)**

- `GET /api.../explore` (total 250): mean 395ms, P95 1759ms, max 2148ms
- `POST /adduser` (total 250): mean 402ms, P95 1062ms, max 1751ms
- `POST /ap.../request` (total 250): mean 370ms, P95 1053ms, max 1667ms
- `POST /login` (total 250): mean 320ms, P95 624ms, max 792ms
- `GET /api...ications` (total 250): mean 167ms, P95 533ms, max 1026ms

## Conclusiones y próximos pasos

- **Correctitud bajo carga:** sin KO y asserts OK en todos los escenarios.
- **Rendimiento:** los endpoints más “caros” (por P95) se concentran en:
  - `gameboardloadsimulation` (alta latencia en P95 global, especialmente con 250 usuarios).
  - `friendsloadsimulation` en `GET /api.../explore` (P95 ~1.76s).
- **Siguiente iteración sugerida:** repetir las simulaciones de `gameboard` y `friends` con instrumentación/observabilidad (trazas por endpoint, tiempos de DB, CPU/memoria) para localizar el cuello de botella de las colas altas (P95/P99).
