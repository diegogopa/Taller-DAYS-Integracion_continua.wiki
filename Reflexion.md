# Reflexión final

## ¿Qué diferencia hay entre un pipeline en rojo por compilación, por pruebas fallidas y por cobertura?

Los tres terminan en `BUILD FAILURE`, pero fallan en fases distintas de Maven y dicen cosas distintas sobre el código:

| Tipo de rojo | Ejecución | Fase / plugin | Mensaje | ¿Se ejecutaron las pruebas? |
|---|---|---|---|---|
| Compilación | CI #3 | `testCompile` / maven-compiler | `cannot find symbol` | No |
| Prueba fallida | PR #1 | `test` / surefire | `expected: <4.0> but was: <5.0>` | Sí, 1 de 25 falla |
| Cobertura | CI #5 | `verify` / jacoco `check` | `lines covered ratio is 0.74, but expected minimum is 0.80` | Sí, todas pasan |

- **Por compilación:** el código ni siquiera se puede construir. No se ejecuta ninguna prueba ni se genera reporte de cobertura (el resumen dice que no hay reporte). Es el error más temprano: nadie del equipo podría usar ese commit. En TDD es el rojo esperado al escribir la prueba antes que el código.
- **Por prueba fallida:** el código compila, pero un comportamiento no es el esperado, o la prueba está mal escrita, como en el PR #1. El log señala la prueba exacta, la línea y el valor esperado frente al obtenido.
- **Por cobertura:** el código compila y **todas** las pruebas pasan, pero hay código que ninguna prueba ejecuta. Puede que el código funcione, pero no hay evidencia automática de que lo haga. Es un fallo de **proceso**: alguien agregó código sin pruebas.

## ¿Qué garantiza y qué no garantiza un 80% de cobertura?

**Garantiza** que al menos el 80% de las líneas se ejecutaron durante las pruebas. En la práctica, no se puede agregar mucho código nuevo sin escribir pruebas que lo recorran, como pasó con `concepto` en el CI #5.

**No garantiza** que ese código sea correcto. La cobertura mide qué se **ejecutó**, no qué se **verificó**:

- Una prueba que llama a `calculadora.concepto(4.5)` sin ningún `assert` sube la cobertura igual que una buena prueba, y pasaría aunque el método devolviera "Reprobado". Sí se podría llegar al 80% con pruebas que no verifican nada.
- No garantiza que se prueben los **casos límite**. Una prueba con 4.7 cubre la línea de "Excelente", pero no detecta un error en el límite 4.5. Por eso `ConceptoTest` prueba 4.5 contra 4.4, 4.0 contra 3.9 y 3.0 contra 2.9.
- La cobertura de líneas no asegura que se recorran todas las ramas ni todas sus combinaciones.
- No dice nada sobre integración entre componentes, rendimiento, seguridad o usabilidad.
- El 20% restante puede ser justamente el código más crítico.

La cobertura es un **piso mínimo** que obliga a escribir pruebas, no una medida de su calidad. Esa calidad depende de las aserciones y de revisar las pruebas en los Pull Requests.

## ¿Por qué el umbral de cobertura se define en el `pom.xml` y no en el YAML?

- **Mismo resultado en todas partes:** `mvn verify` aplica el umbral en el computador local igual que en GitHub Actions. Se puede saber si el pipeline va a fallar antes de hacer push.
- **Independencia de la plataforma de CI:** el mismo `pom.xml` funciona en GitHub Actions y en GitLab CI. El `.gitlab-ci.yml` del taller también solo ejecuta `mvn verify`. Si se cambia de plataforma, la regla de calidad no se pierde ni hay que reescribirla.
- **La regla es parte del proyecto:** queda versionada junto al código y las pruebas. Cualquier cambio al umbral se ve en un commit y se revisa en un Pull Request, que además está protegido por el ruleset.
- **Separación de responsabilidades:** el YAML orquesta (cuándo, dónde y en qué orden); las reglas de calidad son responsabilidad de la herramienta de build.

## ¿Qué habría que agregarle a este pipeline para cumplir la entrega 3 del proyecto?

Lo que este taller ya deja listo: workflow en cada push y Pull Request, pruebas unitarias, umbral de cobertura que rompe el build, reportes publicados como artefactos, caché de dependencias (cada ejecución tarda unos 20 segundos, muy por debajo de los 10 minutos) y la rama `main` protegida con checks obligatorios.

Lo que faltaría:

- Ejecutar también las **pruebas de integración** del Corte 2, no solo las unitarias.
- Definir el umbral de cobertura del **dominio** del proyecto, de al menos 70%.
- Exigir en el ruleset la **aprobación de otro integrante** en cada Pull Request.
- Agregar el **badge** de estado del pipeline al README.
- **Construir la imagen Docker** del proyecto dentro del pipeline.
- **Escaneos de seguridad (DevSecOps):** dependencias vulnerables, análisis estático del código y escaneo de la imagen Docker, haciendo fallar el build ante vulnerabilidades graves.
- **Despliegue continuo (CD):** publicar la imagen en un registro y desplegarla automáticamente cuando `main` esté en verde.

## Conclusión

El pipeline convirtió las prácticas del curso (TDD, pruebas unitarias, umbral de calidad) en reglas que se verifican solas en cada commit. El ciclo Red → Green quedó visible en el historial y la cobertura dejó de revisarse "a ojo". La rama protegida hace que un cambio roto no pueda llegar a `main`, ni siquiera por error del propio autor. También quedó claro que la automatización depende de configurarla bien: un check mal nombrado en el ruleset habría bloqueado todos los merges sin que el pipeline tuviera la culpa.
