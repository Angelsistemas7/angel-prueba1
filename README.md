# Escáner de kills de Albion World

Recoge las kills y peleas de la API pública de Albion Online (Américas, Europa y Asia) para la app **Albion World**:
perfiles, rankings, Radar, archivo por mes y avisos de muerte a donadores.

Reemplaza a `Angelsistemas7/angel-prueba0-xdxdxd`, que GitHub bloqueó el 24-nov-2026 por almacenamiento (~10 GB:
guardaba su estado en `main` cada 15 min durante meses, más el histórico de julio a septiembre).

## Dónde queda cada cosa (y por qué este repo no crece)

| Qué | Dónde | Tamaño |
|---|---|---|
| Código y workflows | `main` de este repo | pocos MB, solo cambia con commits de código |
| Estado (`state.json`, `status.json`, `gold/`) | rama `estado`, **reemplazada entera** en cada subida (1 commit) | ~1-3 MB, no acumula historia |
| Kills, peleas y equipo | `Angelsistemas7/albion-data-<región>-<AAAA-MM>` (uno por región y mes) | ~1-1,4 GB por repo al cierre del mes |
| Rescates de huecos | releases `rescate-*` de este repo | se cargan solos en los repos mensuales |
| Índice de archivo por mes | `ni/` de cada repo mensual (`archivo.yml`, día 1) | ~40 MB por mes |

Consumidores de `estado/status.json`: la app (`src/services/scanner-health.ts`), el panel (`src/scrapersData.ts`) y el
vigía de Cloud Functions (`functions/src/scraper-watch.ts`, avisa por Telegram).

## Workflows

- `scrape.yml`: bucle de ~5 h 40 min (una vuelta por minuto, sube cada ~15 min) que se encadena solo; cron de respaldo
  a los :07 y :37 con guardia (si ya hay una corriendo, no hace nada). Sin `DATA_REPO_TOKEN` no escanea. Una corrida de
  menos de 30 min no se encadena (evita bucles de fallos).
- `rescate.yml`: rescate de huecos por gremio/jugador o barrido por id, repartido en varias máquinas (cada una con su IP
  y su cupo de Albion). Lo pide `scrape.js` solo cuando ve un hueco grande.
- `archivo.yml`: índice por nombre de cada mes cerrado (día 1, 04:40 UTC).

## Secretos y variables (Settings › Secrets and variables › Actions)

| Nombre | Qué es | Cómo se recupera si se pierde |
|---|---|---|
| `DATA_REPO_TOKEN` | Token *fine-grained* de Angelsistemas7: All repositories, **Contents: Read and write**, **Administration: Read and write** (Metadata: read) | Se crea uno nuevo en github.com › Settings › Developer settings › Fine-grained tokens. Vence: anotar la fecha y renovarlo antes |
| `DONOR_FEED_SECRET` | Clave compartida con la función `donorDeathFeed` | Está en Secret Manager de Firebase: `firebase functions:secrets:access DONOR_FEED_SECRET --project albion-world` |
| `DONOR_FEED_URL` (variable, opcional) | URL de la función | `https://us-central1-albion-world.cloudfunctions.net/donorDeathFeed` (es el valor por defecto) |

Nunca se escriben en archivos ni en chats: se pegan con `gh secret set NOMBRE -R Angelsistemas7/albion-world-escaner`
(lo pide por teclado).

## Reglas

- **Nada de datos en `main`.** Si un archivo nuevo de datos hace falta, va a la rama `estado` (si es pequeño) o a los
  repos mensuales. La guardia avisa en Actions si este repo pasa de 200 MB.
- Un archivo de un día que llega a 90 MB sigue en `<día>.2.ndjson` (GitHub rechaza más de 100 MiB).
- Pruebas: `npm test` (rangos, escáner, rescate con punto de guardado, índice de archivo).
- Rescate a mano desde un PC (por ejemplo tras una caída larga): ver el encabezado de `rescate.mjs`; con `PUNTO=archivo`
  guarda cada kill al momento y se puede relanzar sin perder nada.
