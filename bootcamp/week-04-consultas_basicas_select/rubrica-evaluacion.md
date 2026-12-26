# Rúbrica de Evaluación — Semana 04

<!-- uso-ia:inicio -->
> [!IMPORTANT]
> **Condición para evaluar:** la entrega incluye `USO-IA.md` completo, según la
> [política de uso de IA](../../docs/uso-de-ia.md). Si falta, se devuelve sin nota y se puede corregir una vez. Ocultar
> el uso de IA se trata como plagio. Declararlo no baja la nota.
<!-- uso-ia:fin -->

## Distribución de evidencias

| Tipo | Peso | Descripción |
|------|------|-------------|
| Conocimiento 🧠 | 30% | Cuestionario sobre SELECT, WHERE, ORDER BY |
| Desempeño 💪 | 40% | Ejercicios prácticos completados y funcionales |
| Producto 📦 | 30% | Proyecto semanal adaptado al dominio asignado |

---

## Conocimiento (30%)

| Criterio | Puntaje |
|----------|---------|
| Explica la diferencia entre `SELECT *` y listar columnas explícitas | 10 |
| Describe cuándo usar `ORDER BY ASC` vs `DESC` | 10 |
| Explica el comportamiento de `LIMIT` con y sin `OFFSET` | 10 |

---

## Desempeño (40%)

| Criterio | Puntaje |
|----------|---------|
| Ejercicio 01: consultas SELECT con columnas explícitas y alias | 10 |
| Ejercicio 01: filtros con `WHERE` usando distintos operadores | 10 |
| Ejercicio 02: orden ascendente y descendente por múltiples columnas | 10 |
| Ejercicio 02: paginación correcta con `LIMIT` y `OFFSET` | 10 |

---

## Producto (30%)

| Criterio | Puntaje |
|----------|---------|
| Al menos 4 consultas SELECT sobre su dominio | 10 |
| Uso de alias de columna con `AS` en al menos 2 consultas | 10 |
| Paginación implementada con `LIMIT`/`OFFSET` coherente con el dominio | 10 |

---

## Criterios de aprobación

- Mínimo **70 puntos** en cada tipo de evidencia
- Todas las consultas deben ejecutarse sin error en SQLite
- Nomenclatura SQL en inglés, comentarios en español
