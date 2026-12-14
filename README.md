# Onary7-all-in-WoW-Forever-addon (1.60.1)

Colección de addons en español (`esES`) desarrollados y optimizados para **World of Warcraft: Forever** (versión `1.60.1`, motor Midnight 12.0, `## Interface: 16001`).

## Estructura del repositorio

```text
WoW-Forever-Addons/
├── Onary7AllIn/         # Suite All-In v6.11.4 (Arsenal 3D 1:1, GearQuest Hub, Mazmorras 1:1,
│                        # Profesiones reales Forever, Subastas, Pesca, Combate 12.0, Correo Pro, QoL, DupeGuard)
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

1. Ve a [**Releases**] y descarga **`Onary7AllIn-v6.11.4.zip`**.
2. Descomprime el contenido directamente dentro de `World of Warcraft/_forever_/Interface/AddOns/`.
3. Reinicia WoW: Forever
4. Al entrar por primera vez aparecerá el **Asistente de Configuración Inicial** (`/o7 setup`) para elegir perfil rápido y qué módulos activar o desactivar.

## Características destacadas de Onary7 All In v6.11

- **Arsenal 3D 1:1 + Mejoras por Especialización:** Planificador 3D con filtro de nivel, Conjuntos de Banda, Mazmorra, JcJ, Fabricados y del Mundo, Reputación (y Reales), Misiones Especiales, Monturas y Legendarios; pestaña **Mejoras por Spec** con `+%` / `BiS`, origen exacto, botones **Rastrear / Pin Mapa** y resumen rápido deshabilitable en Inicio.
- **Atlas de Mazmorras y Bandas 1:1:** Mapas exactos de todas las mazmorras y bandas de Forever (incluidas las nuevas) con pines de jefes, rutas, botín, tiradas, Reales y Attunements + botón `Atlas Mazm. (O7)` encajado en el Mapa del Mundo.
- **Profesiones, Subastas y Pesca Unificadas:** 2.177 recetas con niveles reales de WoW: Forever 1.60.1 (`req <= nivel < gris`), Favor, Cola Multi-Alter, escaneo AH compartido (`DEFlipperDB`) y Pesca EasyCast.
- **Combate 12.0 y Comodidad (QoL):** Mini-DPS/HPS y Mini-Agro passthrough 12.0 (0 errores Lua en combate), Barra de Maná/Energía/Auto-Disparo, GTFO, BossAlerts, ClassAurasHUD, Correo Pro lateral izquierdo, Mercader limpio con barra ProfMaster centrada, 40 Libros de Biblioteca y Avisos de clase con Puntos de Legado.
- **Escudo Anti-Duplicidad (`DupeGuard`):** Detecta `O7 Path`, `GearQuestForever`, `OneForAll`, `DBM`, `GTFO`, `ForeverAuras`, `Questie` y `Leatrix Maps` y cede automáticamente funciones repetidas (vuelos, mapa, tracker de estancia, marcas, auto-misiones, auto-vendedor y tooltips) para que nunca haya duplicados.

## Comandos principales

`/o7` · `/o7 arsenal` · `/o7 mejoras` · `/o7 mapas` · `/o7 leveo` · `/o7 prof` · `/o7 ah` · `/o7 pesca` · `/o7 dps` · `/o7 agro` · `/o7 libros` · `/o7 qol` · `/o7 setup` · `/o7 ayuda`

## Coordinación

Consulta [SUITE.md](SUITE.md) para ver el catálogo completo de módulos, `SavedVariables`, integraciones y reglas de `DupeGuard`.

