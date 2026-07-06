# 🥤 Data Warehouse — The Drinking Company (TDC)

Solución de Business Intelligence de punta a punta para una distribuidora de bebidas que opera en el mercado estadounidense: diseño dimensional, proceso ETL en SSIS y dashboard gerencial en Power BI con 17 reportes de negocio.

**Trabajo Práctico Final — Bases de Datos II · Tecnicatura Universitaria en Inteligencia Artificial (UNR)**

![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)
![SSIS](https://img.shields.io/badge/SSIS-Visual%20Studio%202022-5C2D91?style=flat&logo=visualstudio&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)

---

## Índice

- [El problema](#el-problema)
- [Arquitectura](#arquitectura)
- [Fuentes de datos](#fuentes-de-datos)
- [Modelo dimensional](#modelo-dimensional)
- [Proceso ETL](#proceso-etl)
- [Dashboard — hallazgos principales](#dashboard--hallazgos-principales)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Cómo reproducirlo](#cómo-reproducirlo)
- [Descargas](#descargas)
- [Autores](#autores)

---

## El problema

TDC acumuló datos de ventas en sistemas heterogéneos a lo largo de cuatro años: ventas históricas en SQL Server (2006–2008), ventas actuales en MySQL (desde 2009), clientes en archivos XML, empleados y feriados en Excel, y productos/stock en archivos de texto plano. Cada área operaba de forma aislada, sin posibilidad de análisis cruzado.

La dirección necesitaba respuestas concretas: qué productos discontinuar, qué vendedores son más prometedores, si las bebidas *diet* estaban perdiendo popularidad, cómo se comportan los clientes más valiosos y cómo proyectar ventas para 2011. Ninguno de los sistemas operacionales existentes podía responder esas preguntas de forma integrada, y consultarlas directamente sobrecargaba las bases transaccionales.

## Arquitectura

```
5 fuentes heterogéneas (SQL Server · MySQL · XML · Excel · TXT)
        │
        ▼
Staging Area (STG_TDC)        ← SQL Server local, carga cruda sin transformar
        │
        ▼
Data Warehouse (TDC_DW)       ← Esquema estrella: 6 dimensiones + 2 tablas de hechos
        │
        ▼
Dashboard Power BI            ← 17 reportes gerenciales en 9 páginas temáticas
```

**Stack:** SQL Server · SSIS (Visual Studio 2022, 64-bit) · MySQL (ODBC) · Power BI Desktop

## Fuentes de datos

| Fuente | Formato | Contenido | Tablas STG destino |
|---|---|---|---|
| SQL Server (Azure) | OLE DB | Ventas históricas 2006–2008 | `STG_HISTORY_SALES` |
| MySQL | ADO.NET + ODBC | Ventas actuales, descuentos, precios | `STG_BILLING`, `STG_BILLING_DETAIL`, `STG_DISCOUNTS`, `STG_PRICES` |
| XML | Flat File | Clientes minoristas y mayoristas | `STG_CUSTOMERS` |
| Excel (.xlsx) | OLE DB ACE | Empleados y feriados | `STG_EMPLOYEES`, `STG_HOLIDAYS` |
| Texto plano | Flat File | Productos, stock, regiones geográficas | `STG_PRODUCTS`, `STG_STOCK`, `STG_REGIONS` |

## Modelo dimensional

Esquema estrella con snowflake parcial en la dimensión de producto.

| Tabla | Descripción |
|---|---|
| `DIM_FECHA` | Calendario 2000–2009, con jerarquía día/mes/trimestre/semestre/año y marca de feriado |
| `DIM_CLIENTE` | 686 clientes (R = minorista, W = mayorista). Geografía desnormalizada |
| `DIM_EMPLEADO` | Empleados con fecha de ingreso y nacimiento para cálculos *point-in-time* |
| `DIM_PRODUCTO` | 42 productos, con FK a `DIM_RUBRO` y `DIM_PRESENTACION`, y flag `es_diet` |
| `DIM_RUBRO` | Beer, Cola, Energy Drink, Juice, Soda |
| `DIM_PRESENTACION` | Volumen en cm³ y tipo de envase (lata / botella) |
| `FCT_VENTAS` | **1.716.606 filas** — una fila por ítem de factura, integrando SQL Server + MySQL |
| `FCT_STOCK` | **984 filas** — movimientos de entrada de stock, 2002–2004 |

![Modelo dimensional](img/modelo_dimensional.png)

### Decisiones de diseño destacadas

- **Campos *point-in-time* en `FCT_VENTAS`** — `edad_cliente`, `edad_empleado`, `antiguedad_empleado` y `grupo_etario` se calculan a la fecha exacta de cada venta, no en las dimensiones. Así, un cliente que tenía 35 años en 2006 no aparece con 39 en registros de ese año.
- **`grupo_etario` como VARCHAR** — se almacena como rango legible (`"20-39"`, `"40-50"`, `"51-65"`, `"66+"`) en lugar de un entero, para facilitar el análisis directo en Power BI sin *lookups* adicionales.
- **Registros desconocidos con id = -1** — implementados en `DIM_CLIENTE`, `DIM_EMPLEADO` y `DIM_PRODUCTO` para manejar `NULL`s en la tabla de hechos sin perder filas de venta.
- **Precios *point-in-time*** — cada venta usa el precio vigente a su fecha mediante `COALESCE` con subconsulta ordenada; para ventas anteriores al primer registro de precio se usa el más antiguo disponible.
- **`region_venta` como dimensión degenerada** en `FCT_VENTAS` — se descartó una `DIM_GEOGRAFIA` separada en el modelo final.
- **Stock como movimientos** — `FCT_STOCK` registra entradas de inventario tal como existen en la fuente. No se infiere stock acumulado ni se cruza con ventas, ya que los períodos no se solapan (stock: 2002–2004, ventas: 2006–2009).

## Proceso ETL

Implementado en SSIS con dos capas orquestadas por paquetes maestros:

- **`PKG_MASTER_STG`** → carga las tablas de staging desde las 5 fuentes origen.
- **`PKG_MASTER_DW`** → ejecuta un task `INIT_DW` (recrea la base desde cero para garantizar reproducibilidad) seguido de los 8 *stored procedures* de carga del DW, en secuencia.

Toda la lógica de limpieza y transformación vive en los *stored procedures* (dentro de `TDC_DW_Create.sql`), no en los paquetes SSIS. Esto facilita el mantenimiento y permite re-ejecutar cualquier SP de forma individual desde SSMS.

Algunas transformaciones destacadas:

- `SP_LOAD_DIM_FECHA` genera el calendario completo 2000–2009 y marca feriados desde `STG_HOLIDAYS`.
- `SP_LOAD_DIM_CLIENTE` corrige fechas de nacimiento inválidas, normaliza ZIPCODEs de 4 dígitos y cruza con `STG_REGIONS` para obtener la región.
- `SP_LOAD_FCT_VENTAS` calcula precios vigentes por fecha, aplica el mejor descuento vigente por monto de factura, y resuelve los campos *point-in-time*, integrando las dos fuentes de ventas en una sola tabla de hechos.
- `SP_LOAD_FCT_STOCK` normaliza el formato de fecha (a.m./p.m. → AM/PM) y agrupa movimientos de entrada por día y producto.

## Dashboard — hallazgos principales

![Evolución de ventas y comportamiento de clientes](img/dashboard_ventas.png)

Las ventas muestran un patrón estacional consistente a lo largo de todo el período. El volumen en litros y la cantidad de productos adquiridos evolucionan de forma casi idéntica, lo que indica que no hubo cambios significativos en el mix de presentaciones a lo largo del tiempo.

![Ranking geográfico y productos a discontinuar](img/dashboard_geografia.png)

La región South lidera en volumen de ventas, sin diferencias significativas de preferencia de producto entre regiones. *Orval Beer* y *Trappiste Beer* son los candidatos claros a discontinuación, con ventas muy por debajo del resto del catálogo.

![Análisis de empleados — edad, género y antigüedad](img/dashboard_empleados.png)

El género femenino supera al masculino en monto de ventas. Los rangos de mayor rendimiento son 34–41 años para mujeres y 41–49 para hombres. Los empleados con 4 a 6 años de antigüedad son los que mayor volumen venden — la experiencia intermedia es el punto óptimo de rendimiento.

**Otros hallazgos:**

- **Energy Drink:** septiembre es el mes de *menor* venta, no el pico que suponía Marketing. Los picos reales se concentran en junio–julio.
- **Bebidas diet:** no pierden popularidad de forma independiente; la caída de 2009 (datos parciales, hasta agosto) es proporcional para productos diet y no-diet.
- **Bebidas en lata:** no muestran una tendencia decreciente específica frente a otros envases.
- **Segmentación etaria:** el tipo de bebida no es determinante del grupo etario — la distribución de rubros es prácticamente idéntica entre los cuatro segmentos analizados.
- **Pareto (clientes minoristas):** no se confirma. El 20% superior de clientes concentra solo ~28.5% del monto total — la distribución es más homogénea de lo esperado.
- **Proyección Q1 2011:** estabilización estimada en ~$525K mensuales, con intervalo de confianza del 95%.

## Estructura del repositorio

```
├── DW/
│   └── TDC_DW_Create.sql        # DDL completo del Data Warehouse + 8 stored procedures
├── SSIS/
│   ├── TDC_ETL.dtproj           # Proyecto de Visual Studio 2022 (Integration Services)
│   ├── TDC_ETL.slnx
│   ├── PKG_MASTER_STG.dtsx      # Orquesta la carga de staging
│   ├── PKG_MASTER_DW.dtsx       # Orquesta la carga del DW (INIT_DW + 8 SPs)
│   └── PKG_STG_*.dtsx           # Un paquete de carga por fuente de datos
├── PowerBI/
│   └── TDC_powerbi.pbix         # Dashboard con 17 reportes gerenciales, 9 páginas
├── Informe/
│   └── BBDD2-2026-COM2-TPFinal-Grupo14.pdf   # Informe técnico completo
└── img/                          # Capturas del modelo y del dashboard, usadas en este README
```

## Cómo reproducirlo

**Software necesario:** SQL Server (2019+) y SQL Server Management Studio · Visual Studio 2022 con la extensión SSIS · Power BI Desktop · Driver ODBC de MySQL.

1. **Base de datos origen:** el TP provee acceso a instancias en la nube de SQL Server y MySQL con los datos operacionales de origen (ver enunciado). También pueden restaurarse/crearse localmente a partir de los archivos `.bak` / `.sql` provistos por la cátedra.
2. **Crear el Data Warehouse:** ejecutar `DW/TDC_DW_Create.sql` en una instancia de SQL Server. Esto crea la base `TDC_DW`, sus tablas y los 8 *stored procedures* de carga.
3. **Ejecutar el ETL:** abrir `SSIS/TDC_ETL.dtproj` en Visual Studio, ajustar los *connection managers* a tus propias fuentes (servidor, credenciales, rutas de archivos planos/Excel/XML) y ejecutar `PKG_MASTER_STG` seguido de `PKG_MASTER_DW`.
4. **Abrir el dashboard:** abrir `PowerBI/TDC_powerbi.pbix` en Power BI Desktop y actualizar el origen de datos para que apunte a tu instancia de `TDC_DW`.

## Descargas

| Recurso | Enlace |
|---|---|
| Backup de la base `TDC_DW` (.bak) | [Google Drive](https://drive.google.com/file/d/1cCrbPUkimfRfs4SpLGOs5HqN2JY8MdBS/view?usp=drive_link) |

## Autores

**Grupo 14** — Bases de Datos II, Comisión 2, 2026 · Tecnicatura Universitaria en Inteligencia Artificial (UNR)

- Facundo Torino
- Santiago Giaveno
