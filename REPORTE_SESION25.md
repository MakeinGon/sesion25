# Reporte Sesión 25 – ORM vs SQL directo en Python

## 1. Objetivo

Comparar consultas mediante ORM y SQL directo para analizar diferencias de rendimiento, productividad y mantenibilidad en el acceso a datos usando Python, SQLAlchemy y SQLite.

## 2. Consultas evaluadas

- Cursos por ciclo
- Conteo por docente

## 3. Resultados

### Benchmark antes de crear el índice adicional

| Consulta | Resultado | Tiempo ms | Observación |
|---|---:|---:|---|
| ORM ciclo 7 | 2500 | 20.1156 | El ORM obtiene los registros y los convierte en objetos Python. |
| SQL ciclo 7 | 2500 | 4.2583 | SQL directo fue más rápido porque devuelve filas directamente. |
| ORM docente | 1250 | 7.3447 | El ORM trae los registros y luego se cuentan en Python. |
| SQL docente | 1250 | 0.3465 | SQL directo usa COUNT en la base de datos, por eso es más eficiente. |

### Plan de consulta

Resultado de `explain_query.py`:

```text
(3, 0, 61, 'SEARCH cursos USING INDEX ix_cursos_ciclo (ciclo=?)')