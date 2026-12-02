# Piloto Drones: estudio A1/A3, A2 y STS

App para preparar los exámenes de piloto de drones de AESA:

- **A1/A3** (formación en línea de la categoría abierta)
- **A2** (subcategoría A2 de la categoría abierta)
- **STS** (escenarios estándar STS-01 y STS-02), también en la versión reducida para quien ya tiene el A2

Incluye tests por materia, simulacros con el formato y el tiempo del examen real, temario resumido, tarjetas de repaso y seguimiento del progreso. Funciona sin conexión, guarda el progreso en el móvil y permite hacer copia de seguridad.

## Instalar en Android

1. Descarga el `.apk` de la última versión en [Releases](../../releases/latest).
2. Ábrelo en el móvil y permite la instalación desde esa fuente si te lo pide.

## Aviso

Las preguntas **no son oficiales**. AESA no publica su banco de preguntas. Están redactadas a partir del temario y los documentos públicos de AESA y EASA (ver [`fuentes/LEEME.md`](fuentes/LEEME.md)). Ante cualquier duda, manda la normativa.

## Desarrollo

- La app es `index.html` + `questions.js` + `fonts/` (Barlow, licencia OFL). Se puede abrir directamente en el navegador.
- `android/` envuelve la app en un WebView. El APK se compila y publica solo al subir una etiqueta `vX.Y.Z` (ver `.github/workflows/release.yml`).
- Commits con [Conventional Commits](https://www.conventionalcommits.org/es/v1.0.0/), versiones con [SemVer](https://semver.org/lang/es/) y notas en [`CHANGELOG.md`](CHANGELOG.md) según [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/).
