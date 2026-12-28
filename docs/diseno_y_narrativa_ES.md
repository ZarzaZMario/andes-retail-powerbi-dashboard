# Andes Retail Group — Diseño y narrativa (ES)

#### Vista Overview — ¿Cómo ha evolucionado el ingreso total entre 2024 y 2025?

Esta vista ofrece un diagnóstico ejecutivo del desempeño comercial de Andes Retail Group en 2024 y 2025, diseñado para leerse de lo general a lo particular.

**KPIs incluidos y justificación:**
- **Ingresos totales:** mide el volumen global de ventas del negocio.
- **Utilidad:** muestra la ganancia real generada tras descontar costos.
- **Margen %:** permite evaluar la rentabilidad relativa y verificar si es consistente entre segmentos y regiones.
- **Pedidos:** refleja el volumen operativo de transacciones detrás de los ingresos.

**Gráficos elegidos y justificación:**
- **Evolución mensual de ingresos totales (gráfico de líneas):** ideal para series temporales; permite detectar de inmediato la tendencia y los patrones estacionales mes a mes.
- **Ingresos y margen de rentabilidad por segmento (gráfico combinado de columnas y línea):** permite comparar dos escalas distintas en un mismo visual (ingresos en dinero vs. margen en porcentaje) para identificar qué segmento aporta más negocio y si cambia su rentabilidad.
- **Ingresos y utilidad por categoría de producto (gráfico de barras horizontales agrupadas):** facilita comparar lado a lado ingresos y utilidad en las cuatro categorías sin encimar etiquetas.
- **Ingresos por país y región (gráfico de barras horizontales con jerarquía):** ordena y compara claramente el desempeño geográfico, haciendo evidente que Perú y Chile lideran frente a Colombia.

**Jerarquía visual:**
1. **Encabezado:** título a la izquierda y filtro de año a la derecha para acotar el periodo de inmediato.
2. **Fila superior de KPIs:** cuatro tarjetas con los indicadores clave para entender el estado del negocio en segundos.
3. **Cuadrícula 2×2:** arriba, tendencia temporal y rentabilidad por segmento; abajo, desglose por categoría de producto y por país/región.

**Filtros:**
- **Año (`Fecha_Pedido`):** selector de botones en la esquina superior derecha que filtra toda la página entre 2024, 2025 o el acumulado.

---

#### Vista Detalle — ¿Por qué cayeron, subieron o se mantuvieron los ingresos?

Esta vista profundiza en las causas detrás de la evolución de los ingresos que muestra el Overview, comparando 2024 contra 2025.

**Gráficos elegidos y justificación:**
- **Ingresos por estación, 2024 vs. 2025 (gráfico de columnas agrupadas):** compara lado a lado los ingresos de cada estación en ambos años, lo que permite ubicar en qué temporada se concentró la variación. Las estaciones corresponden al hemisferio sur, donde opera la empresa, por lo que Verano abarca de diciembre a febrero.
- **Ingresos por nivel de venta, 2024 vs. 2025 (gráfico de barras horizontales agrupadas):** con base en la columna condicional `Nivel_Venta` (pedidos con ingresos mayores o iguales a $1,000 se clasifican como Venta Alta y el resto como Venta Baja), muestra cuánto aporta cada tipo de pedido al negocio y cuál explica el cambio entre años.
- **Tabla resumen por país:** presenta pedidos, clientes únicos, ingresos, utilidad y margen % de Chile, Colombia y Perú, con totales. Permite comparar volumen y rentabilidad por mercado y confirma que el margen se mantiene estable en 35% en los tres países.

**Jerarquía visual:**
1. **Encabezado:** título centrado.
2. **Filtros:** justo debajo del título, para acotar periodo y país antes de leer los gráficos.
3. **Gráficos centrales:** ingresos por estación e ingresos por nivel de venta, lado a lado.
4. **Base:** tabla resumen centrada, como referencia numérica.

**Filtros:**
- **Año y mes (`Fecha_Pedido`):** selector de lista en la parte superior izquierda; se puede filtrar por año o desplegar cada año para elegir meses específicos.
- **País:** selector de botones en la parte superior derecha para analizar Chile, Colombia o Perú por separado.

---

#### Narrativa SCQA — Vista Detalle

**S (Situación):**
Andes Retail Group opera en Chile, Colombia y Perú, y cerró 2024 con alrededor de $2.86M en ingresos, cifra que sirve de referencia para evaluar 2025.

**C (Complicación):**
En 2025 los ingresos bajaron a $2.67M. La variación no fue pareja: Verano (diciembre a febrero, por estar en el hemisferio sur) es la temporada más fuerte del negocio y fue donde más cayeron las ventas, de $1.22M a $1.02M.

**Q (Pregunta):**
¿Por qué cayeron, subieron o se mantuvieron los ingresos entre 2024 y 2025?

**A (Respuesta):**
La caída se explica principalmente por menos ingresos en pedidos de Venta Alta (de $1,000 o más), que pasaron de $2.08M a $1.90M, concentrados en Verano. Las ventas bajas ($0.78M vs. $0.77M) y las demás estaciones se mantuvieron prácticamente estables. El margen de utilidad se mantuvo constante en 35% en los tres países, por lo que el problema es de volumen de ventas de alto valor y no de rentabilidad. Además, Colombia ($1.35M) está claramente por debajo de Perú ($2.16M) y Chile ($2.03M), lo que la convierte en el mercado con mayor oportunidad de crecimiento.

---

#### Narrativa SCQA — Vista Overview

**S (Situación):** Entre 2024 y 2025, Andes Retail Group generó $5.53M en ingresos y $1.94M de utilidad en 5,000 pedidos, con un margen de 35%.

**C (Complicación):** En 2025 los ingresos fueron de $2.67M frente a cerca de $2.86M en 2024, una baja aproximada de 7%, con picos estacionales en diciembre–enero y caídas en junio–agosto.

**Q (Pregunta):** ¿Cómo ha evolucionado el ingreso total y dónde se concentra el negocio?

**A (Respuesta):** Los ingresos bajaron sin perder rentabilidad. Los segmentos Premium y Estándar concentran cerca del 90% de los ingresos, las categorías están equilibradas, y Perú y Chile lideran frente a Colombia.
