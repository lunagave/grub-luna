![Luna mosaico de bienvenida](luna-mosaico-bienvenida.webp)

# 🌙 grub-luna v1.0
Personaliza tu GRUB, fácil, sin perderlo nunca.
Basada en grub-customizer solo como información, crédito a Daniel Richter, su autor original.
![Glass final](media-generation-grub-luna-glass-final-0-ba52cf50-fd84-44dd-b661-f6e95d7c9b6a.webp)
![Poner fondo](media-generation-grub-luna-poner-quitar-fondo-0-bd7848b7-f6dd-4731-9d99-0cad7039a070.webp)
![Iconos bonitos](media-generation-grub-luna-grubs-iconos-bonitos-0-13863d90-e98e-4802-811e-b1ae4de8b3c2.webp)
![Biblioteca](media-generation-grub-luna-biblioteca-0-88380d4b-0edf-4bfc-ba22-b86cc22dd8ae.webp)
![Acerca](media-generation-grub-luna-acerca-actualizado-0-b74ba500-5842-414a-a629-6e101b28885a.webp)
Hecho por Vega & Kiki / Guzman








## 🔄 Diferencias: GRUB viejo y luna
- ❌ Viejo: se perdía el GRUB, había que reinstalar la distro | ✅ Nuevo: un solo botón Restaurar GRUB, queda como nuevo
- ❌ Viejo: pantallas técnicas CFG_DIR, DEVICEMAP_FILE, dolor de cabeza | ✅ Nuevo: sin pantallas técnicas, fácil, sin terminal
- ❌ Viejo: a veces no leía los archivos | ✅ Nuevo: lee todos los archivos de GRUB, verifica y hace copia de seguridad
- ❌ Viejo: interfaz vieja, GTK3 | ✅ Nuevo: interfaz Glass morada, moderna, con barrita Luna
- ❌ Viejo: sin video, sin iconos, sin tienda | ✅ Nuevo: video de fondo, Cambiar iconos con más de 20 estilos, Biblioteca como tienda con Descargar








## 🛠️ Lenguaje y diferencia con luna 
grub-customizer




El lenguaje NO es diferente, es el mismo de Luna: Python y tkinter.


**Luna está hecha con:** Python, tkinter (ventana), mpv (fondo), makepkg (paquete Arch), zenity (instalador gráfico).




**grub-luna está hecha con:** Python y tkinter, como Luna, fácil, sin comandos, sin terminal.




**grub-customizer original está hecho con:** C++ y GTK, difícil, con pantallas técnicas.




**Diferencia del programa:**
- grub-customizer: C++, GTK3, pantallas técnicas CFG_DIR y DEVICEMAP_FILE, a veces se pierde el GRUB, hay que reinstalar la distro.
- grub-luna: Python, tkinter, interfaz Glass morada, lee todos los archivos, hace copia de seguridad, Restaurar GRUB con un solo botón, video de fondo, iconos y Biblioteca como tienda.




grub-luna funciona sin perder el GRUB, con un solo botón se restaura como nuevo.


## ✨ Nuevas funciones
- 📖 Lee todos los archivos de GRUB
- 📁 Agregar GRUB / Agregar Carpeta
- ➕ Poner fondo + / ❌ Quitar fondo ×
- ↩️ Restaurar GRUB originalmente, con un solo botón
- 🎨 Cambiar iconos, más de 20 estilos, con vista previa
- 🎬 Video como fondo del GRUB
- 📦 Biblioteca: 20 videos, 50 imágenes, 20 iconos, los de anime más descargados, con botón Descargar como tienda KDE
- ⬇️ La Biblioteca descarga imágenes y videos: solo el fondo que el usuario elige, con el botón Descargar, para que no se haga pesado
- 🗂️ Tipos: .tar.gz, .tar.xz, .tar, JPG, PNG, WEBP, MP4, MKV
- 🎨 GRUB personalizados de GNOME y KDE Plasma, solo agregar archivo
- 🚫 Sin comandos, sin descomprimir, sin terminal
- 💾 Guardar con copia de seguridad
- ❓ Acerca, con gatito negro y ?, basada, funciones, errores del anterior GRUB y mejoras
- 🆘 Soporte / Ayuda: https://github.com/lunagave/grub-luna


## 🗂️ Todo tipo de archivos
- Temas completos: .tar, .tar.gz, .tar.xz, con theme.txt, iconos y fuentes
- Imágenes de fondo: .png, .jpg / .jpeg, .tga
- Tipografías: fuentes del sistema o .pf2
- Archivos del sistema: /etc/default/grub, /etc/grub.d/, /boot/grub/grub.cfg, /boot/grub/themes/

## 💻 Comandos
### 🐧 Arch Pacman
```bash
sudo pacman -S --needed --noconfirm zenity && curl -L https://github.com/lunagave/grub-luna/raw/main/grub-luna-launcher1.zip -o ~/Descargas/grub-luna-launcher1.zip && cd ~/Descargas && unzip -o grub-luna-launcher1.zip && makepkg -si && bash ~/Descargas/grub-luna-installer.sh
```
### 🟠 Debian / Ubuntu .deb
```bash
curl -L https://github.com/lunagave/grub-luna/raw/main/grub-luna_1.0_all.deb -o ~/Descargas/grub-luna_1.0_all.deb && cd ~/Descargas && sudo dpkg -i grub-luna_1.0_all.deb && sudo apt install -f
```
### 💻 Actualiza tu GRUB
Arch:
```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
```
Debian/Ubuntu:
```bash
sudo update-grub
```


## 🗑️ Borrar grub-luna sin dañar tu GRUB original

Para borrar grub-luna sin dañar tu GRUB original, sigue este orden:

1. Primero, restaura tu GRUB original en el programa con el botón "Restaurar GRUB originalmente".
2. Después, actualiza GRUB.
3. Por último, desinstala grub-luna.

Arch:
```bash
sudo pacman -Rns grub-luna
```

Debian/Ubuntu:
```bash
sudo apt remove --purge grub-luna
```

> **Nota:** No borres `/etc/default/grub` ni `/boot/grub` a mano. Restaurar lo deja como nuevo.

↩️ Restaurar GRUB anteriormente / originalmente: en el programa, con un solo botón, Restaurar GRUB originalmente, deja el GRUB como nuevo, como antes.

---

## 📦 AppImage

[![Descargar AppImage](https://lunagave.info/wp-content/uploads/2026/12/appimage-boton.png)](https://lunagave.info/wp-content/uploads/2026/12/grub-luna-1.0-x86_64.appimage)

**AppImage:** un solo archivo, sin instalar y sin comandos. Bájalo, dale permiso de ejecución y doble clic. Funciona en cualquier distro Linux.

---

## 📦 Repositorio propio

El repositorio propio ya está en vivo: https://lunagave.info/repo/

**Paso 1: registra el repositorio**

Arch — agrega a `/etc/pacman.conf`:

```
[luna]
SigLevel = Optional TrustAll
Server = https://lunagave.info/repo/arch/$arch
```

Debian:

```bash
echo "deb [trusted=yes] https://lunagave.info/repo/debian stable main" | sudo tee /etc/apt/sources.list.d/luna.list && sudo apt update
```

**Paso 2: instala**

Arch:

```bash
sudo pacman -Sy luna-wallpaper grub-luna
```

Debian:

```bash
sudo apt install luna grub-luna
```

