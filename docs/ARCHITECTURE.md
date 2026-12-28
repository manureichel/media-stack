# Arquitectura del Media Stack

Este documento describe en detalle la arquitectura técnica, topología de red, flujos de datos, gestión de almacenamiento y manual operativo del ecosistema **Media Stack**.

---

## 1. Visión General y Filosofía de Diseño

El stack está diseñado como una solución integral, auto-hospedada y contenerizada mediante **Docker Compose**, orientada a la automatización de bibliotecas multimedia, descargas y streaming privado.

### Principios Fundamentales:
1. **Almacenamiento Atómico (TRaSH Guides)**: Todo el flujo de datos (descarga en staging y biblioteca final) reside bajo un único árbol de directorios (`/data`), permitiendo que el sistema operativo cree **hardlinks instantáneos** sin duplicación de espacio ni costo de I/O de disco.
2. **Reverse Proxy Unificado (Caddy)**: Un único punto de entrada con TLS/HTTPS automático y soporte híbrido para acceso por subdominios (`*.mreichel.com.ar`) y subpaths locales (`/jellyfin`, `/sonarr`, etc.).
3. **Aislamiento de Red**: Todos los contenedores conviven en una red bridge dedicada (`proxy`), comunicándose entre sí mediante nombres de servicio DNS internos de Docker.
4. **Infraestructura como Código e Idempotencia**: La configuración de URLs base y la inicialización de carpetas están automatizadas mediante scripts reproducibles.

---

## 2. Diagrama de Topología y Servicios

```mermaid
flowchart TB
    subgraph Acceso Externo / Clientes
        WAN["Internet / Clientes"]
        LAN["Red Local"]
    end

    subgraph Reverse Proxy
        Caddy["Caddy Server\n(Puertos 80 / 443)\nTLS Automático"]
    end

    subgraph Frontend & Solicitudes
        Jellyfin["Jellyfin Media Server\n(:8096)\nTema: Abyss Spotlight"]
        Jellyseerr["Jellyseerr\n(:5055)\nDescubrimiento & Pedidos"]
        Wizarr["Wizarr\n(:5690)\nOnboarding de Usuarios"]
    end

    subgraph Automatización *arr
        Sonarr["Sonarr\n(:8989)\nSeries TV"]
        Radarr["Radarr\n(:7878)\nPelículas"]
        Bazarr["Bazarr\n(:6767)\nSubtítulos"]
    end

    subgraph Indexers & Descargas
        Jackett["Jackett\n(:9117)\nTorznab Indexer Manager"]
        FlareSolverr["FlareSolverr\n(:8191)\nBypass Cloudflare"]
        Qbit["qBittorrent\n(:8080)\nCliente BitTorrent"]
    end

    subgraph Monitoreo & Métricas
        cAdvisor["cAdvisor\n(:8080)\nMétricas de Contenedores"]
        Jellystat["Jellystat\n(:3000)\nAnalíticas de Jellyfin"]
        JellystatDB[("PostgreSQL\n(:5432)\nDB de Jellystat")]
        Jellystat --> JellystatDB
    end

    subgraph Sistema de Archivos TRaSH
        Torrents["/data/torrents/ (Staging)\n- movies / series / music"]
        Media["/data/media/ (Librería Final)\n- movies / series / music"]
    end

    WAN -->|play.mreichel.com.ar| Caddy
    WAN -->|request.mreichel.com.ar| Caddy
    WAN -->|invite.mreichel.com.ar| Caddy
    WAN -->|stats.mreichel.com.ar| Caddy
    WAN -->|torrent.mreichel.com.ar| Caddy
    WAN -->|files.mreichel.com.ar| Caddy
    WAN -->|sonarr.mreichel.com.ar| Caddy
    WAN -->|radarr.mreichel.com.ar| Caddy
    LAN -->|http://IP/subpath| Caddy

    Caddy -->|/jellyfin & play.*| Jellyfin
    Caddy -->|/jellyseerr & request.*| Jellyseerr
    Caddy -->|/wizarr & invite.*| Wizarr
    Caddy -->|/stats & stats.*| Jellystat
    Caddy -->|torrent.*| Qbit
    Caddy -->|files.*| FileBrowser["FileBrowser\n(:80 -> :8085)\nArchivos D:/"]
    Caddy -->|/sonarr & sonarr.*| Sonarr
    Caddy -->|/radarr & radarr.*| Radarr
    Caddy -->|/bazarr| Bazarr
    Caddy -->|/cadvisor| cAdvisor

    Jellystat -.->|API & Webhook Events| Jellyfin
    Jellyseerr -->|API / Solicitud| Sonarr & Radarr
    Sonarr & Radarr -->|Búsqueda Torznab| Jackett
    Jackett -.->|Desafíos Cloudflare| FlareSolverr
    Sonarr & Radarr -->|Envío de Torrents| Qbit
    Qbit -->|Descarga completada en| Torrents
    Sonarr & Radarr -->|Hardlink / Rename| Media
    Bazarr -->|Indexa y guarda subtítulos en| Media
    Jellyfin -->|Escanea y reproduce| Media
```

