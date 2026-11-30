# Evidencia de reproducción

Esta carpeta contiene resultados generados durante una ejecución reproducible
de la arquitectura analítica asociada al artículo.

## Dataset

- Registros originales: 9,994
- Columnas originales: 21
- Registros preparados: 9,994
- Columnas preparadas: 28
- Pedidos únicos: 5,009
- Clientes únicos: 793

## KPI global

- Ventas: 2,297,200.86 USD
- Ganancia: 286,397.02 USD
- Margen: 12.47 %
- Pedidos: 5,009
- Clientes: 793

## Validación funcional

Se evaluaron 20 escenarios con 5 KPI por escenario.

- Escenarios: 20
- KPI: 5
- Comprobaciones: 100
- Correctas: 100
- Fallidas: 0
- Coincidencia funcional: 100 %

La expresión "coincidencia funcional del 100 %" se limita exclusivamente
a los escenarios evaluados y no representa una medida general de accuracy.

## Dry Run de la reproducción actual

- SELECT_ALL: 2.9719 MiB
- SALES_PROFIT: 0.1525 MiB
- CATEGORY_SUMMARY: 0.2936 MiB
- TOP_10_PRODUCTS: 0.4478 MiB

Estos valores corresponden a la ejecución reproducible actual y se mantienen
diferenciados de los valores históricos documentados durante el experimento
original.
