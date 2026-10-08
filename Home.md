# Taller de Integración Continua con GitHub Actions

**Integrante:** Diego Alejandro Gómez Papagayo — diegogopa@unisabana.edu.co
**Curso:** Diseño y Arquitectura de Software — Universidad de La Sabana

## Propósito

Configurar y ejecutar un pipeline de Integración Continua (CI) que, en cada push y en cada Pull Request, compile el proyecto, ejecute las pruebas unitarias (JUnit), mida la cobertura (JaCoCo) y haga fallar el build si la cobertura de líneas es menor al 80%. Además, proteger la rama `main` para que ningún cambio que rompa el build pueda integrarse.

El caso de estudio es `CalculadoraNotas`, una calculadora de la nota definitiva con tres cortes (30% - 30% - 40%).

## Contenido

- [[El pipeline]]: qué hace cada bloque del `ci.yml`.
- [[Evidencias]]: ejecuciones en verde y en rojo (pasos 2, 3 y 4).
- [[Cobertura]]: reporte JaCoCo descargado del artefacto.
- [[Rama protegida]]: ruleset y Pull Request bloqueado.
- [[Reflexion]]: análisis final.

## Historial de ejecuciones

| Run | Commit | Resultado | Motivo |
|---|---|---|---|
| CI #1 | Copia inicial del taller | ✅ Verde | Proyecto base |
| CI #2 | Primer pipeline | ✅ Verde | Se agrega `integrantes.txt` |
| CI #3 | TDD Red: prueba de nota necesaria | ❌ Rojo | Falla de **compilación**: la prueba usa un método que no existe |
| CI #4 | TDD Green: implementa notaNecesariaTercerCorte | ✅ Verde | Se implementa el método; 16 pruebas pasan |
| CI #5 | Agrega concepto sin pruebas | ❌ Rojo | Falla por **cobertura**: 74.2% < 80% |
| CI #6 | Agrega pruebas de concepto | ✅ Verde | 25 pruebas; cobertura de vuelta al 100% |
| PR #1 | Rompe una prueba a propósito | ❌ Rojo | Falla por **prueba fallida**; merge bloqueado |

![Historial completo de ejecuciones en la pestaña Actions](https://raw.githubusercontent.com/wiki/diegogopa/Taller-DAYS-Integracion_continua/images/12-runs-todos.png)
