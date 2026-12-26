# Rúbrica de Evaluación — Semana 16

<!-- uso-ia:inicio -->
> [!IMPORTANT]
> **Condición para evaluar:** la entrega incluye `USO-IA.md` completo, según la
> [política de uso de IA](../../docs/uso-de-ia.md). Si falta, se devuelve sin nota y se puede corregir una vez. Ocultar
> el uso de IA se trata como plagio. Declararlo no baja la nota.
<!-- uso-ia:fin -->

## Índices y Funciones Integradas

| # | Criterio | Indicadores de logro | Puntos |
|---|----------|----------------------|--------|
| 1 | **Índices** | Crea un índice `CREATE INDEX`, verifica con `EXPLAIN` que se usa, entiende cuándo NO conviene indexar | 25 |
| 2 | **Funciones de cadena** | Aplica correctamente `UPPER`, `LOWER`, `TRIM`, `SUBSTRING`, `REPLACE`, `CONCAT` | 25 |
| 3 | **Funciones de fecha** | Usa `NOW()`, `DATE_TRUNC`, `AGE`, `EXTRACT`; formatea fechas con `TO_CHAR` | 25 |
| 4 | **Funciones numéricas y CAST** | Aplica `ROUND`, `CEIL`, `FLOOR`; convierte tipos con `CAST` o `::` | 25 |
| **Total** | | | **100** |

## Niveles de desempeño

| Nivel | Rango | Descripción |
|-------|-------|-------------|
| Sobresaliente | 90–100 | Combina índices, funciones y EXPLAIN en el proyecto |
| Satisfactorio | 70–89 | Funciones correctas; interpreta EXPLAIN parcialmente |
| En proceso | 50–69 | Funciones básicas correctas; no crea índices |
| Insuficiente | < 50 | Errores de sintaxis en funciones básicas |

## Distribución de evidencias

| Tipo          | Porcentaje | Descripción                               |
|---------------|------------|-------------------------------------------|
| Conocimiento  | 30%        | Checklist conceptual sobre índices        |
| Desempeño     | 40%        | Ejercicios 01 y 02 ejecutados             |
| Producto      | 30%        | Proyecto adaptado al dominio asignado     |
