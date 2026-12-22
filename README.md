# Prácticas de SQL — Tema 4

Este repositorio reúne seis prácticas realizadas con SQL y SQLite. Incluye scripts de consulta organizados por práctica y las bases de datos utilizadas.

## Práctica 1: registro de animales de ParaiZoo

Se crea y completa una base de datos para registrar los animales de un zoológico.

- **Base de datos:** `PRACTICA1/data/parazoo.db`
- **Scripts:** `PRACTICA1/src/`
- **Contenidos:** creación de la tabla `ParaiZooHuesped` e inserción de los datos de Parches, Spirit, Perla, Fresa y Nilo.
- **Conceptos:** creación de tablas e inserción de registros.

## Práctica 2: consultas sobre películas

Se realizan consultas sobre películas para filtrar y mostrar información según distintos criterios.

- **Base de datos:** `PRACTICA2/data/moviebig.db`
- **Scripts:** `PRACTICA2/src/`
- **Contenidos:** diez ejercicios sobre presupuestos, ingresos, valoraciones, popularidad, fechas, duración y texto.
- **Conceptos:** `SELECT`, filtros con `WHERE`, funciones de fecha y texto y operaciones numéricas.

## Práctica 3: ordenación y filtros avanzados

Se amplían las consultas sobre películas usando condiciones y criterios de ordenación variados.

- **Base de datos:** `PRACTICA3/data/moviebig.db`
- **Scripts:** `PRACTICA3/src/`
- **Contenidos:** seis ejercicios sobre país de producción, valoraciones, votos, fechas y títulos.
- **Conceptos:** `ORDER BY`, `DISTINCT`, `BETWEEN`, `IN`, `IS NULL`, `COALESCE` y operadores `AND` y `OR`.

## Práctica 4: consultas con CTE y medias

Se realizan consultas sobre películas para calcular medias y comparar valoraciones.

- **Base de datos:** `moviebig.db`
- **Scripts:** `PRACTICA4/src/`
- **Contenidos:** tres ejercicios sobre presupuesto, clasificación de películas por valoración y comparación de la nota de una película con la media de su idioma.
- **Conceptos:** subconsultas, CTE (`WITH`), `CASE`, `AVG`, `JOIN` y ordenación.

## Práctica 5: errores típicos en SQL

Se revisan errores habituales en consultas y se practican agrupaciones y filtros.

- **Base de datos:** `moviebig.db`
- **Scripts:** `PRACTICA5/src/`
- **Contenidos:** seis ejercicios para localizar y corregir errores y cuatro consultas para escribir desde cero.
- **Conceptos:** `GROUP BY`, `HAVING`, orden de ejecución, agregaciones, alias, `NULL`, `LIKE`, operadores lógicos y valores cero.

## Práctica 6: batería de ejercicios

Se repasan los contenidos de las prácticas anteriores mediante veinte consultas de dificultad creciente.

- **Bases de datos:** `crash.db`, `world.db` y `moviebig.db`, en `PRACTICA6/data/`
- **Scripts:** `PRACTICA6/src/`
- **Contenidos:** veinte ejercicios sobre accidentes, países, ciudades, idiomas y películas.
- **Conceptos:** filtros, ordenación, agregaciones, `GROUP BY`, `HAVING`, `JOIN`, subconsultas, CTE, `CASE`, `NULL` y funciones de texto.

## Organización del repositorio

- `PRACTICA1/` a `PRACTICA6/`: carpetas de las prácticas.
- `PRACTICAx/src/`: scripts SQL de cada práctica.
- `PRACTICAx/data/`: bases de datos SQLite utilizadas.
- `docs/`: presentaciones, instrucciones y otros materiales de referencia.