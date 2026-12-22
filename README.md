# nicadict-data

Repositorio de datos estáticos para la descarga opcional del **diccionario completo Inglés–Español (EN ↔ ES)** de **NicaDict** (*by Nicasoph*).

Este repositorio no contiene el código fuente de la aplicación Android; se utiliza únicamente para alojar el paquete comprimido `dictionary_full.db.gz` en **GitHub Releases** y el archivo `manifest.json` que consulta la app para validar la integridad y versión de la descarga.

## Contenido actual (v1)

- **Motor y esquema:** SQLite con índice **FTS4** (`content="entries"`, `tokenize=unicode61`), compatible de forma nativa desde **Android 8.0 (API 26)**.
- **Paquete completo (`dictionary_full.db.gz`):**
  - **Entradas:** 202,980 registros únicos (EN → ES y ES → EN).
  - **Datos incluidos:** traducción al español, categoría gramatical (`pos`), transcripción fonética (`IPA`), definiciones en inglés (`glosses`), sinónimos y ejemplos de uso.
  - **Tamaño de descarga (`.gz`):** ~37.45 MB
  - **Tamaño descomprimido en dispositivo:** ~90.91 MB
  - **SHA-256 (`.gz`):** `b0fd22e921442b4f6643b4f9bbb1f7f82125e48abb060042a89d9b1a187011b8`

## Archivos de distribución

- `manifest.json` — Metadatos de versión, URL directa del release, tamaños en bytes y hash SHA-256.
- **GitHub Releases (`v1`)** — `dictionary_full.db.gz`.

## URLs de referencia

- **Manifest (Raw):**
  ```text
  [https://raw.githubusercontent.com/alainrc2005/nicadict-data/main/manifest.json](https://raw.githubusercontent.com/alainrc2005/nicadict-data/main/manifest.json)
  ```
- **Descarga directa (Release v1):**
  ```text
  [https://github.com/alainrc2005/nicadict-data/releases/download/v1/dictionary_full.db.gz](https://github.com/alainrc2005/nicadict-data/releases/download/v1/dictionary_full.db.gz)
  ```

## Privacidad

NicaDict utiliza el permiso de red **únicamente** cuando el usuario solicita descargar el diccionario completo desde *Ajustes → Diccionario Offline*. No incluye anuncios, cuentas ni telemetría; el uso diario del buscador, frases, pronunciación TTS y modo de estudio funciona sin conexión.

## Atribución y licencia de los datos

Los datos léxicos provienen de **Wiktionary** a través de los extractos estructurados de **Kaikki.org (Wiktextract)**, distribuidos bajo licencia **CC BY-SA 3.0 / 4.0**.
