# Onary7-all-in-WoW-Forever-addon (1.60.1)

Colección de addons en español (`esES`) desarrollados y optimizados para **World of Warcraft: Forever** (versión `1.60.1`, motor Midnight 12.0, `## Interface: 16001`).

## Estructura del repositorio

```text
WoW-Forever-Addons/
├── Onary7AllIn/         # Suite All-In v6.18.0 (Arsenal 3D 1:1, OnaryGear Hub, Mazmorras 1:1 +
│                        # Armonizaciones Forever, Radar de Raros 12.0, Tooltips BiS Forever,
│                        # Profesiones, Subastas, Pesca, Combate 12.0 + Procs, Anunciador Prof./Mago,
│                        # Barra Consumibles, Auto-Montura, Distancia/Agro, Correo Pro, QoL, DupeGuard)
├── Onary7GatherData/    # Base de datos LoadOnDemand (24.809 nodos reales de WoW: Forever)
├── HordePathForever/    # Addon standalone original de leveo Horda 1–60 (v0.4.0)
├── ProfMasterForever/   # Addon standalone original de profesiones 1–300 (v1.7.2)
├── DEFlipper/           # Addon standalone original de Subastas, DE y Farmeo (v14.7)
├── OnaryFisher/         # Addon standalone original de Pesca Pro y Cocina (v3.2)
├── tools/               # build_all_in.py y package_all_in.py (empaquetado + release ZIP multi-carpeta)
├── docs/                # Fichas técnicas de cada addon
├── README.md
└── SUITE.md
```

## Instalación rápida (Release Todo-en-Uno — recomendada)

1. Ve a [**Releases**](https://github.com/onary7/WoW-Forever-Addons/releases/latest) y descarga **`Onary7AllIn-v6.18.0.zip`**.
2. Descomprime el contenido directamente dentro de `World of Warcraft/_forever_/Interface/AddOns/`.
   El ZIP incluye 5 bloques listos para funcionar juntos (con carga bajo demanda para ahorrar RAM y emblema **7 dorado** unificado):
   - **`Onary7AllIn/`** — Suite principal (emblema **7 dorado** unificado en el minimapa).
   - **`OnaryCraft/`** — Motor de profesiones nativas de WoW: Forever (probabilidad exacta de subida `%`, umbrales de color, coste por punto, rutas 1–300, lista de compra, equipo fabricado y buffs dentro de la ventana nativa de Profesiones).
   - **`Onary7GatherData/`** — Base de datos bajo demanda con **24.809 nodos reales de WoW: Forever** (Herboristería, Minería y Cofres/Tesoros).
   - **`O7Path/` + `O7Path_*`** (16 carpetas) — Guía de leveo 1–60 en español con rutas, flecha, rastro y Codex.
   - **`OnaryGear/` + `OnaryGear_*`** (12 carpetas) — Motor de cálculo de mejoras por especialización (carga bajo demanda solo para tu clase).
3. Reinicia WoW: Forever y activa **`Onary7 All In`**, **`OnaryCraft`**, **`Onary7GatherData`**, **`O7 Path`** y **`OnaryGear`** en el menú **AddOns** (`## Interface: 16001`).
4. Al entrar por primera vez aparecerá el **Asistente de Configuración Inicial** (`/o7 setup`) para elegir perfil rápido y qué módulos activar o desactivar.

## Características destacadas de Onary7 All In v6.18

- **Arsenal 3D 1:1 + Mejoras por Especialización (`OnaryGear`) + Tooltips BiS Forever (`/o7 bistip`):** Planificador 3D con filtro de nivel, Conjuntos (Banda, Mazmorra, JcJ, Fabricados, del Mundo), Reputación (y Reales), Misiones Especiales, Monturas y Legendarios; pestaña **Mejoras por Spec** con `+%` / `BiS`, origen exacto, botones **Rastrear / Pin Mapa** y etiqueta dorada `★ BiS Forever` en tooltips para los **529 objetos BiS** (25 specs, incluidos exclusivos de Forever).
- **Atlas de Mazmorras, Bandas y Armonizaciones Forever Completas (`/o7 mapas`):** Mapas exactos 1:1 de todas las mazmorras y bandas de Forever con pines de jefes, rutas, botín, tiradas, Reales y **cadenas de armonización completas**: Onyxia, Núcleo de Magma + Quintaesencia de agua, Guarida de Alanegra, Naxxramas, Escrito de Dalaran, Saco de dormir acogedor y todas las llaves.
- **Nodos de Recolección Forever (`/o7 nodos`) y Radar de Mobs Raros 12.0 (`/o7 raros`):** 24.809 nodos reales de Herboristería, Minería y Cofres en Mapa y Minimapa (`Onary7GatherData` bajo demanda, filtrado automático por tus profesiones) + alerta flotante 12.0 segura con sonido y botón `/targetexact` al detectar raros cercanos junto a **377 raros Classic/Forever** en español en el Mapa.
- **Profesiones Nativas (`OnaryCraft`), Subastas y Pesca Unificadas:** Probabilidad de subida `%`, coste por punto y rutas en la ventana nativa (`/o7 craft` · `/ocraft`), 2.177 recetas con niveles reales de WoW: Forever 1.60.1, Favor, Cola Multi-Alter, escaneo AH compartido (`DEFlipperDB`) y Pesca EasyCast.
- **Combate 12.0, Alarmas de Procs y Distancia/Agro:** Alarmas visuales y sonoras de procs Forever 12.0 para las 9 clases (**Arma Vorágine 5 cargas**, Dedos de Escarcha, Buena Racha, Tromba de Misiles, Eclipse, Venganza, Abrumar, Ejecutar, Puntos de Combo, Respuesta, Degollador, Infusión de Luz, Clearcasting...), **Medidor de Distancia en yardas + Radio visual de Agro del mob** (`/o7 rango`, con soporte Sigilo), Mini-DPS/HPS y Mini-Agro passthrough 12.0 (0 errores Lua en combate).
- **Servicios, Comercio, Consumibles y Montura:** Anunciador configurable de Profesiones y Portales/Agua de Mago con escáner de chat, auto-susurro y auto-invitación (`/o7 servicios`), barra en `TradeFrame` (`Poner Agua`/`Poner Comida` + contador de propinas), **Mini-Barra segura de Consumibles y Montura** (`/o7 barra`), **Auto-Abalorio de Montura** (*Zanahoria en un palo*, `/o7 montura`), Correo Pro lateral izquierdo, Mercader limpio, 40 Libros de Biblioteca y Avisos de clase con Puntos de Legado.
- **Escudo Anti-Duplicidad (`DupeGuard`):** Detecta automáticamente módulos complementarios y addons externos para ceder funciones repetidas y evitar avisos, pines o tooltips duplicados.

## Comandos principales

`/o7` · `/o7 arsenal` · `/o7 mejoras` · `/o7 mapas` · `/o7 leveo` · `/o7 nodos` · `/o7 raros` · `/o7 bistip` · `/o7 craft` · `/o7 servicios` · `/o7 barra` · `/o7 montura` · `/o7 rango` · `/o7 alarmas` · `/o7 prof` · `/o7 ah` · `/o7 pesca` · `/o7 dps` · `/o7 agro` · `/o7 libros` · `/o7 qol` · `/o7 setup` · `/o7 ayuda`

## Coordinación

Consulta [SUITE.md](SUITE.md) para ver el catálogo completo de módulos, `SavedVariables`, integraciones y reglas de `DupeGuard`.
