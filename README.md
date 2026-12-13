# EventosU – Modelo de amenazas

Tarea 3 del curso de Ciberseguridad en el Desarrollo (Universidad Galileo).

## Integrantes

| Nombre | Carné |
|---|---|
| Joaquin Marroquin | 20004254 |

## Alcance

Modelo de amenazas del sitio web ficticio **EventosU** en fase de diseño (sin código): sitio web React/CDN, API Node.js, PostgreSQL, bucket de objetos, panel `/admin`, app de Puerta, y las integraciones con Microsoft Entra ID, pasarela de pagos y servicio de correo.
Quedan fuera la seguridad interna de los proveedores externos, los datos de tarjeta (los maneja la pasarela) y el código fuente. Los supuestos (S1–S7) están en el informe, sección 2.

Resumen del resultado: 8 activos, DFD nivel 0 y nivel 1 con 4 límites de confianza y 16 flujos, 25 amenazas STRIDE (14 sobre flujos que cruzan un límite), 5 críticas trazadas a OWASP ASVS 4.0.3 y al pipeline, 1 amenaza aceptada (T14).

## Cómo abrir el modelo

1. Abrir [OWASP Threat Dragon](https://github.com/OWASP/threat-dragon/releases) (versión de escritorio) o la versión web.
2. *Open an existing model* → seleccionar `model/eventosu.json`.
3. Hay dos diagramas: **Nivel 0 – Contexto** y **Nivel 1 – Componentes**. Cada amenaza está en el elemento o flujo afectado (el título empieza con su ID, p. ej. `T01`).
4. Exportar el reporte desde Threat Dragon si se necesita adjuntarlo.

## Contenido

```
eventosu-threat-model/
├── README.md
├── model/eventosu.json     # modelo de Threat Dragon
└── docs/
    ├── informe.pdf         # informe final
    ├── amenazas.csv        # tabla de amenazas (abre en Excel, UTF-8)
    └── img/                # DFD nivel 0/1, árbol de ataque (SVG)
```
