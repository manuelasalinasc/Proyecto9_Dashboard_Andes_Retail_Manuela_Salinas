# 🛍️ Andes Retail - Análisis de Ventas, Rentabilidad y Estacionalidad (Power BI)

## 🎯 Objetivo del Proyecto
El objetivo de este proyecto es analizar el desempeño comercial, la rentabilidad y la estacionalidad de **Andes Retail** en **Perú**, **Chile** y **Colombia** durante el periodo **2024–2025**. A través de la exploración visual, segmentación por cliente y análisis detallado en Power BI, se identificaron las categorías más dinámicas, el comportamiento de los segmentos de clientes y el impacto de las estaciones del año en los ingresos.

## 📊 Dimensiones y Métricas Analizadas
El modelo evalúa el desempeño comercial a partir de las siguientes variables y dimensiones clave:
- **Métricas principales:** *Suma de Ingresos* (**$5,53 millones** / $5.531.994), *Ganancia* (**$1,94 millones** / $1.941.749,33), *Margen_%* (**35,10%**) y *Suma de Unidades_Vendidas* (**58 mil**).
- **Geografía y Región:** Países (*Perú*, *Chile*, *Colombia*) y regiones (*Centro*, *Norte*, *Sur*).
- **Catálogo de Productos:** *Deportes*, *Electrónica*, *Hogar* y *Ropa*.
- **Segmentación de Clientes:** *Económico*, *Estándar* y *Premium*, junto con el nivel de operación (*Nivel_Venta*: *Venta alta*, *Venta baja*).
- **Temporalidad y Estacionalidad:** Evolución anual (*2024* vs. *2025*) y comportamiento por estación (*Verano*, *Otoño*, *Primavera*, *Invierno*).

## 🛠️ Herramientas y Funcionalidades Aplicadas
- **Herramienta principal:** Microsoft Power BI Desktop
- **Modelado y Cálculos:** Métricas de ingresos, ganancia, margen porcentual (`Margen_%`), unidades vendidas y clasificación de nivel de venta (`Nivel_Venta`).
- **Visualización e Interactividad:** Tarjetas KPI, gráfico de barras horizontales por categoría, gráfico de líneas para tendencia anual, gráfico de anillo por país, matrices tabulares, segmentadores interactivos (*País*, *Categoría_Producto*, *Segmento_Cliente*, *Estación*) y gráfico de columnas por estación.

## 🔄 Estructura del Reporte
1. **Overview Ejecutivo:**
   - KPIs globales: **$5,53 mill.** en ingresos, **$1,94 mill.** de ganancia, **35,10%** de margen y **58 mil** unidades vendidas.
   - Ingresos por categoría de producto (*Deportes* y *Electrónica* a la cabeza, seguidos de *Hogar* y *Ropa*).
   - Tendencia de ingresos entre **2024** y **2025** y distribución por país: **Perú** lidera con **$2,16 mill. (39,02%)**, seguido por **Chile** con **$2,03 mill. (36,65%)** y **Colombia** con **$1,35 mill. (24,33%)**.
2. **Analisis detallado:**
   - Panel lateral de filtros interactivos por país, categoría, segmento de cliente y estación.
   - Tabla resumen por *Segmento_Cliente* (*Premium*, *Estándar* y *Económico*) comparando ingresos, margen y ganancia.
   - Tabla granular por `ID_Cliente`, `Región`, `Categoría_Producto`, ingresos, ganancia y `Nivel_Venta`.
   - Gráfico de ingresos por estación, encabezado por **Verano** (sobre **$2 mill.**), seguido por *Otoño*, *Primavera* e *Invierno*.

## 📈 Vista Previa del Dashboard
*(Recuerda subir tus capturas recortadas a una carpeta llamada `captures/` en tu repositorio con estos nombres)*

### 1. Overview Ejecutivo
<img width="608" height="356" alt="image" src="https://github.com/user-attachments/assets/4ca0c4b0-f79c-41c6-aca3-3492b8601f10" />

### 2. Análisis Detallado
<img width="452" height="376" alt="image" src="https://github.com/user-attachments/assets/49bd8a52-52e5-433a-bd08-4e262893f593" />


## 💡 Principales Hallazgos y Recomendaciones
- **Liderazgo en Perú y Chile:** Perú (**39,02%**) y Chile (**36,65%**) concentran cerca del **75,7%** de los ingresos totales, mientras que Colombia (**24,33%**) representa una oportunidad de expansión comercial.
- **Peso del Segmento Premium y Estándar:** Los clientes *Premium* (**$2.598.217** en ingresos; **$914.605,16** de ganancia; **35,20%** de margen) y *Estándar* (**$2.436.769** en ingresos; **$851.758,99** de ganancia; **34,95%** de margen) impulsan la mayor parte de la rentabilidad, mientras el segmento *Económico* mantiene el margen más alto (**35,29%**).
- **Fuerte Estacionalidad en Verano:** **Verano** es la temporada con mayores ingresos (superando los **$2 mill.**), frente a una caída marcada en **Invierno**; conviene planificar campañas de inventario y promociones con anticipación antes del pico de verano y reforzar estrategias de rotación en temporadas de menor demanda.
- **Variación Anual (2024–2025):** La serie anual muestra una contracción entre 2024 y 2025, lo que invita a revisar precios, mezcla de categorías y retención por región para recuperar el ritmo de crecimiento.
