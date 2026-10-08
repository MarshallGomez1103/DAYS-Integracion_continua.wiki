# Cobertura

## Umbral definido en Maven

El [POM](https://github.com/MarshallGomez1103/DAYS-Integracion_continua/blob/main/pom.xml) conserva `jacoco.cobertura.minima` en `0.80`. La regla de JaCoCo utiliza `BUNDLE`, `LINE` y `COVEREDRATIO`: evalúa la proporción de líneas cubiertas del conjunto del proyecto, con un mínimo del 80 %.

`prepare-agent` recoge la ejecución de las pruebas. `report` genera HTML, XML y CSV; `check` compara el resultado con el mínimo. Los dos últimos objetivos se ejecutan en la fase `verify`. Así, la misma condición se comprueba mediante `mvn verify` localmente y en GitHub Actions.

## Evolución de la medición

| Etapa | Pruebas ejecutadas | Líneas cubiertas / total | Cobertura | Resultado |
| --- | ---: | ---: | ---: | --- |
| Calculadora inicial | 11 | 16 / 16 | 100 % | Aprobado |
| Nota necesaria | 16 | 30 / 31 | 96,8 % | Aprobado |
| Concepto sin pruebas | 16 | 30 / 39 | 76,9 % | Rechazado por cobertura |
| Pruebas de concepto | 26 | 38 / 39 | 97,4 % | Aprobado |

Las ejecuciones de esta tabla tienen cero fallos, errores y omisiones en sus pruebas. El fallo al agregar concepto sin pruebas corresponde al incumplimiento del mínimo de cobertura. Cada porcentaje tiene un denominador diferente cuando cambia el código; el 100 % inicial no demuestra que las funcionalidades añadidas estuvieran probadas.

Las [evidencias](https://github.com/MarshallGomez1103/DAYS-Integracion_continua/wiki/Evidencias) incluyen los logs y las capturas de las ejecuciones. La recuperación conserva el mínimo del 80 % y añade aserciones de clasificación y rechazo de entradas inválidas.

## Reporte descargado de CI #5

El artefacto `reportes` de la [ejecución CI #5](https://github.com/MarshallGomez1103/DAYS-Integracion_continua/actions/runs/37679139786) contiene `site/jacoco/index.html`, `jacoco.xml` y los XML de Surefire. Los XML descargados registran 11 pruebas de `CalculadoraNotasTest`, cinco de `NotaNecesariaTest` y diez de `ConceptoTest`, todas aprobadas.

![Reporte HTML JaCoCo descargado de CI #5: una línea perdida de 39](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DAYS-Integracion_continua/imagenes/26-cobertura-final-jacoco-html.png)

| Métrica de JaCoCo | Cubiertos | Total | Porcentaje |
| --- | ---: | ---: | ---: |
| Instrucciones | 165 | 167 | 98,8 % |
| Ramas | 15 | 16 | 93,8 % |
| Líneas | 38 | 39 | 97,4 % |
| Métodos | 7 | 7 | 100 % |
| Clases | 1 | 1 | 100 % |

El resumen del workflow calcula cobertura de líneas. La columna principal `Cov.` del HTML muestra cobertura de instrucciones; el porcentaje de ramas aparece por separado. Son métricas diferentes y no deben intercambiarse. El HTML presenta 98 % de instrucciones y 93 % de ramas como porcentajes enteros; la tabla anterior calcula esas razones con una cifra decimal a partir de los contadores. [Definición de contadores de JaCoCo](https://www.jacoco.org/jacoco/trunk/doc/counters.html).

## Línea sin ejecutar

El reporte señala el `return 0.0` del caso en que la nota necesaria es negativa. Con notas de entrada entre 0 y 5, los primeros dos cortes aportan como máximo `0.30 × 5 + 0.30 × 5 = 3.0`. Por eso, `3.0 − acumulado` nunca es negativo. El caso `(5.0, 5.0)` produce cero y llega al retorno final; no entra en esa condición.

Esta condición permanece en el método, aunque las entradas válidas no permiten ejecutarla. El 97,4 % no acredita ejecución de todas las ramas ni ausencia de defectos. Tampoco el umbral global del 80 % exige que cada método individual alcance ese porcentaje.

## Consultar el HTML

En la ejecución de Actions, el artefacto `reportes` se descarga y se extrae. `site/jacoco/index.html` abre el resumen; el enlace del paquete lleva al detalle de `CalculadoraNotas` y a las líneas señaladas. Para generar un reporte local desde la raíz del repositorio:

```sh
mvn verify
```

El HTML local se encuentra en `target/site/jacoco/index.html`. El reporte local y el artefacto de Actions deben identificarse por separado al presentar evidencia.
