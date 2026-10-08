# Rama protegida

## Configuración de main

El ruleset `proteger-main` está activo y aplica a la rama predeterminada `main`. Su [configuración en GitHub](https://github.com/MarshallGomez1103/DAYS-Integracion_continua/rules/24676555) requiere un Pull Request y el check `Build, pruebas y cobertura`, proporcionado por GitHub Actions. Las reglas efectivas de `main` fueron comprobadas mediante la API de GitHub.

El número de aprobaciones requeridas es cero, adecuado para el trabajo individual. Esto conserva el requisito de presentar un Pull Request y superar CI. La lista de bypass está vacía. También están activas las restricciones de eliminación y de force push.

La comprobación de la configuración acredita las reglas aplicadas; la evidencia de bloqueo de un Pull Request fallido es una comprobación distinta.

![Ruleset proteger-main creado, activo y aplicado a main](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DAYS-Integracion_continua/imagenes/15-ruleset-activo-main.png)

![Regla que exige Pull Request y cero aprobaciones requeridas](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DAYS-Integracion_continua/imagenes/16-ruleset-pr-obligatorio.png)

![Configuración de revisión para el trabajo individual](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DAYS-Integracion_continua/imagenes/17-ruleset-cero-aprobaciones.png)

![Check Build, pruebas y cobertura obligatorio, suministrado por GitHub Actions](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DAYS-Integracion_continua/imagenes/18-ruleset-check-obligatorio.png)

## Prueba controlada de fallo en una rama separada

En la rama `prueba/bloqueo-ci` cambié únicamente el resultado esperado para la nota 0.0 en `ConceptoTest`: de `Reprobado` a `Excelente`. La implementación de la calculadora no cambió. La versión de `main` conserva la expectativa correcta.

La verificación local del 7 de octubre de 2026 a las 15:27:44 (America/Bogota) terminó con una prueba fallida de 26, cero errores y cero omitidas:

```text
expected: <Excelente> but was: <Reprobado>
Tests run: 26, Failures: 1, Errors: 0, Skipped: 0
BUILD FAILURE
```

El fallo ocurre en la aserción de la prueba y detiene Maven en Surefire. Esta comprobación local demuestra el error preparado para probar la protección; por sí sola no acredita el bloqueo de un Pull Request en GitHub.

## Pull Request bloqueado por una prueba fallida

El [Pull Request #1](https://github.com/MarshallGomez1103/DAYS-Integracion_continua/pull/1), `Comprobar bloqueo por prueba fallida`, compara `prueba/bloqueo-ci` con `main` dentro del fork. Modifica únicamente la expectativa del caso 0.0 en `ConceptoTest`.

El workflow se ejecutó dos veces sobre ese cambio: [por push](https://github.com/MarshallGomez1103/DAYS-Integracion_continua/actions/runs/37682600373) y [por pull_request](https://github.com/MarshallGomez1103/DAYS-Integracion_continua/actions/runs/37684371497). Ambas ejecuciones terminaron en fallo y aparecen en el PR como checks requeridos.

El log de la ejecución por `pull_request` confirma una prueba fallida de 26, cero errores y cero omitidas:

```text
expected: <Excelente> but was: <Reprobado>
Tests run: 26, Failures: 1, Errors: 0, Skipped: 0
BUILD FAILURE
```

Durante la comprobación, el PR estaba abierto y la API de GitHub devolvió `mergeStateStatus: BLOCKED`. También devolvió `mergeable: MERGEABLE`, lo que indica que no existían conflictos de contenido. La captura muestra los dos checks fallidos con la etiqueta `Required` y el botón `Merge pull request` deshabilitado.

Esta evidencia demuestra el bloqueo por el check de CI configurado en el ruleset. La prueba se realizó en una rama separada. Durante la comprobación, `main` conservó sus 26 pruebas correctas y una cobertura del 97,4 %.

![PR del fork con checks de push y pull_request fallidos y merge deshabilitado](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DAYS-Integracion_continua/imagenes/24-pr-bloqueado-push-y-pull-request.png)

## Cierre de la comprobación

El Pull Request #1 quedó cerrado sin fusionarse, como se comprobó el 8 de octubre de 2026. La captura anterior corresponde al momento en que el PR estaba abierto y bloqueado; conserva la evidencia del funcionamiento de la regla.
