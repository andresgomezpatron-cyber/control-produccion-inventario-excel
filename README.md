# control-produccion-inventario-excel
Tablero en Excel para controlar producción e inventario (datos ficticios).

# Control de producción e inventario (Excel)

![Tablero](tablero.png)

## Problema
¿Dónde se pierde producción y qué materiales están por agotarse?

## Datos
Datos ficticios de una planta de plásticos (julio a septiembre de 2026).

## Proceso
- Limpieza con Power Query (duplicados, fechas y textos inconsistentes)
- Indicadores de cumplimiento y desperdicio
- Tablas y gráficos dinámicos
- Control de stock con SUMAR.SI.CONJUNTO

## Hallazgos y recomendaciones
1. El turno noche tiene más desperdicio (4,5 %): revisar ajuste de máquinas y supervisión.
2. INY-01 cumple menos (90,0 %) y suma 6.715 minutos de parada: programar mantenimiento preventivo.
3. Poliestireno y polipropileno están bajo el mínimo: reponer, empezando por el poliestireno.

## Herramientas
Excel, Power Query, tablas dinámicas
