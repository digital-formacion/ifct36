# IFCT36 · Excel avanzado

Recursos interactivos de la especialidad formativa **IFCT36**
(100 horas, familia Informática y comunicaciones, área Sistemas y
telemática). Los códigos QR del libro llevan a estas páginas:

| Código | Tipo | Recurso |
|---|---|---|
| U1-01 | Ejecuta | Cuaderno de la unidad: referencias, condicionales, búsquedas, financieras y optimización |
| U1-02 | Compruébalo | Test de la unidad: herramientas y funciones de nivel medio |
| U2-01 | Ejecuta | Cuaderno de la unidad: tablas dinámicas, préstamos, escenarios y liquidaciones |
| U2-02 | Compruébalo | Test de la unidad: herramientas y funciones avanzadas |

Web: <https://digital-formacion.github.io/ifct36/>

## Cómo funcionan los cuadernos

Los cuadernos se abren en **JupyterLite** y se ejecutan en el navegador
con Python (Pyodide), sin instalar nada. Repiten en Python, con la
biblioteca estándar, los cálculos que el libro hace en Excel: sumas y
cuentas con criterios, búsquedas, una tabla dinámica, la cuota y los
intereses de un préstamo, Buscar objetivo, el reparto óptimo de Solver,
la agrupación por meses, el campo calculado del precio medio, el VAN y
la TIR con su tabla de datos y sus escenarios, el cuadro de
amortización, la limpieza de texto, las funciones de base de datos y la
función de liquidación de los socios. Cada apartado termina con una
comprobación contra las cifras del libro.

En un ordenador funcionan igual con Jupyter, Python 3.14 y
`pip install -r requirements.txt`.

## Estructura

- `contenido/notebooks/u1/` y `contenido/notebooks/u2/`: los cuadernos
  y su carpeta `datos/`.
- `contenido/tests/`: preguntas de los tests de autoevaluación.
- `recursos.csv`: código, tipo, título y destino de cada recurso.
- `herramientas/construir.py`: genera la web en `_site/`; con
  `--sin-lab --libro main.tex` regenera el bloque de recursos del libro.
- `.github/workflows/pages.yml`: ejecuta los cuadernos con Python 3.14 y
  publica la web en GitHub Pages.

## Datos

`socios.csv`, `productos.csv`, `precios.csv`, `entregas.csv`,
`clientes.csv`, `pedidos.csv` e `importados.txt`: datos ficticios de la
Cooperativa Vega Alta generados para el libro con semilla fija,
publicados con licencia CC0. Están separados por punto y coma, con la
coma como separador decimal, como los exporta Excel con la
configuración regional de España.

## Aviso

Este sitio no es un sitio oficial de ningún organismo público. No usa
cookies ni recoge, guarda o envía ningún dato: los tests se corrigen en
el propio navegador y los cuadernos trabajan solo en la memoria de la
pestaña.
