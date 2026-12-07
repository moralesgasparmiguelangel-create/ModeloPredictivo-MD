# Análisis y predicción de la demanda de productos mediante árboles de decisión en Weka

Proyecto de minería de datos desarrollado bajo la metodología **CRISP-DM**, cuyo objetivo es analizar el comportamiento de venta de productos en una cadena de supermercados y evaluar modelos predictivos en **Weka** para respaldar la gestión de inventario, niveles de reorden y la toma de decisiones comerciales.

---

## 1. Descripción del problema

En operaciones de supermercado con alto volumen de referencias y productos perecederos, estimar la demanda (`units_sold`) permite reducir quiebres de stock, evitar sobrestock y evaluar el impacto de promociones, precios y estacionalidad.

* **Dataset base:** `BD_limpio_transacciones_SuperMarket.csv`
* **Dimensiones:** 120,000 registros transaccionales, 730 días de operación, 200 tiendas y 5,000 productos.
* **Variable objetivo:** `units_sold` (unidades vendidas por transacción).

---

## 2. Metodología (CRISP-DM)

1. **Comprensión del negocio:** Definición del problema de inventario, stock de seguridad y rotación de productos.
2. **Comprensión de los datos:** Exploración de variables temporales, de tienda, producto, promociones e inventario (`selling_price`, `discount_percent`, `promotion_active`, `shelf_life_days`, `reorder_level`, `safety_stock`, `stock_before_transaction`, entre otras).
3. **Preparación de los datos:**
   * Eliminación de identificadores de alta cardinalidad (`basket_id`, `product_id`, `store_id`) y fechas crudas para evitar sobreajuste.
   * Incorporación de variables temporales derivadas (`month`, `day_of_week`, `season`, `is_holiday`, `payday_period`, `shopping_peak_period`).
   * Exportación a formato `.arff` para modelado en Weka y discretización de `units_sold` en 3 rangos nominales para clasificación.
4. **Modelado:** Entrenamiento y validación mediante *Percentage Split* (**80%** entrenamiento / **20%** prueba — 24,000 instancias de evaluación) utilizando árboles de decisión en Weka:
   * **REPTree:** Predicción numérica continua de `units_sold`.
   * **J48 (C4.5):** Clasificación de `units_sold` discretizado en 3 intervalos: `(-inf-6.5]`, `(6.5-10.5]`, `(10.5-inf)`.
5. **Evaluación:** Contraste de métricas estadísticas y análisis de viabilidad operativa.

---

## 3. Resultados obtenidos en Weka

| Métrica / Criterio | REPTree (Regresión) | J48 (Clasificación) |
| :--- | :--- | :--- |
| **Variable objetivo** | Numérica (1 a 40, media 8.51) | Nominal discretizada (3 clases) |
| **Validación** | Percentage split (80% / 20%) | Percentage split (80% / 20%) |
| **Tiempo de construcción** | 1.39 s | 1.55 s |
| **Métrica principal** | Coeficiente de correlación: `0.0038` | Instancias clasificadas correctamente: `34.56%` (8,294 / 24,000) |
| **Acuerdo / Error relativo** | Relative absolute error: `100.04%` | Estadístico Kappa: `0.0041` \| RAE: `99.84%` |
| **Errores / Discriminación** | MAE: `3.4116` \| RMSE: `4.3372` | MAE: `0.4409` \| ROC Area promedio: `0.502` |

> **Hallazgo clave de evaluación:** Tanto el coeficiente de correlación cercano a cero en REPTree (`0.0038`) como el estadístico Kappa (`0.0041`) y el área ROC (`0.502`) en J48 demuestran que, a nivel de transacción individual, las variables estáticas por fila presentan alta variabilidad y baja señal discriminativa por sí solas.

---

## 4. Conclusiones y trabajo futuro

* **Viabilidad técnica:** El flujo de limpieza, transformación a `.arff` y evaluación comparativa en Weka permite diagnosticar con rigor el comportamiento de los datos antes de desplegar reglas de inventario.
* **Líneas de mejora:** Para incrementar la capacidad predictiva en futuras iteraciones, se recomienda agregar la demanda por periodo (diario o semanal) y por segmento (tienda/departamento), además de incorporar variables históricas rezagadas (*lags* y promedios móviles).

---

# 5. Herramientas utilizadas

* Weka 3.8+: Preprocesamiento, filtros supervisados/no supervisados, algoritmos REPTree y J48.
* Kaggle: Fuente para la base de datos utilizada en el proyecto.
* Google Sheets (Hojas de cálculo): Limpieza y preparación inicial del dataset.
* Git & GitHub: Control de versiones y documentación del repositorio.

---

## 6. Estructura del repositorio

```text
├── datos/
│   ├── BD_limpio_transacciones_SuperMarket.csv
│   └── BD_Weka_Demanda_Inventario.arff
│   └── SuperMarket_Corregido.arff
├── resultados_weka/
│   ├── reptree_output.txt
│   └── j48_output.txt
│   └── Resultados_Corregidos.txt
├── docs/
│   └── Reporte_Proyecto_Demanda.pdf
└── README.md
