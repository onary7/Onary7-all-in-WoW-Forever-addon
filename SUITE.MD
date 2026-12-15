# Suite de Addons — WoW: Forever 1.60.1

Documento de coordinación para la suite de addons en `onary7/WoW-Forever-Addons` (`## Interface: 16001`, motor Midnight 12.0, `esES`).

## Catálogo de Addons y Módulos del Paquete

| # | Área | Addon / Paquete (versión) | Carpeta(s) | Comandos (`/`) | SavedVariables | Estado |
|---|------|---------------------------|------------|----------------|----------------|--------|
| 1 | Suite Maestra All-In | **Onary7 All In** (`v6.21.0`) | `Onary7AllIn/` | `/o7`, `/allin`, `/onary7` (`/o7 arsenal`, `/o7 mejoras`, `/o7 mapas`, `/o7 leveo`, `/o7 nodos`, `/o7 raros`, `/o7 bistip`, `/o7 craft`, `/o7 mover`, `/o7 servicios`, `/o7 barra`, `/o7 montura`, `/o7 rango`, `/o7 alarmas`, `/o7 prof`, `/o7 ah`, `/o7 pesca`, `/o7 dps`, `/o7 agro`, `/o7 libros`, `/o7 setup`, `/o7 ayuda`) | `Onary7AllInDB`, `DEFlipperDB`, `ProfMasterForeverDB`, `OnaryFisherDB` | Principal (`main`) |
| 2 | Profesiones Nativas Forever | **OnaryCraft** (`v6.21.0`) | `OnaryCraft/` | `/ocraft`, `/o7 craft` | `OnaryCraftDB` | Empaquetado en Release ZIP |
| 3 | Base de Nodos Forever | **Onary7GatherData** (`v6.17.0`, LoadOnDemand) | `Onary7GatherData/` | `/o7 nodos` (`hierbas`, `menas`, `cofres`, `todos`) | Usa `Onary7AllInDB` | En repo + Release ZIP |
| 4 | Guía de Leveo 1–60 | **O7 Path** (16 módulos LoadOnDemand) | `O7Path/` + `O7Path_*` | `/o7path`, `/o7p`, `/o7 leveo` | Propias de `O7Path` | Empaquetado en Release ZIP |
| 5 | Mejoras por Especialización | **OnaryGear** (`v1.4.8`, 12 módulos LoadOnDemand) | `OnaryGear/` + `OnaryGear_*` | `/og`, `/onarygear`, `/o7 mejoras` | `OnaryGearDB`, `OnaryGearCharDB` | Empaquetado en Release ZIP |
| 6 | Profesiones (`1–300`, standalone) | **ProfMasterForever** (`v1.7.2`) | `ProfMasterForever/` | `/pmf`, `/profmaster`, `/profesiones` | `ProfMasterForeverDB` | Standalone intacto (embebido en All-In) |
| 7 | Subastas / DE / Oro (standalone) | **DEFlipper** (`v14.7`) | `DEFlipper/` | `/def` (`/def farm`) | `DEFlipperDB` | Standalone intacto (embebido en All-In) |
| 8 | Pesca y Cocina (standalone) | **OnaryFisher** (`v3.2`) | `OnaryFisher/` | `/of`, `/onaryfisher` | `OnaryFisherDB` | Standalone intacto (embebido en All-In) |
| 9 | Leveo Horda clásico (standalone) | **HordePathForever** (`v0.4.0`) | `HordePathForever/` | `/hpf`, `/hordepath` | `HordePathForeverDB`, `HordePathForeverCharDB` | Standalone archivado (sustituido por `O7 Path` en All-In) |

## Integraciones clave en Onary7 All In v6.21

- **Arsenal → Mejoras por Ranura (`OnaryGearHub.lua`) y Tooltips BiS Forever (`ForeverBiSTooltips.lua`):**
  - Barra lateral de **15 ranuras** (Cabeza, Piernas, Armas, A distancia...) con el icono de tu objeto equipado, insignia `+%` en vivo, comparador superior y artes gráficas oficiales de clase y origen.
  - Filtro estricto `IsEntryUsableNow`: solo muestra objetos que puedes usar **a tu nivel actual** (`reqLevel <= nivel`), con tipo de armadura/escudo válido para tu clase y nivel (Malla/Placas solo >=40), facción compatible y mejora real (`>0%`).
  - Etiqueta dorada `[BiS Forever]` en tooltips para los **529 objetos BiS** (Top 3 por ranura en 25 specs, incluidos exclusivos `27xxxx`/`28xxxx`).
