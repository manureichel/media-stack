# Media Stack — Servidor Multimedia Auto-Hospedado

Stack integral contenerizado en Docker Compose para desplegar un ecosistema multimedia privado y automatizado: películas, series, música, subtítulos, descargas BitTorrent, interfaz de solicitudes para usuarios y streaming con soporte HTTPS y subdominios personalizados.

---

## 🚀 ¿Qué incluye el Stack?

- **Caddy (v2.10)**: Reverse proxy de alto rendimiento con TLS/HTTPS automático vía DNS-01 (Cloudflare) y ruteo por subdominios y subpaths.
- **Jellyfin**: Servidor de streaming y reproducción multimedia (personalizado con el tema *Abyss Spotlight*).
- **Jellyseerr**: Portal interactivo para descubrimiento de contenidos y solicitudes de usuarios.
- **Wizarr**: Sistema de invitaciones y onboarding automatizado para nuevos usuarios.
- **Sonarr**: Automatización y organización de series de TV.
- **Radarr**: Automatización y organización de películas.
- **Bazarr**: Descarga y sincronización automática de subtítulos.
- **qBittorrent**: Cliente BitTorrent para gestión de descargas.
- **Jackett**: Integración de trackers y feeds Torznab.
- **FlareSolverr**: Proxy headless para resolución automática de desafíos Cloudflare anti-bot.
- **cAdvisor**: Monitoreo en tiempo real de métricas y recursos (CPU, memoria, disco y red) de los contenedores.
- **Jellystat**: Analíticas avanzadas, historial de reproducciones por usuario y streams activos para Jellyfin.
- **FileBrowser**: Explorador web de archivos (subida, descarga y gestión de la unidad `D:/`).
- **Cloudflare DDNS**: Actualización automática de IP pública dinámica en Cloudflare vía API.

---

## 📐 Arquitectura y Documentación Detallada

Para comprender la topología completa, el flujo de red interna, la política de almacenamiento y guías operativas, consulta la documentación en el directorio [`docs/`](docs/):

