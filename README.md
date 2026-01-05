# GlowUp ✨

**Tu compañero emocional diario.**  
GlowUp es una Progressive Web App (PWA) diseñada para ser un espacio seguro, humano y libre de juicios, donde puedes registrar tu crecimiento personal.

Esta versión **Beta** sirve como base técnica estable para verificar la funcionalidad PWA (instalación offline, service workers) sin depender de frameworks complejos.

## 🚀 Características
- **PWA Pura**: Construida solo con HTML, CSS y JavaScript. Sin dependencias.
- **Instalable**: Añádela a tu pantalla de inicio en Android, iOS y Escritorio.
- **Offline First**: Funciona sin conexión gracias a `service-worker.js`.
- **Diseño Emocional**: Interfaz limpia, suave y acogedora.

## 🛠️ Estructura del Proyecto

```
glowup/
├── index.html          # Punto de entrada principal y lógica UI
├── manifest.json       # Configuración de la PWA (nombre, colores, iconos)
├── service-worker.js   # Script para caché y modo offline
├── .gitignore          # Archivos a ignorar en git
├── README.md           # Documentación
└── assets/
    ├── icons/          # Iconos de la aplicación (SVG/PNG)
    └── styles/
        └── main.css    # Estilos globales y variables CSS
```

## 💻 Cómo usar localmente

1.  Este proyecto no requiere `npm install` ni `node_modules`.
2.  Para probarlo, simplemente necesitas un servidor web estático local (los Service Workers requieren HTTPS o localhost).
    - Opción A (Python): `python3 -m http.server 8000`
    - Opción B (VS Code): Instala la extensión "Live Server" y haz clic en "Go Live".
3.  Abre tu navegador en `http://localhost:8000`.

## ☁️ Cómo desplegar en GitHub Pages

1.  Crea un **nuevo repositorio público** en GitHub (ej: `glowup-app`).
2.  Inicializa git en esta carpeta:
    ```bash
    git init
    git add .
    git commit -m "Initial commit of GlowUp PWA"
    git branch -M main
    git remote add origin https://github.com/TU_USUARIO/glowup-app.git
    git push -u origin main
    ```
3.  En GitHub, ve a **Settings** > **Pages**.
4.  En "Source", selecciona `Deploy from a branch`.
5.  Branch: `main` / folder: `/(root)`.
6.  Guarda los cambios. GitHub te dará una URL (ej: `https://tu-usuario.github.io/glowup-app/`).
7.  ¡Listo! Entra a esa URL desde tu móvil para instalarla.

## 📱 Notas sobre Iconos
El proyecto incluye un icono SVG por defecto en `assets/icons/icon.svg`.
Para mejor compatibilidad en todos los dispositivos (especialmente Apple y versiones antiguas de Android), se recomienda reemplazar este archivo con versiones PNG:
- `assets/icons/icon-192.png` (192x192 px)
- `assets/icons/icon-512.png` (512x512 px)
Y actualizar `manifest.json` para que apunte a los PNGs.

---
*Hecho con intención y calma.*
