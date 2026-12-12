# DESARROLLO — Job Post ATS Analizer

> Se carga solo en cada chat (lo importa `CLAUDE.md`). Por eso: **corto**, idealmente menos de una página.
> Solo lo vigente: ficha, etapa, pendientes y decisiones que siguen en pie. Lo terminado y el historial van a `CHANGELOG.md` (no se lee salvo necesidad).
> Si hace falta detalle largo de un tema, va a `DESARROLLO-TECNICO.md`, por secciones, y se busca solo la del tema que se va a tocar.
> Lecciones que sirven para otras apps: `plantilla/GUIA-TECNICA.md` del repo home, no acá.

---

## 1. Ficha rápida
| Campo | Valor |
|---|---|
| App | Job Post ATS Analizer |
| Repo | luchorcompartidos/jobpost |
| URL publicada | https://luchorcompartidos.github.io/jobpost/ |
| Tipo | Web HTML (un solo `index.html`, sin service worker) |
| Estado | Prototipo |
| Última versión (Release) | v0.2.0 — 2026-12-12 |
| Se conecta con | Apps Script propio (opcional, para la IA: Gemini o Claude) |
| Dispositivos viejos (Android 5/6) | No aplica (sin APK) |
| Guías del repo home que aplican | ESTANDAR-VERSIONES.md (versiones y «Actualización según la plataforma») |

## 2. Etapa actual
**Sin etapa en curso** — Analiza avisos de trabajo como un ATS y calcula el match con el CV. Funcionalidades: ver `README.md`.

## 3. Pendientes (en orden: el primero es la próxima tarea)
1. Probar el aviso de versión nueva (v0.2.0) — listo cuando: con la app abierta, al salir una Release nueva aparece el aviso, y al abrirla después carga sola la última.

## 4. Decisiones vigentes
- 2026-12-12 Aviso de versión con el bloque `plantilla/version-bloque.html` del repo home, tal cual (`LOG_FN` vacío: Changelog de GitHub). Sin `.js`/`.css` aparte, así que no hace falta `?v=` ni `sw.js`.

## 5. Datos técnicos de esta app
- Archivos principales: `index.html`, `apps-script/Codigo.gs` (proxy de IA, opcional)
- Cómo se publica: push a main → GitHub Pages (main / root); `release.yml` crea la Release según el commit.
- Cómo se prueba: navegador (en el entorno de Claude, Playwright con la API de GitHub simulada; ver `GUIA-TECNICA.md` del repo home)
- Releases: según `ESTANDAR-VERSIONES.md` del repo home (`[major]` / `[minor]` / `[patch]` / `[skip release]` en el commit; cambios que no tocan la app van sin release)
