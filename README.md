![Luna mosaico de bienvenida](luna-mosaico-bienvenida.webp)

# 🌙 grub-luna v1.0
Personaliza tu GRUB, fácil, sin perderlo nunca.
Basada en grub-customizer solo como información, crédito a Daniel Richter, su autor original.
![Glass final](media-generation-grub-luna-glass-final-0-ba52cf50-fd84-44dd-b661-f6e95d7c9b6a.webp)
![Poner fondo](media-generation-grub-luna-poner-quitar-fondo-0-bd7848b7-f6dd-4731-9d99-0cad7039a070.webp)
![Iconos bonitos](media-generation-grub-luna-grubs-iconos-bonitos-0-13863d90-e98e-4802-811e-b1ae4de8b5b3.webp)
![Biblioteca](media-generation-grub-luna-biblioteca-0-88380d4b-0edf-4bfc-ba22-b86cc22dd8ae.webp)
![Acerca](media-generation-grub-luna-acerca-actualizado-0-b74ba500-5842-414a-a629-6e101b28885a.webp)
Hecho por Vega & Kiki / Guzman
## 🔄 Diferencias: GRUB viejo y luna

| Característica | GRUB viejo (grub-customizer) | 🌙 grub-luna |
|---|---|---|
| Interfaz | Antiguo, técnico y algo confuso | Moderna, clara y fácil de usar |
| Temas / fondo | Limitado y complicado | Cambia temas y fondos visualmente, con vista previa |
| Seguridad | Si fallaba, podías perder el GRUB | ✅ Copia de seguridad automática y restaura el GRUB original con un solo clic |
| Vista previa | Sin vista previa real | ✅ Vista previa del tema antes de aplicar |
| Resolución | Manual y poco guiado | Fácil de cambiar desde la interfaz |
| Orden de arranque | Difícil de gestionar | Sencillo de reorganizar |
| Tiempo de espera | Poco claro | Ajuste directo y visual |
| Editar configuración | Técnico, con riesgo | Guiado y seguro |
| Enfoque | Solo para usuarios avanzados | Para cualquiera, sin miedo a romper el arranque |

## ✨ ¿Qué es grub-luna?

**grub-luna** es una aplicación en Python con Tkinter, fácil de usar y segura, para personalizar el menú de arranque **GRUB** sin perderlo nunca. Antes de aplicar un tema hace una **copia de seguridad** y permite **restaurar GRUB a su estado original con un solo clic**.

## 🚀 Funciones

- Cambiar el tema
- Cambiar la resolución
- Cambiar el orden de arranque
- Cambiar el tiempo de espera
- Editar el archivo de configuración de GRUB
- Restaurar GRUB de forma segura
- Previsualizar el tema

## 📂 Archivos que admite

- Imágenes (png, jpg, jpeg)
- Archivos de tema (.txt)
- Fuentes (.pf2)
- Archivos de configuración

## ⬇️ Descargar

<a href="https://lunagave.info/wp-content/uploads/2026/12/grub-luna-x86_64.AppImage"><img src="https://lunagave.info/wp-content/uploads/2026/12/grub-luna-appimage.png" alt="Descargar grub-luna AppImage" width="220"></a>

## 💻 Comandos

### <img src="https://cdn.simpleicons.org/archlinux/1793D1" alt="Logo de Arch Linux" width="28" height="28"> Arch Linux y derivados

Copia y pega este solo comando: agrega el repositorio Luna e instala grub-luna:

```bash
grep -qxF '[luna]' /etc/pacman.conf || printf '\n[luna]\nSigLevel = Optional TrustAll\nServer = https://lunagave.info/repo/arch/$arch\n' | sudo tee -a /etc/pacman.conf >/dev/null; sudo pacman -Sy grub-luna
```

### <img src="https://cdn.simpleicons.org/debian/A81D33" alt="Logo de Debian" width="28" height="28"> Debian / Ubuntu y derivados (.deb)

Copia y pega este solo comando: agrega el repositorio Luna e instala grub-luna:

```bash
echo 'deb [arch=all trusted=yes] https://lunagave.info/repo/debian stable main' | sudo tee /etc/apt/sources.list.d/lunagave.list >/dev/null && sudo apt update && sudo apt install -y grub-luna
```

## ⬆️ Actualizar grub-luna

### <img src="https://cdn.simpleicons.org/archlinux/1793D1" alt="Logo de Arch Linux" width="28" height="28"> Arch Linux y derivados

```bash
sudo pacman -Syu grub-luna
```

### <img src="https://cdn.simpleicons.org/debian/A81D33" alt="Logo de Debian" width="28" height="28"> Debian / Ubuntu y derivados (.deb)

```bash
sudo apt update && sudo apt install --only-upgrade -y grub-luna
```

## 🚀 Abrir el programa

### <img src="https://cdn.simpleicons.org/archlinux/1793D1" alt="Logo de Arch Linux" width="28" height="28"> Arch Linux y derivados

```bash
grub-luna
```

### <img src="https://cdn.simpleicons.org/debian/A81D33" alt="Logo de Debian" width="28" height="28"> Debian / Ubuntu y derivados (.deb)

```bash
grub-luna
```

## 🗑️ Borrar grub-luna

Para borrar grub-luna de forma segura: primero pulsa **Restaurar GRUB originalmente** dentro de grub-luna y, después, desinstala el paquete:

### <img src="https://cdn.simpleicons.org/archlinux/1793D1" alt="Logo de Arch Linux" width="28" height="28"> Arch Linux y derivados

```bash
sudo pacman -R grub-luna
```

### <img src="https://cdn.simpleicons.org/debian/A81D33" alt="Logo de Debian" width="28" height="28"> Debian / Ubuntu y derivados (.deb)

```bash
sudo apt remove grub-luna
```

## 🔄 Repositorio propio

Instalación desde el repositorio propio de Luna: https://lunagave.info/repo/ (ver la sección **💻 Comandos**).

---

Hecho con ♥️ por Vega & Kiki / Guzman
