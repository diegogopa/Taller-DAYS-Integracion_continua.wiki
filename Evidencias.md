# Evidencias

## Paso 2: primer pipeline en verde (CI #2)

Se agregó `integrantes.txt` y se hizo push. El pipeline compiló, ejecutó 11 pruebas sin fallos, la cobertura fue de 100% (16 de 16 líneas) y terminó con `BUILD SUCCESS`.

![Ejecución CI #2 en verde](https://raw.githubusercontent.com/wiki/diegogopa/Taller-DAYS-Integracion_continua/images/01-runs-ci2.png)

![Resumen del CI #2: cobertura de líneas 100%](https://raw.githubusercontent.com/wiki/diegogopa/Taller-DAYS-Integracion_continua/images/02-ci2-resumen-cobertura.png)

En el log se ven las 11 pruebas en verde (línea 45), la verificación del umbral (`jacoco:check (verificar-umbral)`, línea 55), `All coverage checks have been met.` (línea 58) y `BUILD SUCCESS` (línea 60).

![Log del CI #2](https://raw.githubusercontent.com/wiki/diegogopa/Taller-DAYS-Integracion_continua/images/04-ci2-log-verde.png)

## Paso 3: TDD, Red → Green

### Red (CI #3)

Se subió **solo** la prueba `NotaNecesariaTest`, sin implementar el método. El pipeline quedó en rojo en la fase `testCompile` con `cannot find symbol: method notaNecesariaTercerCorte(double,double)` en las líneas 22 y 27 de la prueba. Las pruebas ni siquiera se ejecutaron y no se generó reporte de cobertura. Es la fase **Red** de TDD, visible para todo el equipo.

![Log del CI #3: cannot find symbol y BUILD FAILURE](https://raw.githubusercontent.com/wiki/diegogopa/Taller-DAYS-Integracion_continua/images/06-ci3-rojo-compilacion.png)

### Green (CI #4)

Se implementó `notaNecesariaTercerCorte(double corte1, double corte2)` en `CalculadoraNotas`:

- Nota necesaria = (3.0 − 0.3·corte1 − 0.3·corte2) / 0.4, redondeada **hacia arriba** a una décima (`RoundingMode.CEILING`), porque sacar una décima menos ya no alcanza para aprobar.
- Si es mayor que 5.0 lanza `IllegalStateException`: ya no es posible aprobar.
- Si es negativa devuelve 0.0 (`necesaria.max(NOTA_MINIMA)`).
- Las notas de entrada se validan con el mismo método `validar` que usa `calcularDefinitiva`.
- Se usa `BigDecimal` para evitar errores de punto flotante (por ejemplo, 3.5 y 2.8 dan 2.775, que debe redondearse a 2.8).

El pipeline volvió a verde: `NotaNecesariaTest` con 5 pruebas, `CalculadoraNotasTest` con 11, en total 16 pruebas y 0 fallos.

![Historial: CI #3 en rojo y CI #4 en verde](https://raw.githubusercontent.com/wiki/diegogopa/Taller-DAYS-Integracion_continua/images/07-runs-red-green.png)

![Log del CI #4: 16 pruebas y BUILD SUCCESS](https://raw.githubusercontent.com/wiki/diegogopa/Taller-DAYS-Integracion_continua/images/08-ci4-log-verde.png)

## Paso 4: rojo por cobertura

### Rojo (CI #5)

Se agregó el método `concepto(double)` sin pruebas. Las 16 pruebas pasaron (`Tests run: 16, Failures: 0`), pero JaCoCo detuvo el build en la fase `verify`:

`Rule violated for bundle calculadora-notas: lines covered ratio is 0.74, but expected minimum is 0.80`

La cobertura bajó a 74.2% (23 de 31 líneas). Las 8 líneas sin cubrir son las del método nuevo.

![Historial con el CI #5 en rojo](https://raw.githubusercontent.com/wiki/diegogopa/Taller-DAYS-Integracion_continua/images/09-runs-ci5.png)

![Log del CI #5: todas las pruebas pasan pero la regla de cobertura falla](https://raw.githubusercontent.com/wiki/diegogopa/Taller-DAYS-Integracion_continua/images/10-ci5-log-rojo-cobertura.png)

![Resumen del CI #5: cobertura de líneas 74.2%](https://raw.githubusercontent.com/wiki/diegogopa/Taller-DAYS-Integracion_continua/images/11-ci5-resumen-74.png)

### Verde (CI #6)

Se creó `ConceptoTest` con 9 pruebas que revisan los **límites** de cada rango y el rechazo de notas inválidas:

| Definitiva | Concepto esperado |
|---|---|
| 5.0, 4.5 | Excelente |
| 4.4, 4.0 | Sobresaliente |
| 3.9, 3.0 | Aprobado |
| 2.9, 0.0 | Reprobado |
| -1.0 | `IllegalArgumentException` |

Cada prueba tiene una aserción real (`assertEquals` o `assertThrows`). No se bajó el umbral para pasar. Resultado: 25 pruebas, 0 fallos y cobertura de nuevo al 100% (31 de 31 líneas).

![Log del CI #6: 25 pruebas y BUILD SUCCESS](https://raw.githubusercontent.com/wiki/diegogopa/Taller-DAYS-Integracion_continua/images/13-ci6-log-verde.png)

![Resumen del CI #6: cobertura de líneas 100%](https://raw.githubusercontent.com/wiki/diegogopa/Taller-DAYS-Integracion_continua/images/14-ci6-resumen-100.png)

## Historial completo

![Las seis ejecuciones del pipeline](https://raw.githubusercontent.com/wiki/diegogopa/Taller-DAYS-Integracion_continua/images/12-runs-todos.png)