---

## 3. Catálogo de Servicios y Puertos

| Servicio | Imagen Docker | Puerto Interno | Puerto Host | Subpath Local | Subdominio Público | Propósito |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Caddy** | `media-stack/caddy-cloudflare:2.10-alpine` | `80`, `443` | `80`, `443` | `/` | `mreichel.com.ar`, `www.mreichel.com.ar` | Reverse Proxy, landing/404 y terminación HTTPS (DNS-01 Cloudflare) |
| **Jellyfin** | `linuxserver/jellyfin:latest` | `8096` | — | `/jellyfin` | `play.mreichel.com.ar` | Servidor de streaming y reproducción |
| **Jellyseerr** | `ghcr.io/seerr-team/seerr:latest` | `5055` | — | `/jellyseerr` | `request.mreichel.com.ar` | Portal de búsqueda y solicitudes para usuarios |
| **Wizarr** | `pablokbs/wizarr` | `5690` | — | `/wizarr` | `invite.mreichel.com.ar` | Gestión de invitaciones e integración con Jellyfin |
| **Sonarr** | `linuxserver/sonarr:latest` | `8989` | — | `/sonarr` | `sonarr.mreichel.com.ar` | Gestión, monitoreo e importación de Series de TV |
| **Radarr** | `linuxserver/radarr:latest` | `7878` | — | `/radarr` | `radarr.mreichel.com.ar` | Gestión, monitoreo e importación de Películas |
| **Bazarr** | `linuxserver/bazarr:latest` | `6767` | — | `/bazarr` | — | Descarga automática y sincronización de subtítulos |
| **cAdvisor** | `gcr.io/cadvisor/cadvisor:latest` | `8080` | — | `/cadvisor` | — | Monitoreo en tiempo real de recursos (CPU, RAM, red, I/O) |
| **Jellystat** | `cyfershepard/jellystat:latest` | `3000` | `3000` | — | `stats.mreichel.com.ar` | Analíticas de reproducciones, streams activos y estadísticas |
| **Jellystat DB** | `postgres:16-alpine` | `5432` | — | — | — | Base de datos PostgreSQL para almacenamiento de Jellystat |
| **FileBrowser** | `filebrowser/filebrowser:latest` | `80` | `8085` | — | `files.mreichel.com.ar` | Explorador web de archivos y gestión sobre `D:/` |
| **Cloudflare DDNS** | `favonia/cloudflare-ddns:latest` | — | — | — | — | Actualización automática de registros A ante cambio de IP pública |
| **qBittorrent** | `linuxserver/qbittorrent:latest` | `8080` | `8080` | — | `torrent.mreichel.com.ar` | Cliente BitTorrent de descargas |
| **Jackett** | `linuxserver/jackett:latest` | `9117` | `9117` | — | — | Gestor de Indexers / Feed Torznab |
| **FlareSolverr** | `ghcr.io/flaresolverr/flaresolverr:latest` | `8191` | `8191` | — | — | Proxy con headless browser para resolver Cloudflare |

> **Nota sobre puertos dedicados:**  
> `Jellystat`, `FileBrowser`, `qBittorrent`, `Jackett` y `FlareSolverr` se exponen en puertos directos del host (`3000`, `8085`, `8080`, `9117`, `8191`) debido a que sus interfaces emiten rutas internas absolutas no preparadas para subpath stripping en proxies inversos.

---

## 4. Ciclo de Vida de una Solicitud Multimedia

