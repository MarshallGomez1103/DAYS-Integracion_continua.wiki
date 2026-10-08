# Evidencias del taller de Integración Continua

**Integrante:** Elioth Gomez.

**Repositorio:** [DAYS-Integracion_continua](https://github.com/MarshallGomez1103/DAYS-Integracion_continua).

## Base del proyecto y ampliaciones

La base del proyecto incluye la calculadora inicial, 11 pruebas unitarias, la configuración de Maven, JUnit y JaCoCo, y el workflow de GitHub Actions. La cobertura mínima de líneas está definida en `pom.xml` con el valor `0.80`.

En el desarrollo del taller incorporé `notaNecesariaTercerCorte` a partir del requisito y la prueba del README. También incorporé `concepto`, cuyo ejemplo está en el README, y amplié las pruebas con `ConceptoTest`: ocho casos para clasificaciones y límites, y dos casos para rechazar notas fuera de rango. Las 26 pruebas actuales se distribuyen en 11 originales, cinco del requisito de nota necesaria y diez de concepto. Todas son pruebas unitarias.

## Primer pipeline en verde

La [ejecución CI #1](https://github.com/MarshallGomez1103/DAYS-Integracion_continua/actions/runs/37403484349) se inició manualmente mediante `workflow_dispatch` sobre `main`.

El trabajo terminó correctamente: 11 pruebas, cero fallos, cero errores y cero omitidas. La cobertura de líneas fue del 100 %: 16 líneas cubiertas de 16. La duración total de CI fue de 33 segundos y la del trabajo de 26 segundos. Se publicó un artefacto de reportes.

![Pruebas iniciales correctas y BUILD SUCCESS](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DAYS-Integracion_continua/imagenes/01-primer-verde-log.png)

![Resumen de la primera ejecución y cobertura del 100 por ciento](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DAYS-Integracion_continua/imagenes/02-primer-verde-resumen.png)

El reporte inicial de JaCoCo registra 16 líneas cubiertas de 16. El análisis del artefacto de la versión final se presenta en [Cobertura](https://github.com/MarshallGomez1103/DAYS-Integracion_continua/wiki/Cobertura).

## TDD: prueba primero y fallo de compilación

Primero agregué `NotaNecesariaTest.java`, sin implementar todavía el método que debía comprobar.

La [ejecución roja](https://github.com/MarshallGomez1103/DAYS-Integracion_continua/actions/runs/37404284669) se activó por `push`. Las llamadas a `notaNecesariaTercerCorte(double,double)` produjeron `cannot find symbol`, porque todavía no existía el método en `CalculadoraNotas`. Maven falló en `testCompile`, terminó con `BUILD FAILURE` y salió con código 1.

Esta fase Red demuestra que la prueba se registró antes de implementar el requisito. El fallo es de compilación: las pruebas nuevas no pudieron ejecutarse.

![Fase Red de TDD: método inexistente y fallo de compilación](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DAYS-Integracion_continua/imagenes/05-tdd-rojo-github-compilacion.png)

## TDD: implementación y recuperación del verde

Después implementé `notaNecesariaTercerCorte` en `CalculadoraNotas.java`.

La [ejecución CI #3](https://github.com/MarshallGomez1103/DAYS-Integracion_continua/actions/runs/37413587671) se inició por `push` y terminó correctamente. El log registra 16 pruebas, cero fallos, cero errores y cero omitidas, `All coverage checks have been met.` y `BUILD SUCCESS`. La cobertura de líneas fue del 96,8 %: 30 de 31. La duración total fue de 16 segundos y la del trabajo de 13 segundos. Se publicó un artefacto.

La implementación valida las notas de entrada, calcula la nota necesaria con `BigDecimal`, redondea hacia arriba a una décima y rechaza los casos en los que no es posible aprobar. Las ejecuciones anteriores muestran la prueba fallida y su recuperación después de implementar el método.

![Recuperación del verde por push y cobertura del 96,8 por ciento](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DAYS-Integracion_continua/imagenes/06-tdd-verde-github-resumen.png)

![Pasos del pipeline completados correctamente](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DAYS-Integracion_continua/imagenes/07-tdd-verde-github-pasos.png)

## Fallo por cobertura con pruebas correctas

Agregué `concepto(double definitiva)` sin incluir todavía pruebas para ese método.

La [ejecución CI #4](https://github.com/MarshallGomez1103/DAYS-Integracion_continua/actions/runs/37414318755) se inició por `push`. Las 16 pruebas existentes pasaron, con cero fallos, cero errores y cero omitidas. La cobertura descendió al 76,9 %: 30 líneas cubiertas de 39. El build falló en `jacoco:check` porque no alcanzó el mínimo del 80 %.

```text
Tests run: 16, Failures: 0, Errors: 0, Skipped: 0
Rule violated for bundle calculadora-notas: lines covered ratio is 0.76, but expected minimum is 0.80
BUILD FAILURE
```

El resumen presenta el porcentaje calculado con una cifra decimal. El diagnóstico de JaCoCo presenta la razón con dos decimales. Ambos corresponden a las 30 líneas cubiertas de 39 del reporte.

La duración total fue de 20 segundos y la del trabajo de 16 segundos. El artefacto de reportes también se publicó durante esta ejecución fallida.

![Ejecución roja por cobertura, con el resumen del 76,9 por ciento](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DAYS-Integracion_continua/imagenes/08-cobertura-rojo-github-resumen.png)

![Pruebas correctas y fallo de JaCoCo por incumplir el umbral](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DAYS-Integracion_continua/imagenes/10-cobertura-rojo-github-error-jacoco.png)

## Recuperación de cobertura: verificación local del 7 de octubre

Las diez pruebas parametrizadas de `ConceptoTest` comprueban los cuatro resultados, los límites 3.0, 4.0 y 4.5, los extremos válidos 0.0 y 5.0, y el rechazo de -0.1 y 5.1. Las pruebas de clasificación separan Arrange, Act y Assert y comparan el resultado con el concepto esperado.

La ejecución local de `mvn verify`, finalizada el 7 de octubre de 2026 a las 14:54:00 (America/Bogota), registra 26 pruebas, cero fallos, cero errores y cero omitidas, y termina con `BUILD SUCCESS`. El reporte XML de JaCoCo muestra 38 líneas cubiertas de 39: 97,4 %. El umbral permanece en el 80 %.

El resultado local corresponde a la versión con `ConceptoTest` y se distingue de la ejecución remota documentada a continuación.

## Recuperación de cobertura en GitHub Actions

Agregué `ConceptoTest.java` para comprobar las clasificaciones, los límites y las entradas inválidas.

La [ejecución CI #5](https://github.com/MarshallGomez1103/DAYS-Integracion_continua/actions/runs/37679139786) del 7 de octubre de 2026 se inició por `push` sobre `main` y terminó con `Success`. El log remoto registra:

```text
Tests run: 26, Failures: 0, Errors: 0, Skipped: 0
All coverage checks have been met.
BUILD SUCCESS
```

La cobertura de líneas es del 97,4 %: 38 de 39, por encima del umbral del 80 %. La duración total fue de 32 segundos y la del trabajo de 28 segundos. El reporte de pruebas y cobertura se publicó como un artefacto.

La recuperación se consiguió agregando pruebas con aserciones para el método nuevo y conservando el umbral. Las dos ejecuciones muestran el cambio: sin las pruebas nuevas, la cobertura fue del 76,9 % y el build falló; al agregarlas, llegó al 97,4 % y el build pasó.

![Pasos de la ejecución de recuperación completados](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DAYS-Integracion_continua/imagenes/12-cobertura-verde-github-pasos.png)

![Recuperación por push, cobertura del 97,4 por ciento y estado Success](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DAYS-Integracion_continua/imagenes/13-cobertura-verde-github-resumen.png)

## Bloqueo de integración

La comprobación con una aserción incorrecta y un Pull Request bloqueado se documenta en [Rama protegida](https://github.com/MarshallGomez1103/DAYS-Integracion_continua/wiki/Rama-protegida). Esta etapa se realizó en una rama separada, conservando la versión aprobada de `main`.
