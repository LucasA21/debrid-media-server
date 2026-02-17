# Ultimate Media Server (Zurg + Rclone + Plex + CLI_DEBRID)

Este repositorio contiene un despliegue "Battle-tested" para un Media Server infinito basado en la nube.
Ya viene pre-configurado con reglas de **scraping optimizadas para contenido en Español Latino**, filtrado de calidad 4K y eliminación de "fakes".

El objetivo es clonar, poner tus credenciales y desplegar.

## Requisitos Previos

Lo único que necesitas instalar en tu sistema host antes de empezar. El resto corre en Docker.

1.  **Software del Sistema:**
    - Ubuntu/Debian (o cualquier distro Linux compatible con Docker)
    - Docker y Docker Compose
    - `rclone` y `fuse3`:
      ```bash
      sudo apt update && sudo apt install rclone fuse3 -y
      ```

2.  **Cuentas y Tokens Necesarios:**
    - **Real-Debrid:** Cuenta activa + [API Token](https://real-debrid.com/apitoken).
    - **Trakt:** Cuenta gratuita + Crear App API (Client ID/Secret).
    - **TMDB:** Cuenta gratuita + API Key.

---

## Guía de Instalación Rápida

Sigue estos pasos para tener todo funcionando en minutos.

### 1. Clonar el repositorio

```bash
git clone <URL_DEL_REPOSITORIO> cli_debrid
cd cli_debrid
```

### 2. Configurar Archivos (Usando Ejemplos)

Hemos preparado una carpeta `examples/` con plantillas listas para usar. Solo copia y edita.

#### A. Configuración Principal de Zurg

Copia el archivo de configuración base:

```bash
cp examples/config.yml.example config.yml
```

Edita `config.yml` y reemplaza el valor de `token` con tu **Real-Debrid API Token**.

#### B. Configuración de Rclone

Copia la configuración de rclone:

```bash
cp examples/rclone.conf.example rclone.conf
```

_No requiere edición si usas la configuración por defecto (zurg local en puerto 9999)._

#### C. Configuración Avanzada (cli_debrid)

Deje preconfigurado todo mi sistema de `cli_debrid` en la carpeta de ejemplos. Recomiendo copiar mi configuración ya que llegué a un buen resultado luego de prueba y error.

Copia los archivos JSON a la carpeta `config`:

```bash
mkdir -p config
sudo cp examples/config.json.example config/config.json
sudo cp examples/settings.json.example config/settings.json

# Ajusta los permisos para poder editarlos con tu usuario
sudo chown $USER:$USER config/*.json
```

**Importante:** Edita `config/config.json` y `config/settings.json`. Necesitarás poner:

- Tus API Keys de TMDB.
- Tus Client ID y Secret de Trakt.
- La URL y Token de tu servidor Plex (si ya tienes uno, sino ver sección Plex abajo).

### 3. Ajuste de Rutas (CRÍTICO)

Por defecto, los archivos asumen una estructura de rutas en Linux. Debes ajustarlas a tu usuario real.

1.  **En `docker-compose.yml`:**
    Abre el archivo y busca todas las rutas absolutas en la sección `volumes`.
    - Cambia `/home/lk/` por `/home/TU_USUARIO/` (o la ruta absoluta donde clonaste el repo).
    - **¡No olvides revisar los volúmenes de Plex también!**

2.  **En `examples/rclone-zurg.service.example`:**
    Este archivo se usa para montar la unidad de red automáticamente al inicio.
    - Edita `examples/rclone-zurg.service.example`:
      - Cambia `User=` y `Group=` a tu usuario y grupo linux (ej. 1000).
      - Cambia las rutas en `ExecStart` y `ExecStop` para que coincidan con tu instalación real.

### 4. Instalar Servicio de Montaje

Una vez editado el archivo `.service`:

```bash
# 1. Crear carpeta de montaje
mkdir -p zurg_mount

# 2. Instalar el servicio systemd (recuerda renombrarlo al copiarlo)
sudo cp examples/rclone-zurg.service.example /etc/systemd/system/rclone-zurg.service

# 3. Recargar y activar
sudo systemctl daemon-reload
sudo systemctl enable rclone-zurg
sudo systemctl start rclone-zurg
```

Verifica que funcionó con `ls zurg_mount`. Deberías ver las carpetas **`Series`** y **`Peliculas`** (vacías por ahora).

### 5. Iniciar Contenedores

```bash
docker-compose up -d
```

---

## 📺 Gestión de Contenido

Este sistema permite agregar contenido de dos formas: Automáticamente (via Listas) o Manualmente.

### 1. Agregar Listas de MDBList (Automático)

Para que el sistema descargue automáticamente las películas o series populares, usamos [MDBList](https://mdblist.com/).

1.  Ve a `config/config.json`.
2.  Busca la sección `"Content Sources"`.
3.  Verás entradas como `MDBList_1`, `MDBList_2`, etc. Configúralas así:

```json
"MDBList_1": {
    "enabled": true,
    "urls": "PEGAR_AQUI_LA_URL_DE_TU_LISTA_MDBLIST",
    "versions": [
        "Peliculas-1080p"  // O "Series-1080p" si es una lista de series
    ],
    "media_type": "Movies", // "Movies" o "Shows"
    "display_name": "Nombre de tu Lista",
    // ... resto de opciones por defecto
}
```

_Nota: Asegúrate de que `media_type` coincida con el tipo de contenido de la lista._

Esto tambien se puede hacer con la interfaz de cli_debrid en la pestaña "Content Sources".

### 2. Agregar Series/Películas Manualmente

Si quieres agregar algo específico que no está en tus listas:

1.  Abre la interfaz web de `cli_debrid`: http://localhost:5000
2.  Ve a la pestaña **Add Media**.
3.  Escribe el nombre de la película o serie.
4.  Selecciona el resultado correcto de TMDB.
5.  El sistema buscará automáticamente la mejor calidad, la descargará a Real-Debrid y aparecerá en tu Plex.

---

## Configuración de Plex (Post-Instalación)

El contenedor de Plex está configurado en modo `host`.

1.  **Acceso Inicial:** Abre en tu navegador `http://localhost:32400/web`.
2.  **Bibliotecas:** Cuando crees las bibliotecas en Plex:
    - **Películas:** Apunta a la carpeta **`/media/Peliculas`** (dentro del contenedor, esto mapea a tu montaje zurg).
    - **Series:** Apunta a la carpeta **`/media/Series`**.
    - **Desactiva** la opción "Empty trash automatically after every scan" (Vaciar papelera automáticamente) en los ajustes de Plex para evitar que borre metadatos si el montaje falla momentáneamente.

---

## Optimización Pre-Cargada (Español Latino)

Este servidor ya incluye lógica avanzada para priorizar contenido latino:

- **Prioridad de Audio:** Busca activamente palabras clave como 'Latino', 'Dual', 'Multi', 'Spa', 'Castellano'.
- **Filtros de Limpieza:** Bloquea CAM, TS, SCR y codecs obsoletos.
- **Timezone:** Configurado por defecto para `America/Argentina/Buenos_Aires`. Si estás en otra zona, cámbialo en el `docker-compose.yml`.

## Troubleshooting

| Error                                     | Solución                                                                                                                        |
| :---------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------ |
| **"Transport endpoint is not connected"** | Rclone se reinició o cayó. Ejecuta `sudo systemctl restart rclone-zurg`.                                                        |
| **Plex no ve archivos**                   | Verifica que en `docker-compose.yml` los volúmenes terminen en `:shared` (o `:rshared`) y que rclone corra con `--allow-other`. |
| **Zurg Error 403**                        | Token de Real-Debrid inválido o expirado. Revisa `config.yml` y asegúrate de que el token sea correcto.                         |
| **Permisos de Config**                    | Si `cli_debrid` da error al guardar config, asegúrate de haber hecho el `chown` paso 2.C.                                       |

## Mantenimiento

Para reiniciar todo de forma limpia (recomendado si cambias configuración de Zurg):

```bash
docker-compose down
sudo systemctl restart rclone-zurg
docker-compose up -d
```
