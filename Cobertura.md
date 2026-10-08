# Cobertura (JaCoCo)

El pipeline publica el artefacto **reportes** en cada ejecución. Al descargarlo, descomprimirlo y abrir `site/jacoco/index.html` se ve el reporte de cobertura.

## Reporte del CI #2

En la clase `CalculadoraNotas` los 5 elementos medidos están al 100%:

- 0 de 92 instrucciones sin cubrir.
- 0 de 6 ramas sin cubrir (las de `validar` y `aprueba`).
- 16 líneas y 5 métodos cubiertos.

![Reporte JaCoCo de CalculadoraNotas, detalle por método](https://raw.githubusercontent.com/wiki/diegogopa/Taller-DAYS-Integracion_continua/images/05-jacoco-calculadoranotas.png)

## Evolución de la cobertura de líneas

| Run | Líneas cubiertas | Cobertura | ¿Cumple el 80%? |
|---|---|---|---|
| CI #2 | 16 de 16 | 100% | ✅ |
| CI #3 | (no compiló) | sin reporte | ❌ |
| CI #4 | — | ≥ 80% (`All coverage checks have been met`) | ✅ |
| CI #5 | 23 de 31 | 74.2% | ❌ |
| CI #6 | 31 de 31 | 100% | ✅ |

## Cómo se aplica el umbral

En el `pom.xml`, el goal `check` de JaCoCo (ejecución `verificar-umbral`, fase `verify`) tiene esta regla:

- **Elemento:** `BUNDLE`, es decir, todo el proyecto.
- **Contador:** `LINE`.
- **Valor:** `COVEREDRATIO`.
- **Mínimo:** `${jacoco.cobertura.minima}` = 0.80.

Si la proporción de líneas cubiertas es menor, el build falla, como pasó en el CI #5 con 0.74.
