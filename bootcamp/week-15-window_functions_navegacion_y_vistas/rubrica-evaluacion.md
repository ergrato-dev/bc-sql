# Rúbrica de Evaluación — Semana 15

<!-- uso-ia:inicio -->
> [!IMPORTANT]
> **Condición para evaluar:** la entrega incluye `USO-IA.md` completo, según la
> [política de uso de IA](../../docs/uso-de-ia.md). Si falta, se devuelve sin nota y se puede corregir una vez. Ocultar
> el uso de IA se trata como plagio. Declararlo no baja la nota.
<!-- uso-ia:fin -->

## Window Functions: Navegación y Vistas

| # | Criterio | Indicadores de logro | Puntos |
|---|----------|----------------------|--------|
| 1 | **LEAD y LAG** | Usa correctamente el argumento de offset y el valor por defecto; calcula diferencias entre filas consecutivas | 25 |
| 2 | **FIRST_VALUE y LAST_VALUE** | Aplica correctamente el frame clause con `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` en LAST_VALUE | 25 |
| 3 | **CREATE VIEW** | Crea una vista funcional con window functions; la consulta la vista con WHERE o JOIN | 25 |
| 4 | **Estilo y documentación** | Keywords UPPERCASE, snake_case en inglés, comentarios en español, una cláusula por línea | 25 |
| **Total** | | | **100** |

## Niveles de desempeño

| Nivel | Rango | Descripción |
|-------|-------|-------------|
| Sobresaliente | 90–100 | Todos los criterios cumplidos; combina LEAD/LAG con vistas en el proyecto |
| Satisfactorio | 70–89 | Criterios 1–3 cumplidos con mínimos errores de estilo |
| En proceso | 50–69 | LAG/LEAD funcionales; dificultad con frame clause o vistas |
| Insuficiente | < 50 | Window functions no ejecutan o resultados incorrectos |

## Distribución de evidencias

| Tipo          | Porcentaje | Descripción                               |
|---------------|------------|-------------------------------------------|
| Conocimiento  | 30%        | Checklist de comprensión conceptual       |
| Desempeño     | 40%        | Ejercicios 01 y 02 ejecutados             |
| Producto      | 30%        | Proyecto adaptado al dominio asignado     |
