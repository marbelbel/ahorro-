# Reglas financieras de Ahorra+

Todos los importes se guardan como céntimos enteros (`Long`), no como números de coma flotante.

## Saldo disponible

`saldo inicial + ingresos - gastos - aportaciones a objetivos`

Las aportaciones a objetivos son movimientos de tipo `SAVING`. Se restan del saldo disponible y se suman al progreso del objetivo. Borrar una aportación vinculada actualiza el saldo reservado del objetivo dentro de una transacción de base de datos. Eliminar un objetivo elimina sus aportaciones vinculadas, por lo que el dinero vuelve a estar disponible.

## Integridad

- Las aportaciones se guardan junto con la actualización del objetivo en una transacción Room.
- No se permite aportar más dinero del saldo disponible.
- No se permite aportar más de lo que falta para alcanzar la meta.
- No se permite editar una aportación como si fuera un ingreso o gasto normal.
- Al eliminar movimientos se actualiza también el objetivo relacionado.
- El saldo inicial y la preferencia de privacidad se escriben de forma transaccional.
