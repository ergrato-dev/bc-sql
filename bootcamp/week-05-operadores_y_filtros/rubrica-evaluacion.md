# Rúbrica de Evaluación — Semana 05

<!-- uso-ia:inicio -->
> [!IMPORTANT]
> **Condición para evaluar:** la entrega incluye `USO-IA.md` completo, según la
> [política de uso de IA](../../docs/uso-de-ia.md). Si falta, se devuelve sin nota y se puede corregir una vez. Ocultar
> el uso de IA se trata como plagio. Declararlo no baja la nota.
<!-- uso-ia:fin -->

## Distribución de evidencias

| Tipo | Peso | Descripción |
|------|------|-------------|
| Conocimiento 🧠 | 30% | Cuestionario sobre BETWEEN, IN, LIKE |
| Desempeño 💪 | 40% | Ejercicios prácticos completados y funcionales |
| Producto 📦 | 30% | Proyecto semanal adaptado al dominio asignado |

---

## Conocimiento (30%)

| Criterio | Puntaje |
|----------|---------|
| Explica la equivalencia de `BETWEEN a AND b` con `>= a AND <= b` | 10 |
| Describe la diferencia entre `%` y `_` en `LIKE` | 10 |
| Explica cuándo usar `IN` en lugar de múltiples `OR` | 10 |

---

## Desempeño (40%)

| Criterio | Puntaje |
|----------|---------|
| Ejercicio 01: filtros BETWEEN sobre rango numérico y de fechas | 10 |
| Ejercicio 01: filtros IN / NOT IN sobre lista de valores | 10 |
| Ejercicio 02: patrones LIKE con `%` y `_` correctamente | 10 |
| Ejercicio 02: consulta con 3 operadores combinados | 10 |

---

## Producto (30%)

| Criterio | Puntaje |
|----------|---------|
| Al menos 2 consultas con BETWEEN o IN sobre su dominio | 10 |
| Al menos 1 consulta con LIKE aplicada al dominio | 10 |
| Consulta combinada que usa ≥ 3 operadores distintos | 10 |

---

## Criterios de aprobación

- Mínimo **70 puntos** en cada tipo de evidencia
- Todas las consultas ejecutables en SQLite sin error
- `LIKE` con patrón coherente con el dominio del aprendiz
