# Rúbrica de Evaluación — Semana 23: Optimización y EXPLAIN ANALYZE

<!-- uso-ia:inicio -->
> [!IMPORTANT]
> **Condición para evaluar:** la entrega incluye `USO-IA.md` completo, según la
> [política de uso de IA](../../docs/uso-de-ia.md). Si falta, se devuelve sin nota y se puede corregir una vez. Ocultar
> el uso de IA se trata como plagio. Declararlo no baja la nota.
<!-- uso-ia:fin -->

## Distribución de puntaje

| Tipo | Porcentaje |
|------|-----------|
| Conocimiento 🧠 | 30% |
| Desempeño 💪 | 40% |
| Producto 📦 | 30% |

---

## Conocimiento 🧠 (30 pts)

| Criterio | Puntos |
|----------|--------|
| Explica qué significa el costo en EXPLAIN | 10 |
| Diferencia entre seq scan e index scan | 10 |
| Explica para qué sirve un índice parcial | 10 |

---

## Desempeño 💪 (40 pts)

| Criterio | Puntos |
|----------|--------|
| Ejercicio 01 completo (EXPLAIN + B-tree) | 20 |
| Ejercicio 02 completo (índices parciales + VACUUM) | 20 |

---

## Producto 📦 (30 pts)

| Criterio | Puntos |
|----------|--------|
| Consulta lenta identificada con EXPLAIN ANALYZE | 10 |
| Índice creado y mejora de rendimiento demostrada | 10 |
| Consulta con `pg_stat_user_tables` o `pg_indexes` | 10 |

---

## Criterios de aprobación

- Mínimo 70% en cada tipo de evidencia
- Todas las queries deben ejecutar sin errores en PostgreSQL 16
- El proyecto debe estar adaptado al dominio asignado
