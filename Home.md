# Taller de Integración Continua

**Integrante:** Elioth Gomez. Trabajo individual.

**Correo institucional:** eliothgomo@unisabana.edu.co.

**Asignatura:** Diseño y Arquitectura de Software — Universidad de La Sabana.

**Repositorio:** [DAYS-Integracion_continua](https://github.com/MarshallGomez1103/DAYS-Integracion_continua).

## Propósito

El taller aplica integración continua a una calculadora de notas en Java. Cada cambio activa la compilación, las pruebas unitarias y la verificación de cobertura. La protección de `main` exige un Pull Request y un resultado aprobado del check de CI antes de integrar cambios.

El ejercicio permite observar tres causas distintas de fallo: un método que todavía no existe, una aserción incorrecta y una cobertura inferior al mínimo. El historial y las capturas conservan la causa de cada ejecución roja y la recuperación posterior.

## Contenido

- [El pipeline](https://github.com/MarshallGomez1103/DAYS-Integracion_continua/wiki/El-pipeline): eventos, entorno, compilación, pruebas y reportes.
- [Evidencias](https://github.com/MarshallGomez1103/DAYS-Integracion_continua/wiki/Evidencias): ejecuciones iniciales, ciclo Red → Green y recuperación de cobertura.
- [Cobertura](https://github.com/MarshallGomez1103/DAYS-Integracion_continua/wiki/Cobertura): umbral del 80 %, reporte JaCoCo y límites de la medición.
- [Rama protegida](https://github.com/MarshallGomez1103/DAYS-Integracion_continua/wiki/Rama-protegida): ruleset activo y Pull Request bloqueado.
- [Reflexión final](https://github.com/MarshallGomez1103/DAYS-Integracion_continua/wiki/Reflexion-final): interpretación de los fallos, cobertura y relación con el proyecto.

## Base y aportes del taller

La base del proyecto incluye la calculadora inicial, 11 pruebas, `pom.xml` y el workflow de GitHub Actions. Las ampliaciones de nota necesaria y concepto parten de los ejemplos del README.

En mi fork incorporé ambos métodos. Para `notaNecesariaTercerCorte`, primero agregué la prueba y después la implementación. Añadí `ConceptoTest` con ocho casos de clasificación y límites, y dos casos de entradas inválidas. También configuré la protección de `main` y comprobé su bloqueo con una prueba incorrecta en una rama separada.

La [ejecución final del taller](https://github.com/MarshallGomez1103/DAYS-Integracion_continua/actions/runs/37679139786) registró 26 pruebas unitarias aprobadas, sin fallos, errores ni omisiones, y una cobertura de líneas del 97,4 %: 38 de 39. Sus reportes están disponibles en Actions.

## Ejecución

Desde la raíz del repositorio, con JDK 17 y Maven 3.9:

```sh
mvn verify
```

El comando ejecuta las pruebas y verifica el umbral de cobertura. Los reportes se generan en `target/surefire-reports/` y `target/site/jacoco/`.
