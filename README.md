<div align="center">

<img src="https://ztzsoftware.com/img/logo.png" alt="ZTZ Software Logo" width="90" />

# E.V.R.S — Studio & K.R Record (ZTZ Software)

**Editor de Video Automatizado con FFmpeg Nativo, IA Multimodal, Grabador 1080p 60 FPS (NVENC), Escudo Anti-Copyright 4K y Publicación Paralela en YouTube**

[![Descargas Totales](https://img.shields.io/github/downloads/ztzsoftware/descargas-ztz/total?style=for-the-badge&color=00d4ff&label=Descargas)](https://github.com/ztzsoftware/descargas-ztz/releases)
[![Versión Estable](https://img.shields.io/github/v/release/ztzsoftware/descargas-ztz?style=for-the-badge&color=22c55e&label=Estable)](https://github.com/ztzsoftware/descargas-ztz/releases/tag/evrs-V4.0)
[![Versión Beta](https://img.shields.io/github/v/release/ztzsoftware/descargas-ztz?include_prereleases&style=for-the-badge&color=f43f5e&label=Beta)](https://github.com/ztzsoftware/descargas-ztz/releases/tag/evrs-V0.5)
[![GitHub Stars](https://img.shields.io/github/stars/ztzsoftware/descargas-ztz?style=for-the-badge&color=f59e0b&label=Stars)](https://github.com/ztzsoftware/descargas-ztz/stargazers)
[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011%20(64--bit)-0078D6?style=for-the-badge)](https://github.com/ztzsoftware/descargas-ztz/releases)

[Sitio Web Oficial](https://ztzsoftware.com) • [Informe Técnico V 0.5](https://ztzsoftware.com/proyectos/evrs/v5) • [ZTZ Tools Gratis](https://ztzsoftware.com/herramientas) • [Base de Datos Técnica](https://ztzsoftware.com/base-de-datos) • [Soporte](https://ztzsoftware.com/contacto)

> ⭐ **¿Te sirve este software gratuito?** Déjale una **Star** arriba a la derecha para apoyar el desarrollo independiente y ayudar a que más creadores lo descubran.

</div>

---

## Descargas Oficiales (Windows 64-bit)

Todos los instaladores se publican únicamente en **GitHub Releases** con hash **SHA-256** verificable:

| Versión | Estado | Peso | Novedades Clave | Descarga Directa |
| :--- | :--- | :---: | :--- | :---: |
| **E.V.R.S V 0.5** | `Pre-release (Beta)` | **141 MB** | Workspace Dual + K.R Record 60 FPS, Modo Remoto, Anti-Copyright 4K, Coach IA YouTube, Two-Pass 7 Modelos, SQLite y 5 Hilos | [**Descargar .exe**](https://github.com/ztzsoftware/descargas-ztz/releases/download/evrs-V0.5/Instalador_EVRS_0.5.exe) |
| **E.V.R.S 4.0** | `Estable (Latest)` | 1.77 GB | Perfiles Roblox/PVP/RPG, Punch-in Zoom 0.84x, Miniaturas 1080p, Shorts Whisper y Calendario YouTube Studio | [**Descargar .exe**](https://github.com/ztzsoftware/descargas-ztz/releases/download/evrs-V4.0/Instalador_EVRS_4.0.exe) |

---

## Vista Previa de E.V.R.S V 0.5 (Beta)

<p align="center">
  <img src="https://ztzsoftware.com/img/Evrs05-home.png" alt="Workspace Dual E.V.R.S V 0.5 y K.R Record" width="100%" />
</p>

<details>
<summary><b>Ver más capturas de la interfaz (K.R Record, Gestor de Videos, IA &amp; Render y Ajustes)</b></summary>
<br />

**K.R — Kinetik Record (1080p 60 FPS con NVENC y atajo F9):**
![K.R Record](https://ztzsoftware.com/img/kR05.png)

**Gestor de Videos (Subida Masiva x5, Control Celular y Coach IA YouTube):**
![Gestor de Videos](https://ztzsoftware.com/img/Evres05inicio.png)

**Configuración de IA &amp; Render (DSP 0s / GPU IA, Anti-Copyright y Doblaje V.T.S):**
![Configuración IA y Render](https://ztzsoftware.com/img/Evres05iA.png)

**Configuración Global (Intro/Outro, Destino de Discos y Escudo Anti-Copyright):**
![Configuración Global](https://ztzsoftware.com/img/configuraevrs05.png)

</details>

---

## ¿Qué hace único a E.V.R.S V 0.5?

- **100% FFmpeg Nativo + NVIDIA NVENC:** Desacople total de MoviePy (reduciendo el instalador a **141 MB** y eliminando fugas de memoria), con renderizado hasta **4K** y división matemática en formato `MM:SS`.
- **K.R Record Integrado (1080p 60 FPS):** Grabador de pantalla y gameplay acelerado por GPU con monitor de vista previa en vivo, audio dual (sistema + micrófono), atajo global `[F9]` y envío directo a edición IA al terminar.
- **Arquitectura IA Resiliente (Two-Pass + 7 Modelos + Multi-Key):** Motor local de cortes por silencio y energía RMS (`~0,2 s`), reintento automático en segunda fase, pool rotativo de 7 modelos con soporte Multi-Key (140 a 420 videos/día) y **Memoria Editorial local en SQLite** (`< 1 KB/video`) con Escudo Anti-Clonación (`Parte X/N`).
- **Shorts 9:16 Nivel Pro:** Modo **Blur Fill 9:16** (100% del gameplay visible sin recortar los lados), escalado **Lanczos**, calidad **CRF 18 / CQ 19** (hasta 18 Mbps), Hook visual de 3 segundos y subtítulos dinámicos **Whisper**.
- **Escudo Anti-Copyright &amp; Branding:** Detecta y sustituye, silencia o remueve pistas musicales conflictivas usando un banco de 6 pistas libres (**CC0** a 44,1 kHz), inyecta efectos SFX y pega automáticamente tu Intro/Outro.
- **Coach IA YouTube Data API v3:** Analiza hasta **200 videos recientes** de tu canal para calcular tu mejor horario local, mejor día y duración óptima, sugiriendo 5 títulos IA aplicables en 1 clic.
- **Subida Masiva en 5 Hilos + Control Remoto:** Publicación concurrente (`ThreadPoolExecutor x5`) con pre-cronograma ordenado, protección UUID contra `WinError 32`, apagado automático del PC y control desde celular con PIN de 23 caracteres e IP oculta.

---

## Inicio Rápido

1. Descarga **`Instalador_EVRS_0.5.exe`** desde la sección [Releases](https://github.com/ztzsoftware/descargas-ztz/releases/tag/evrs-V0.5).
2. Ejecuta el instalador en Windows 10 u 11 (64-bit).
3. *(Opcional)* Configura tu(s) API Key(s) de Google AI Studio siguiendo la [Guía paso a paso en Academia ZTZ](https://ztzsoftware.com/academia/instalacion-ia) para habilitar la visión artificial multimodal.
4. Selecciona **E.V.R.S Studio** para editar lotes o **K.R Record** para grabar a 60 FPS con `F9`.

---

## Reportar Bugs o Sugerir Juegos

¿Encontraste un fallo o quieres proponer un nuevo perfil de videojuego para auto-edición?
- Abre un ticket en la pestaña **[Issues](https://github.com/ztzsoftware/descargas-ztz/issues)** de este repositorio.
- O escríbenos desde [ztzsoftware.com/contacto](https://ztzsoftware.com/contacto).

---

## English Overview

**E.V.R.S V 0.5 (Beta)** by **ZTZ Software** is a free Windows desktop suite combining **FFmpeg-native AI auto-editing**, **K.R Record (1080p 60 FPS NVENC screen recorder)**, **Zero-Knowledge mobile remote control**, an **Anti-Copyright audio shield (4K output)**, **native YouTube Data API v3 channel analytics**, **9:16 Blur-Fill Shorts (Lanczos / CRF 18 + Whisper)**, a **Two-Pass 7-model AI failover pool with local SQLite editorial memory**, and **5-thread parallel YouTube uploads**.

- **Download V 0.5 Beta (141 MB):** [Instalador_EVRS_0.5.exe](https://github.com/ztzsoftware/descargas-ztz/releases/download/evrs-V0.5/Instalador_EVRS_0.5.exe)
- **Download v4.0 Stable:** [Instalador_EVRS_4.0.exe](https://github.com/ztzsoftware/descargas-ztz/releases/download/evrs-V4.0/Instalador_EVRS_4.0.exe)
- **Full Technical Docs &amp; Free Client-Side Tools:** [ztzsoftware.com](https://ztzsoftware.com)

---

<div align="center">
  Desarrollado por <b>Jean Carlos Contreras (ZTZ Software)</b> • Santiago, Chile<br />
  <sub>Si este proyecto te ayuda a ahorrar horas de edición, considera dejar una ⭐ en el repositorio.</sub>
</div>
