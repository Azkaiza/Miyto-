# Mityo IDE

IDE de escritorio nativo y local-first construido sobre Rust y Floem (basado en Lapce), diseñado con una estética editorial/risográfica limpia (`Mityo Archival Paper` y `Mityo Cyanotype Negative`), sin telemetría ni servicios en la nube.

### Características principales
- **Nativo en Rust + Floem:** Editor rápido, explorador de archivos, terminal integrada, búsqueda global, soporte LSP y gramáticas `tree-sitter` empaquetadas localmente.
- **Identidad visual original:** Diseño de 4 zonas con reglas rectas de `1 px`, tipografía ligera y paletas monocromáticas en papel de archivo y cianotipo negativo.
- **Privacidad estricta:** Sin cuentas, sin nube y sin conexiones salientes en tiempo de ejecución.
- **Agente local opcional:** Integración revisable mediante *diffs* y confirmación explícita conectada exclusivamente por *loopback* (`127.0.0.1`, compatible con LM Studio).
