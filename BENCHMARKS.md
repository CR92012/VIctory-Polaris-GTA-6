
# LÍNEA BASE - Antes de Optimizaciones

## Compilación: Rust/Cargo ( nightly + target-wasm32-unknown-unknown para shaders)
## GPU Objetivo: AMD Radeon RX 590 (Polaris/GCN4)

## FPS Registrado: ~1 FPS (frame time ~1000ms)
## Texturas: Corruptas / deformadas
## Geometría: Parcialmente visible
## Iluminación: Funciona parcialmente

## Configuración de Sistema:
- GPU Principal: AMD Radeon RX 590 8 GB
- VRAM Utilizada: ~7.2 GB (alto uso)
- CPU Ryzen 5 8600G - Usos variados
- RAM DDR5 16 GB

## Problemas Críticos Identificados:
1. Texturas con corrupción sistemática (P0/P1)
2. Rendimiento insuficiente para gameplay real
3. Sincronización posiblemente ineficiente entre CPU/GPU
