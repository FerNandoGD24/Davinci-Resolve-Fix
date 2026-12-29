# DaVinci Resolve Studio 21.1 - Guía de Instalación y Fixes en Arch Linux

Esta guía agrupa las soluciones necesarias para configurar DaVinci Resolve Studio 21.1 en Arch Linux con hardware AMD, optimizado para flujos de trabajo profesionales.

## 1. Instalación
DaVinci Resolve no se encuentra directamente en los repositorios de Arch para descarga directa. Debes seguir este flujo para asegurar la integridad:

1. **Descarga el instalador oficial:** Ve al sitio de [Blackmagic Design](https://www.blackmagicdesign.com/support/family/davinci-resolve-and-fusion) y descarga el instalador de DaVinci Resolve para Linux.
2. **Clona el paquete AUR:**
   ```bash
   git clone https://aur.archlinux.org/davinci-resolve-studio.git
   cd davinci-resolve-studio
   ```
3. **Prepara el paquete:**
   - Mueve el archivo `.zip` descargado a la carpeta del repositorio clonado.
   - Edita el archivo `PKGBUILD`:
     - Actualiza la variable `pkgver` para que coincida con tu versión descargada.
     - Actualiza el `sha256sums` (puedes obtener el hash ejecutando `sha256sum nombre_del_archivo.zip`).
4. **Construye e instala:**
   ```bash
   makepkg -si
   ```

## 2. Parche FFmpeg (Vital para Codecs)
El soporte de codecs de video y audio es deficiente en la versión base. Este plugin es **obligatorio** para procesar contenido (H.264, H.265, AV1) y evitar errores de importación/exportación.

```bash
# Instalar el plugin de codificación FFmpeg
yay -S davinci-ffmpeg-encoder-plugin
```

## 3. Arreglos de GPU
Para GPUs AMD (especialmente RDNA2/RX6600M), Resolve requiere una configuración específica de OpenCL utilizando `rusticl` (Mesa) para mayor estabilidad.

1. **Instalar dependencias:**
   ```bash
   sudo pacman -S opencl-mesa clinfo
   ```

2. **Verificación:**
   Asegúrate de que `clinfo -l` liste `rusticl`.

3. **Ejecución (Variable de entorno):**
   ```bash
   RUSTICL_ENABLE="radeonsi" /opt/resolve/bin/resolve
   ```

*Nota: Puedes verificar que tu GPU sea detectada correctamente revisando `~/.local/share/DaVinciResolve/logs/resolve_graphics_log.txt`.*

## 4. Arreglos para Niri / Wayland
Si utilizas **Niri** u otros compositores Wayland que no son compatibles nativamente, debes forzar el entorno X11 (XCB).

1. **Prueba temporal:**
   ```bash
   LANG=en_US.UTF-8 QT_QPA_PLATFORM=xcb /opt/resolve/bin/resolve
   ```

2. **Hacerlo permanente:**
   Edita tu lanzador (`/usr/share/applications/com.blackmagicdesign.resolve.desktop`) y cambia la línea `Exec=` por:
   ```text
   Exec=env LANG=en_US.UTF-8 QT_QPA_PLATFORM=xcb /opt/resolve/bin/resolve
   ```

## 5. Solución de Descargas (IA y Paquetes)
Los paquetes de IA (IntelliSearch, Voice Isolation) fallan debido a discrepancias en las rutas de certificados SSL.

1. **Crear enlace de certificados:**
   ```bash
   sudo mkdir -p /etc/pki/tls/certs
   sudo cp /etc/ssl/certs/ca-certificates.crt /etc/pki/tls/certs/ca-bundle.crt
   ```

2. **Limpiar caché de descargas corruptas:**
   ```bash
   pkill -f resolve
   sudo rm -rf /opt/resolve/Extras/*
   sudo chown -R $USER:$USER /opt/resolve/Extras/
   ```

## Información adicional
- **Audio:** Si tienes problemas con el sonido, debes usar audio en formato pcm`
- **Recodificación:** Para archivos incompatibles puedes usar mi script [recodec](https://github.com/FerNandoGD24/recodec) o puedes recodificarlo a DNxHR_(variantes)
