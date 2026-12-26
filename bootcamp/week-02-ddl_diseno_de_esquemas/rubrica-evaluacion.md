# Rúbrica de Evaluación — Semana 02

<!-- uso-ia:inicio -->
> [!IMPORTANT]
> **Condición para evaluar:** la entrega incluye `USO-IA.md` completo, según la
> [política de uso de IA](../../docs/uso-de-ia.md). Si falta, se devuelve sin nota y se puede corregir una vez. Ocultar
> el uso de IA se trata como plagio. Declararlo no baja la nota.
<!-- uso-ia:fin -->

## Distribución de Puntaje

| Tipo de Evidencia      | Peso | Puntaje máximo |
| ---------------------- | ---- | -------------- |
| Conocimiento 🧠        | 30%  | 30 pts         |
| Desempeño 💪           | 40%  | 40 pts         |
| Producto 📦            | 30%  | 30 pts         |
| **Total**              |      | **100 pts**    |

> Mínimo aprobatorio: **70 pts** en cada tipo de evidencia.

---

## Conocimiento 🧠 — 30 pts

| Criterio                                                                  | Puntaje |
| ------------------------------------------------------------------------- | ------- |
| Explica la diferencia entre `NOT NULL`, `DEFAULT` y `UNIQUE`              | 10 pts  |
| Describe para qué sirve `CHECK` y da un ejemplo válido                    | 10 pts  |
| Indica las limitaciones de `ALTER TABLE` en SQLite                        | 10 pts  |

---

## Desempeño 💪 — 40 pts

| Criterio                                                                  | Puntaje |
| ------------------------------------------------------------------------- | ------- |
| Completa el ejercicio 01 creando todas las tablas sin errores             | 20 pts  |
| Completa el ejercicio 02 modificando las tablas con `ALTER TABLE`         | 20 pts  |

---

## Producto 📦 — 30 pts

| Criterio                                                                          | Puntaje |
| --------------------------------------------------------------------------------- | ------- |
| `proyecto.sql` crea al menos 3 tablas del dominio asignado sin errores            | 15 pts  |
| Cada tabla aplica correctamente `NOT NULL`, `DEFAULT` y al menos un `CHECK`       | 10 pts  |
| El script es idempotente: usa `CREATE TABLE IF NOT EXISTS`                        | 5 pts   |

---

## Notas

- Todos los scripts deben ejecutarse sin errores en SQLite.
- Los identificadores deben estar en inglés, en snake_case.
- Los comentarios explicativos deben estar en español.