- 📘 **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**: Arquitectura detallada, diagrama de red Docker, tabla de puertos y ciclo de vida de peticiones.
- 📁 **[docs/DATA_LAYOUT.md](docs/DATA_LAYOUT.md)**: Estructura de almacenamiento bajo el estándar **TRaSH Guides** y hardlinks atómicos.
- 🔍 **[docs/INDEXERS.md](docs/INDEXERS.md)**: Configuración paso a paso de Jackett, FlareSolverr y feeds Torznab en Sonarr/Radarr.
- 📊 [`architecture.excalidraw`](architecture.excalidraw): Diagrama editable de topología (abrir en [excalidraw.com](https://excalidraw.com)).

![Diagrama del stack](docs/media-stack-diagram.jpg)

---

## 📋 Requisitos Previos

- Servidor Linux / VM / Host con **Docker 24+** y **Docker Compose v2**.
- Espacio en disco suficiente para descargas y biblioteca (mínimo ~20 GB libres recomendados para inicio).
- Puertos abiertos en firewall/router: **80**, **443**, **8080**, **9117** y **8191**.
- Dominio público (ej. `mreichel.com.ar`) para emisión automática de certificados HTTPS con Let's Encrypt o acceso local por IP.

---

## ⚡ Inicio Rápido

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/manureichel/media-stack.git
   cd media-stack
   ```

2. **Crear archivo de variables de entorno:**
   ```bash
   cp .env.example .env
   ```
   *Por defecto, `CONFIG_DIR=./config` y `DATA_DIR=./data`. Edita `.env` si deseas almacenar configuraciones o datos en rutas personalizadas (ej. `/srv/media-stack`).*

3. **Inicializar la estructura de carpetas de datos (TRaSH Guides):**
   ```bash
   bash scripts/init-data-dirs.sh
   ```
   *Crea las ramas `data/torrents/` (staging) y `data/media/` (librería final) para películas, series y música.*

4. **Levantar el stack de contenedores:**
   ```bash
   docker compose up -d
   ```

5. **Configurar los subpaths automáticamente:**
   ```bash
   bash scripts/configure-base-urls.sh
   ```
   *Inyecta de forma idempotente las directivas de URL Base en Sonarr, Radarr, Bazarr y Jellyfin para permitir navegación bajo subpath.*

6. **Reiniciar las aplicaciones para aplicar las rutas:**
   ```bash
   docker compose restart
   ```

---

## 🌐 URLs de Acceso

### Acceso por Subdominios (HTTPS)
- **Dominio Principal / 404**: `https://mreichel.com.ar` / `https://www.mreichel.com.ar`
- **Jellyfin (Streaming)**: `https://play.mreichel.com.ar`
- **Jellyseerr (Peticiones)**: `https://request.mreichel.com.ar`
- **Wizarr (Invitaciones)**: `https://invite.mreichel.com.ar`
- **Jellystat (Analíticas & Métricas)**: `https://stats.mreichel.com.ar`
- **qBittorrent (Descargas)**: `https://torrent.mreichel.com.ar`
- **FileBrowser (Archivos `D:/`)**: `https://files.mreichel.com.ar`
- **Sonarr (Series)**: `https://sonarr.mreichel.com.ar`
- **Radarr (Películas)**: `https://radarr.mreichel.com.ar`

### Acceso Local / Subpaths (`:80`)
| Aplicación | URL Local | Puerto Interno |
| :--- | :--- | :--- |
| **Jellyfin** | `http://<IP-HOST>/jellyfin` | `8096` |
| **Sonarr** | `http://<IP-HOST>/sonarr` | `8989` |
| **Radarr** | `http://<IP-HOST>/radarr` | `7878` |
| **Bazarr** | `http://<IP-HOST>/bazarr` | `6767` |
| **Jellyseerr** | `http://<IP-HOST>/jellyseerr` | `5055` |
| **Wizarr** | `http://<IP-HOST>/wizarr` | `5690` |
| **cAdvisor** | `http://<IP-HOST>/cadvisor` | `8080` |
| **Jellystat** *(Puerto directo)* | `http://<IP-HOST>:3000` | `3000` |
| **FileBrowser** *(Puerto directo)* | `http://<IP-HOST>:8085` | `80` |
| **qBittorrent** *(Puerto directo)* | `http://<IP-HOST>:8080` | `8080` |
| **Jackett** *(Puerto directo)* | `http://<IP-HOST>:9117` | `9117` |
| **FlareSolverr** *(Puerto directo)* | `http://<IP-HOST>:8191` | `8191` |

---

## 🛠️ Comandos Operativos

```bash
# Consultar el estado de los contenedores
docker compose ps

# Ver logs en vivo de un contenedor
docker compose logs -f jellyfin

# Actualizar todas las imágenes
docker compose pull && docker compose up -d

# Detener los servicios (conservando datos y configs)
docker compose down

# Detener y eliminar volúmenes anónimos (¡CUIDADO!)
docker compose down -v
```

---

## 📂 Estructura del Repositorio

```
media-stack/
├── caddy/                  # Configuración y build de proxy inverso Caddy
│   ├── Caddyfile
│   ├── Dockerfile          # Build con plugin caddy-dns/cloudflare (DNS-01)
│   └── public/             # Landing / 404 estático
├── config/                 # Configuraciones y DBs de cada app (.gitignored)
├── data/                   # Medios y descargas (.gitignored)
│   ├── torrents/           # Staging temporal
│   └── media/              # Biblioteca final organizada
├── docs/                   # Documentación técnica
│   ├── ARCHITECTURE.md     # Topología, puertos y ciclo de vida
│   ├── DATA_LAYOUT.md      # Guía de almacenamiento y hardlinks
│   └── INDEXERS.md         # Guía de Jackett y FlareSolverr
├── scripts/                # Scripts de automatización
│   ├── configure-base-urls.sh  # Inyección de Base URLs
│   └── init-data-dirs.sh       # Creación de árbol de datos
├── architecture.excalidraw # Diagrama de arquitectura
├── docker-compose.yml      # Declaración de servicios Docker
├── .env.example            # Plantilla de variables de entorno
├── .gitignore              # Reglas de exclusión de Git
└── README.md
```

---

## 🤝 Créditos y Agradecimientos

- [TRaSH Guides](https://trash-guides.info/) por las especificaciones de estructura de datos y hardlinks.
- [LinuxServer.io](https://docs.linuxserver.io/) por el mantenimiento de las imágenes Docker base.
- Los desarrolladores y mantenedores de [Jellyfin](https://jellyfin.org), [Servarr](https://wiki.servarr.com/), [Jackett](https://github.com/Jackett/Jackett), [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr), [Jellyseerr](https://github.com/Fallenbagel/jellyseerr), [Wizarr](https://github.com/Wizarrrr/wizarr) y [Pelado-Nerdworks](https://github.com/Pelado-Nerdworks).