```mermaid
sequenceDiagram
    autonumber
    actor Usuario
    participant JS as Jellyseerr
    participant ARR as Sonarr / Radarr
    participant JK as Jackett
    participant FS as FlareSolverr
    participant QB as qBittorrent
    participant HD as Storage (/data)
    participant BZ as Bazarr
    participant JF as Jellyfin

    Usuario->>JS: Busca y solicita contenido
    JS->>ARR: Notifica solicitud aprobada
    ARR->>JK: Consulta releases disponibles (Torznab)
    opt Tracker con Cloudflare
        JK->>FS: Resuelve desafío anti-bot
        FS-->>JK: Devuelve HTML / Cookies limpias
    end
    JK-->>ARR: Lista de torrents disponibles
    ARR->>QB: Envía archivo .torrent / magnet con categoría
    QB->>HD: Descarga chunks en /data/torrents/{movies,series}
    QB-->>ARR: Notifica descarga 100% completada
    ARR->>HD: Crea Hardlink atómico en /data/media/{movies,series} y renombra
    ARR->>BZ: Notifica nuevo archivo disponible
    BZ->>HD: Descarga y guarda subtítulo (.srt) junto al video
    ARR->>JF: Solicita escaneo de biblioteca (o auto-watch)
    JF->>Usuario: Contenido disponible para reproducción
```

---

## 5. Arquitectura de Almacenamiento y Hardlinks

### El estándar TRaSH Guides
En configuraciones tradicionales donde `/downloads` y `/movies` son volúmenes separados en Docker, el sistema operativo asume que son diferentes particiones/sistemas de archivos, forzando una operación lenta de **copia completa + borrado** (`copy + delete`).

En este stack, todo cuelga de un volumen padre compartido:
```
data/
├── torrents/                  # Staging (qBittorrent escribe aquí)
│   ├── movies/
│   ├── series/
│   └── music/
└── media/                     # Biblioteca final (Jellyfin y Bazarr leen aquí)
    ├── movies/
    ├── series/
    └── music/
```

### Mapeo de Volúmenes:
- **Sonarr / Radarr**: Ven `${DATA_DIR:-./data}:/data`. Al tener visibilidad de todo el árbol, ejecutan un `link()` a nivel de inodo del sistema de archivos. La importación toma **0 segundos** y **0 bytes adicionales** de disco mientras el torrent sigue sembrando (seeding).
- **qBittorrent**: Solo ve `${DATA_DIR:-./data}/torrents:/data/torrents`.
- **Jellyfin / Bazarr**: Solo ven `${DATA_DIR:-./data}/media:/data/media`.

---

## 6. Configuración de Red y Subpaths

### Ruteo de Caddy
Caddy (`caddy/Caddyfile`) gestiona la redirección de tráfico mediante bloques de coincidencia (`matchers`):
- Los dominios públicos `play.mreichel.com.ar`, `request.mreichel.com.ar` e `invite.mreichel.com.ar` se redirigen a los puertos internos de Jellyfin (`:8096`), Jellyseerr (`:5055`) y Wizarr (`:5690`).
- El puerto `:80` enruta las peticiones locales con prefijos `/sonarr`, `/radarr`, `/bazarr`, `/jellyfin`, `/wizarr` y `/jellyseerr`.

### Script de Automatización de Base URLs
Para que las aplicaciones web no rompan sus hipervínculos internos al operar bajo subpaths, el script [`scripts/configure-base-urls.sh`](../scripts/configure-base-urls.sh):
1. Espera a que cada contenedor inicialice sus archivos de configuración (`config.xml`, `config.yaml`, `network.xml`).
2. Modifica de forma idempotente las directivas `<UrlBase>` o `url_base`.
3. Reinicia los contenedores afectados para aplicar los cambios de ruta.

---

## 7. Mantenimiento y Operación

### Comandos Frecuentes
```bash
# 1. Ver estado de todos los servicios
docker compose ps

# 2. Consultar logs de un servicio en tiempo real
docker compose logs -f jellyfin
docker compose logs -f caddy

# 3. Actualizar imágenes a su última versión
docker compose pull
docker compose up -d

# 4. Detener el stack (preservando datos y configs)
docker compose down

# 5. Reiniciar una aplicación específica
docker compose restart jellyseerr
```

### Estrategia de Backup
- **Configuraciones (`config/`)**: Contiene bases de datos SQLite de cada aplicación, configuraciones y API keys. Debe respaldarse periódicamente con el stack detenido o mediante snapshots.
- **Datos (`data/`)**: Si cuentas con discos dedicados, respalda principalmente `/data/media`. La carpeta `/data/torrents` puede reconstruirse volviendo a descargar el contenido.

---

## 8. Seguridad y Buenas Prácticas

- **Variables de Entorno**: No almacenar contraseñas ni rutas absolutas en el archivo Compose; utilizar `.env`.
- **Permisos de Archivo**: Todos los contenedores usan `PUID=1000` y `PGID=1000` para garantizar que los archivos creados por Docker pertenezcan al usuario principal del host.
- **Git Hygiene**: Las carpetas `config/`, `data/`, logs y `.env` están rigurosamente excluidas mediante `.gitignore` para evitar la filtración accidental de tokens o datos personales.