- **Profesiones Nativas Forever (`OnaryCraft`) + Recetas Reales (`ForeverProfRecipesData.lua`):**
  - `OnaryCraft` integra probabilidad exacta de subida `%`, umbrales de color, coste por punto, rutas 1–300, lista de compra, equipo fabricado y buffs directamente en la ventana nativa de Profesiones con logo **7 dorado**.
  - `ProfessionsHub` complementa con 2.177 recetas con niveles exactos de Forever 1.60.1 (`req / amarillo / verde / gris`), Favor y Cola Multi-Alter compartiendo precios e inventario desde `DEFlipperDB`.
- **Armonizaciones Forever Completas (`Data/ForeverAttunements.lua`):**
  - Enriquece directamente **Mazmorras y Bandas → Armonizaciones** (sin ventanas duplicadas) con Onyxia, Núcleo de Magma + Quintaesencia de agua, Guarida de Alanegra, Naxxramas (3 niveles Alba Argenta), Escrito de Dalaran y Saco de dormir acogedor.
- **Nodos de Recolección Forever (`GatherNodes.lua` + `Onary7GatherData/`) y Radar de Raros 12.0 (`RareRadar.lua`):**
  - Carga bajo demanda **24.809 nodos reales deduplicados de WoW: Forever** (12.017 Herboristería, 10.078 Minería, 2.714 Cofres) con pines en `FrameLevel 2500+` sobre las losetas 12.0 del Mapa del Mundo, Minimapa y botón rápido **`Nodos (O7)`** arriba en el Mapa.
  - Detección segura de raros en 12.0 (sin `CLEU`) con tarjeta flotante, sonido, botón seguro `/targetexact` y pines en el Mapa de los **377 raros Classic/Forever** en español (`esES`).
- **Ventanas Nativas Arrastrables (`MovableFrames.lua`) y Caja de Addons del Minimapa 12.0 (`ProQoLV63.lua`):**
  - Permite arrastrar Mapa del Mundo, Profesiones, Personaje, Hechizos, Talentos, Mercader, Buzón, Subasta, Banco, Comercio, etc. recordando su posición (`/o7 mover` · `/o7 mover reset`).
  - Caja de Addons del Minimapa activada de serie: desbloquea `SetFixedFrameStrata`/`SetFixedFrameLevel` en `LibDBIcon`, bloquea reposicionamientos externos con `noop`, escanea `Minimap` + `MinimapBackdrop` + `MinimapCluster` + `LibDBIcon`, abre hacia el centro de la pantalla y se cierra sola tras 6s.
- **Combate 12.0, Procs, Distancia/Agro, Servicios y Consumibles:**
  - Alarmas de procs Forever 12.0 (`ClassAurasHUD.lua`) para las 9 clases (incluyendo Arma Vorágine 5 cargas), **Medidor de Distancia en yardas + Radio visual de Agro del mob** y **Auto-Abalorio de Montura** (`MountTrinketAndRange.lua`), **Mini-Barra segura de Consumibles y Montura** (`QuickConsumablesBar.lua`) y **Anunciador de Profesiones/Mago + Barra de Comercio** (`TradeAnnouncer.lua`).
- **Escudo Anti-Duplicidad (`DupeGuard.lua`) y Centrado Automático (`Shell.lua`):**
  - Detecta automáticamente `OnaryCraft`, `O7Path`, `OnaryGear`, `OneForAll`, `DBM-Core`, `DBM-PvP`, `GTFO`, `ForeverAuras`, `Questie`, `Leatrix_Maps` y recolectores de minimapa.
  - Auto-escala por ancho y altura total (`698px`) con centrado vertical/horizontal automático en cualquier resolución.

## Convenciones técnicas (WoW: Forever 1.60.1 / Motor 12.0)

- **Interface TOC:** `## Interface: 16001`.
- **Seguridad 12.0:** Sin uso de `COMBAT_LOG_EVENT_UNFILTERED`; protección de valores secretos (`issecretvalue`), botones seguros (`SecureActionButtonTemplate`) y passthrough nativo en `C_DamageMeter` / `StatusBar`.
- **Empaquetado binario-seguro (`tools/package_all_in.py`):** Preserva byte a byte los 221 archivos `.lua` comprimidos con `zlib` de `O7Path_Nav*`, sustituye las texturas `wordmark.tga`/`logo.tga` por **`O7 PATH`** + **7 dorado**, y nunca modifica los 4 addons standalone originales (`DEFlipper/`, `ProfMasterForever/`, `HordePathForever/`, `OnaryFisher/`).
