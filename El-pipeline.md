# El pipeline (`.github/workflows/ci.yml`)

El pipeline se llama **CI** y tiene un solo job: **Build, pruebas y cobertura**.

![Pasos del job en la ejecución CI #2](https://raw.githubusercontent.com/wiki/diegogopa/Taller-DAYS-Integracion_continua/images/03-ci2-pasos-job.png)

## Cuándo se ejecuta (`on`)

- `push`: en cada push a cualquier rama.
- `pull_request` hacia `main`: en cada Pull Request que quiera integrarse a la rama principal.
- `workflow_dispatch`: permite lanzarlo a mano desde la pestaña Actions.

En el PR #1 se ven los dos disparadores juntos: el check `(push)`, por el push a la rama `prueba-rota`, y el check `(pull_request)`, por el Pull Request hacia `main`.

## Permisos (`permissions: contents: read`)

Principio de mínimo privilegio: el pipeline solo puede leer el código. No puede modificar el repositorio, crear releases ni escribir en issues. Si alguna action tuviera una vulnerabilidad, el daño posible sería mínimo.

## Dónde se ejecuta (`runs-on: ubuntu-latest`)

En una máquina virtual de GitHub que se crea limpia en cada ejecución. Nada queda instalado de una corrida a otra, así que el resultado no depende de lo que tenga instalado el computador de cada desarrollador.

## Pasos

1. **Descargar el código** (`actions/checkout@v7`): clona el commit exacto que disparó el pipeline.
2. **Instalar Java 17** (`actions/setup-java@v6`, distribución Temurin) con `cache: maven`. La caché guarda las dependencias de Maven entre ejecuciones (la clave depende del `pom.xml`); por eso cada ejecución tarda alrededor de 20 segundos.
3. **Compilar, probar y verificar cobertura** (`mvn -B verify`): es el paso central. Recorre las fases de Maven:
   - `compile` y `test-compile`: compila el código y las pruebas.
   - `test`: Surefire ejecuta las pruebas JUnit, mientras el agente de JaCoCo registra qué líneas se ejecutan.
   - `verify`: JaCoCo genera el reporte (`report`) y verifica el umbral (`check`). Si la cobertura de líneas es menor a 0.80, el build falla.
   - `-B` (batch mode) quita los mensajes interactivos para que el log sea legible.

   Si cualquiera de estas fases falla, el comando termina con código 1 y el pipeline queda en rojo.
4. **Resumen de cobertura** (`if: always()`): lee `target/site/jacoco/jacoco.csv`, suma las líneas cubiertas y no cubiertas (columnas 8 y 9) y escribe el porcentaje en `$GITHUB_STEP_SUMMARY`, el resumen visible en la página del run. Si el archivo no existe (por ejemplo, porque no compiló), lo indica.
5. **Publicar reportes** (`actions/upload-artifact@v7`, `if: always()`): sube `target/surefire-reports/` y `target/site/jacoco/` como el artefacto **reportes**. Gracias a `if: always()` se publica **incluso cuando el build falla**, que es justo cuando más se necesita revisar la causa.

## El umbral vive en el `pom.xml`

El YAML solo ejecuta `mvn verify`. El 80% está en la propiedad `jacoco.cobertura.minima` del `pom.xml` y lo aplica el goal `check` del plugin `jacoco-maven-plugin`. Así, `mvn verify` da el mismo resultado en el computador local y en el servidor de CI.

## Nota sobre el aviso de las ejecuciones

Todas las ejecuciones muestran un aviso informativo: *"The ubuntu-latest label will migrate to Ubuntu 26 beginning October 19, 2026"*. No es un error. Indica que la imagen del runner `ubuntu-latest` va a cambiar de versión, y es un recordatorio de mantener vigentes las versiones de runners y actions.
