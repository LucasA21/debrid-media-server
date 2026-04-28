# 🎬 Media Server Infinito (Zurg + Rclone + CLI_Debrid + Plex + Bazarr)

Un servidor de medios completamente automatizado que funciona con Real-Debrid como almacenamiento en la nube. Descarga, organiza y muestra películas y series en Plex, priorizando **audio en Español Latino** y calidad **1080p**.

> **¿Qué hace esto?** Conecta tu cuenta de Real-Debrid con Plex. Cuando agregas algo a tu lista, el sistema lo busca, lo descarga automáticamente en Real-Debrid y aparece en tu Plex en minutos. Nunca llena tu disco.

---

## 📋 Requisitos

### Software que necesitás instalar en tu máquina

- Linux (Ubuntu/Debian recomendado)
- [Docker](https://docs.docker.com/engine/install/ubuntu/) y Docker Compose
- `rclone` y `fuse3`:

```bash
sudo apt update && sudo apt install rclone fuse3 -y
```

### Cuentas que necesitás crear (todas gratuitas excepto Real-Debrid)

| Servicio | Para qué sirve | Link |
|---|---|---|
| **Real-Debrid** (de pago) | Almacenamiento cloud de torrents | [real-debrid.com](https://real-debrid.com) |
| **Trakt** (gratis) | Gestión de listas y seguimiento | [trakt.tv](https://trakt.tv) |
| **TMDB** (gratis) | Metadatos de películas y series | [themoviedb.org](https://www.themoviedb.org) |

---

## 🚀 Instalación paso a paso

### Paso 1 — Clonar el repositorio

```bash
git clone https://github.com/TU_USUARIO/cli_debrid.git
cd cli_debrid
```

### Paso 2 — Copiar los archivos de configuración

El repositorio incluye una carpeta `examples/` con plantillas listas. Copiálas y después las editás con tus datos.

```bash
# Configuración de Zurg (conexión con Real-Debrid)
cp examples/config.yml.example config.yml

# Configuración de Rclone (montaje de archivos)
cp examples/rclone.conf.example rclone.conf

# Configuración principal de cli_debrid
mkdir -p config
cp examples/config.json.example config/config.json
cp examples/settings.json.example config/settings.json

# Ajustar permisos para poder editar los archivos
sudo chown $USER:$USER config/*.json
```

### Paso 3 — Editar los archivos de configuración

#### `config.yml` — Token de Real-Debrid

Abrí el archivo y pegá tu API Token:

```bash
nano config.yml
```

Buscá la línea `token:` y reemplazá `YOUR_REAL_DEBRID_TOKEN_HERE` con tu token real.  
→ Conseguí tu token en: https://real-debrid.com/apitoken

#### `config/config.json` — Claves de API

Abrí el archivo y buscá estas secciones para completar:

```bash
nano config/config.json
```

| Sección | Campo | Cómo obtenerlo |
|---|---|---|
| `"Plex"` | `"url"` y `"token"` | URL de tu Plex (ej: `http://192.168.1.XX:32400`) y token en Configuración → XML |
| `"Debrid Provider"` | `"api_key"` | Tu API Token de Real-Debrid |
| `"TMDB"` | `"api_key"` | Creá una cuenta en TMDB → Configuración → API |
| `"Trakt"` | `"client_id"` y `"client_secret"` | Creá una app en https://trakt.tv/oauth/applications |

#### `config/settings.json` — Credenciales de Trakt

Completá con los mismos `client_id` y `client_secret` de Trakt.

### Paso 4 — Ajustar las rutas en docker-compose.yml

Abrí `docker-compose.yml` y reemplazá todas las rutas `/home/lk/` con la ruta real de tu usuario:

```bash
nano docker-compose.yml
```

Buscá `/home/lk/` y reemplazalo con `/home/TU_USUARIO/` (o la ruta donde clonaste el repo).

> **Tip:** Para saber cuál es tu usuario: `echo $HOME`

### Paso 5 — Instalar el servicio de montaje automático

Este servicio hace que la carpeta de Real-Debrid se monte automáticamente cuando arranca el sistema.

```bash
# Copiar la plantilla del servicio
cp examples/rclone-zurg.service.example rclone-zurg.service

# Editar y reemplazar 'lk' con tu usuario real
nano rclone-zurg.service
```

Dentro del archivo, cambiá:
- `User=lk` → `User=TU_USUARIO`
- `Group=lk` → `Group=TU_USUARIO`
- Todas las rutas `/home/lk/` → `/home/TU_USUARIO/`

Luego instalálo:

```bash
# Crear la carpeta de montaje
mkdir -p zurg_mount

# Instalar el servicio
sudo cp rclone-zurg.service /etc/systemd/system/rclone-zurg.service

# Activar e iniciar
sudo systemctl daemon-reload
sudo systemctl enable rclone-zurg
sudo systemctl start rclone-zurg

# Verificar que funcione (deberías ver carpetas Series y Peliculas)
ls zurg_mount
```

### Paso 6 — Levantar los contenedores Docker

```bash
docker compose up -d
```

Verificá que todo esté corriendo:

```bash
docker compose ps
```

---

## 📺 Configurar Plex por primera vez

1. Abrí en tu navegador: `http://localhost:32400/web`
2. Seguí el asistente de configuración
3. Cuando te pida agregar bibliotecas:
   - **Películas** → apuntá a `/media/Peliculas`
   - **Series** → apuntá a `/media/Series`
4. ⚠️ **Importante:** En la configuración de cada biblioteca, **desactivá** la opción "Vaciar papelera automáticamente" para evitar que Plex borre metadatos si el montaje falla momentáneamente.

---

## ➕ Agregar contenido

### Forma automática — Listas MDBList

Configurá listas que se descargan solas en `config/config.json`, sección `"Content Sources"`:

```json
"MDBList_1": {
    "enabled": true,
    "urls": "https://mdblist.com/lists/USUARIO/NOMBRE-LISTA",
    "versions": ["Peliculas-1080p"],
    "media_type": "Movies",
    "display_name": "Nombre de mi lista"
}
```

Buscá listas públicas en [mdblist.com](https://mdblist.com).

### Forma manual — Desde la interfaz web

1. Abrí `http://localhost:5000`
2. Ir a la pestaña **Add Media**
3. Escribí el nombre de la película o serie
4. Seleccioná el resultado correcto
5. El sistema lo descarga automáticamente y aparece en Plex

---

## 🔄 Actualizar CLI_Debrid desde Docker

Cuando sale una nueva versión de `cli_debrid`, actualizás así:

```bash
# Entrar a la carpeta del proyecto
cd /home/TU_USUARIO/cli_debrid

# Bajar la última imagen del contenedor
docker compose pull cli_debrid

# Reiniciar solo el contenedor de cli_debrid con la nueva imagen
docker compose up -d --no-deps cli_debrid
```

Para actualizar **todos los contenedores** a la vez:

```bash
docker compose pull && docker compose up -d
```

Para ver si hay versiones nuevas disponibles:

```bash
docker compose images
```

---

## 🔧 Mantenimiento

### Reinicio completo (recomendado al cambiar configuración de Zurg)

```bash
docker compose down
sudo systemctl restart rclone-zurg
docker compose up -d
```

### Ver logs en tiempo real

```bash
# Todos los contenedores
docker compose logs -f

# Solo cli_debrid
docker compose logs -f cli_debrid

# Solo zurg
docker compose logs -f zurg
```

### Actualizar el repositorio (cuando hay cambios en este repo)

```bash
cd /home/TU_USUARIO/cli_debrid
git pull
```

> Los archivos de configuración personal (`config.yml`, `config/`, `rclone.conf`) están en `.gitignore` y **nunca se sobreescriben** al hacer `git pull`.

---

## 🐛 Solución de Problemas

| Problema | Solución |
|---|---|
| `Transport endpoint is not connected` | Rclone se cayó. Ejecutá: `sudo systemctl restart rclone-zurg` |
| Plex no ve archivos | Verificá que los volúmenes en `docker-compose.yml` terminen en `:shared` o `:rshared` |
| Error 403 en Zurg | Token de Real-Debrid inválido o expirado. Actualizá en `config.yml` |
| Error de permisos en config | Ejecutá: `sudo chown $USER:$USER config/*.json` |
| Contenedor no inicia | Revisá logs con: `docker compose logs NOMBRE_CONTENEDOR` |

---

## 🗂️ Estructura del Repositorio

```
cli_debrid/
├── docker-compose.yml          # Definición de todos los servicios Docker
├── examples/                   # Plantillas de configuración (sin claves reales)
│   ├── config.yml.example      # Plantilla para Zurg
│   ├── rclone.conf.example     # Plantilla para Rclone
│   ├── config.json.example     # Plantilla principal de cli_debrid
│   ├── settings.json.example   # Plantilla de credenciales Trakt
│   └── rclone-zurg.service.example # Plantilla del servicio systemd
├── config.yml                  # ⛔ Tu config real de Zurg (ignorada por git)
├── rclone.conf                 # ⛔ Tu config real de Rclone (ignorada por git)
├── config/                     # ⛔ Tu config real de cli_debrid (ignorada por git)
├── zurg_mount/                 # Punto de montaje de Real-Debrid (generado)
└── logs/                       # Logs del sistema (generados)
```

---

## ℹ️ Seguridad

Los siguientes archivos contienen claves personales y están **excluidos del repositorio** vía `.gitignore`:
- `config.yml` — Token de Real-Debrid
- `config/` — Tokens de Plex, Trakt, TMDB y Real-Debrid
- `rclone.conf` — Configuración de Rclone
- `variables/` — Cualquier archivo de variables personales

**Nunca commitees** estos archivos. Si lo hacés por error, revocá inmediatamente todos tus tokens.
