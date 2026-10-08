# Rama protegida

## Ruleset `proteger-main`

En **Settings → Rules → Rulesets** se creó un branch ruleset con esta configuración:

- **Enforcement status:** Active.
- **Target:** la rama por defecto (`main`).
- **Restrict deletions:** no se puede borrar `main`.
- **Block force pushes:** no se puede reescribir el historial de `main`.
- **Require a pull request before merging:** los cambios solo entran por Pull Request, con 0 aprobaciones requeridas porque el equipo es de una sola persona.
- **Require status checks to pass:** check obligatorio **Build, pruebas y cobertura**, de GitHub Actions.

![Check obligatorio del ruleset: Build, pruebas y cobertura](https://raw.githubusercontent.com/wiki/diegogopa/Taller-DAYS-Integracion_continua/images/15-ruleset-check.png)

> **Lección aprendida:** el nombre del check debe coincidir **exactamente** con el `name` del job en el `ci.yml`. Al principio se agregaron por error checks llamados "Build" y "pruebas", que nunca se reportan. El PR quedaba esperando un estado que jamás llegaría (*"Expected — Waiting for status to be reported"*), así que el merge habría quedado bloqueado aunque el pipeline estuviera en verde. Se corrigió dejando solo **Build, pruebas y cobertura**.

## Pull Request bloqueado (PR #1)

Se creó la rama `prueba-rota` y se cambió un valor esperado en `CalculadoraNotasTest`: el caso `5.0, 5.0, 5.0` pasó a esperar `4.0`, que es falso porque la definitiva es 5.0. Luego se abrió un Pull Request hacia `main`.

Los dos checks (`push` y `pull_request`) fallaron y aparecen marcados como **Required**:

![PR #1: los checks obligatorios fallaron](https://raw.githubusercontent.com/wiki/diegogopa/Taller-DAYS-Integracion_continua/images/16-pr-checks-required.png)

GitHub deshabilitó el botón **Merge pull request** y muestra *"Merging is blocked due to failing merge requirements"*:

![PR #1: merge bloqueado](https://raw.githubusercontent.com/wiki/diegogopa/Taller-DAYS-Integracion_continua/images/17-pr-merge-bloqueado.png)

El log del check muestra la causa:

- `expected: <4.0> but was: <5.0>` en `CalculadoraNotasTest.calculaLaDefinitivaPonderada`, línea 25.
- `Tests run: 25, Failures: 1`.
- El build falló en el plugin **surefire** (fase `test`).

![Log del PR #1: prueba fallida](https://raw.githubusercontent.com/wiki/diegogopa/Taller-DAYS-Integracion_continua/images/18-pr-log-prueba-fallida.png)

El PR se dejó abierto y sin mergear como evidencia.
