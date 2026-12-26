# 🎵 Feishin - Reproductor de Música Moderno Autohospedado

![GitHub release](https://img.shields.io/github/v/release/genbyte/feishin-docker?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-ghcr.io%2Fjeffvli%2Ffeishin-blue?style=for-the-badge)
![License](https://img.shields.io/badge/License-GPL--3.0-blue?style=for-the-badge)

## 📋 Descripción general

Feishin es un reproductor de música moderno y autohospedado, reescritura del proyecto Sonixd. Está diseñado para conectarse a servidores de música que implementen APIs compatibles con Navidrome, Jellyfin u OpenSubsonic. Ofrece dos backends de reproducción: MPV para el cliente de escritorio (recomendado) y un reproductor web basado en WaveSurfer. La interfaz está construida con React y Mantine, proporcionando una experiencia de usuario fluida con soporte para letras sincronizadas y no sincronizadas, scrobbling de reproducción al servidor y editor de listas de reproducción inteligentes para Navidrome.

## ✨ Características principales

- **Backend MPV**: Reproducción de alta fidelidad mediante MPV en el cliente de escritorio, con soporte para formatos avanzados y ecualización.
- **Backend web**: Reproductor basado en WaveSurfer para la versión web y Docker, funcional sin instalación de software adicional.
- **Interfaz moderna**: UI construida con React 19 y Mantine, diseño responsivo, temas personalizables y modo oscuro/claro.
- **Scrobbling automático**: Envía información de reproducción al servidor compatible (Navidrome, Jellyfin, Subsonic) para mantener historial y estadísticas.
- **Listas de reproducción inteligentes**: Editor visual para crear smart playlists dinámicas en servidores Navidrome con filtros y reglas complejas.
- **Soporte de letras**: Muestra letras sincronizadas (LRC) y no sincronizadas, con obtención automática desde fuentes online en el cliente de escritorio.

## 📋 Requisitos del sistema

- MPV instalado (versiones recomendadas v0.35.x o v0.36.x; v0.34.x conocida como rota)
- Servidor de música compatible: Jellyfin, Navidrome o cualquier implementación OpenSubsonic (Airsonic-Advanced, Ampache, Funkwhale, Gonic, etc.)
- Docker y Docker Compose para despliegue contenedorizado
- Node.js v23.11.0 y pnpm 11.5.2 para compilación desde código fuente
- Cliente de escritorio: Windows 10+, macOS 12+, Linux (AppImage, Flatpak o paquete nativo)

## 🐳 Instalación

### Despliegue con Docker Compose

La forma recomendada para autohospedar la versión web. La imagen se publica en ghcr.io. El contenedor expone el puerto 9180 y se configura mediante variables de entorno.

```yaml
services:
  feishin:
    container_name: feishin
    image: ghcr.io/jeffvli/feishin:latest
    restart: unless-stopped
    environment:
      - SERVER_NAME=jellyfin
      - SERVER_LOCK=true
      - SERVER_TYPE=jellyfin
      - SERVER_URL=
      - REMOTE_URL=
      - LEGACY_AUTHENTICATION=false
      - ANALYTICS_DISABLED=true
    ports:
      - 9180:9180
```

### Ejecución directa con Docker

Para pruebas rápidas sin Docker Compose. El puerto 9180 del contenedor se mapea al mismo puerto en el host.

```bash
docker run --name feishin -p 9180:9180 ghcr.io/jeffvli/feishin:latest
```

### Cliente de escritorio (recomendado)

Descargar el instalador correspondiente al sistema operativo desde la página de releases de GitHub. En Linux también disponible vía Flatpak (Flathub) o script de instalación AppImage.

```bash
dir=/tu/directorio/aplicaciones
curl https://raw.githubusercontent.com/jeffvli/feishin/refs/heads/development/install-feishin-appimage | sh -s -- "$dir"
```

### Versión web alojada

Acceso inmediato sin instalación mediante la instancia oficial alojada en Vercel. Solo soporta backend de reproducción web.

https://feishin.vercel.app

## ⚙️ Configuración

1. **Configuración fija de servidor (SERVER_LOCK)**: Impide que los usuarios modifiquen la conexión al servidor. Requiere definir `SERVER_NAME`, `SERVER_TYPE` y `SERVER_URL`. Opcionalmente `LEGACY_AUTHENTICATION` para servidores Subsonic.
2. **Despliegue en subpath**: Permite servir Feishin bajo una subruta (ej. `/musica`) detrás de un proxy inverso. Requiere configurar `PUBLIC_PATH` y ajustar el proxy.
3. **Desactivar analíticas Umami**: La versión web/Docker incluye seguimiento Umami por defecto. Para desactivarlo completamente: `ANALYTICS_DISABLED=true`.
4. **Temas personalizados**: En el cliente de escritorio, colocar archivos JSON en la carpeta Temas (accesible desde Ajustes → General → Tema → Abrir carpeta). Formato documentado en `docs/CUSTOM_THEMES.md`.
5. **Almacén de contraseñas en Linux**: Por defecto usa libsecret. Para KWallet, configurar en Ajustes → Ventana → Almacén de contraseñas/secretos.
6. **URL pública separada (REMOTE_URL)**: Si el servidor usa una URL pública distinta a la interna (ej. ShareURL de Navidrome), definir `REMOTE_URL` para generar enlaces compartibles correctos.

## 🚀 Primeros pasos

1. Crea un archivo `docker-compose.yml` con el servicio de Feishin o ejecuta el contenedor directamente con Docker.
2. Configura las variables de entorno según tu servidor de música (Jellyfin, Navidrome o OpenSubsonic).
3. Ejecuta `docker compose up -d` para iniciar el contenedor.
4. Accede a `http://localhost:9180` (o la IP del servidor) desde tu navegador.
5. Si usas el cliente de escritorio, ejecuta la aplicación instalada y configura la ruta al binario MPV y el servidor de música mediante el asistente gráfico.

## 💡 Casos de uso

- Reproductor principal para biblioteca musical autohospedada en Jellyfin o Navidrome
- Cliente ligero para servidores Subsonic/OpenSubsonic (Airsonic-Advanced, Ampache, Funkwhale, Gonic, etc.)
- Reproducción de alta calidad local mediante backend MPV con soporte de ecualizador y visualizador de audio
- Acceso remoto a la biblioteca musical mediante la versión web autohospedada en Docker
- Gestión avanzada de listas de reproducción inteligentes en Navidrome desde interfaz gráfica
- Reproducción con letras sincronizadas para karaoke o estudio de idiomas

## 🔒 Acceso remoto seguro (opcional)

- Configura un proxy inverso (Nginx, Traefik o Caddy) con SSL/TLS para acceder de forma segura desde fuera de tu red local.
- No expongas el puerto 9180 directamente a Internet sin autenticación previa.
- Implementa autenticación básica, OAuth2 o un middleware de seguridad delante de Feishin.
- Alternativamente, utiliza Tailscale, ZeroTier o una VPN privada para acceder a tu instancia autohospedada de forma segura.

## 🛠️ Gestión y mantenimiento

- **Actualizar imagen Docker**: Descargar la última etiqueta y recrear el contenedor preservando la configuración.
  ```bash
  docker pull ghcr.io/jeffvli/feishin:latest
  docker compose up -d
  ```
- **Ver logs del contenedor**: Inspeccionar salida de Nginx y errores de arranque.
  ```bash
  docker logs -f feishin
  ```
- **Actualizar cliente de escritorio**: Descargar nueva versión desde GitHub Releases e instalar sobre la versión existente. En Linux, volver a ejecutar el script de instalación AppImage o actualizar Flatpak.
  ```bash
  flatpak update org.jeffvli.feishin
  ```
- **Compilar desde código fuente**: Requiere Node.js v23.11.0 y pnpm 11.5.2. Genera binarios de escritorio y build web.
  ```bash
  pnpm install
  pnpm run build
  pnpm run package
  ```

## 📝 Licencia

Este proyecto está bajo la licencia GPL-3.0. Consulta el archivo LICENSE para más información.

---

📖 Más detalles en el post: [Feishin: Reproductor de música moderno autohospedado](https://genbyte.blogspot.com/2026/12/feishin-reproductor-de-musica-moderno.html)