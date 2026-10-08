# Reflexión final

## Diferencia entre los tres tipos de rojo

Un fallo de compilación significa que el compilador no puede transformar el código en una versión ejecutable. Puede deberse a una instrucción incompleta, un nombre incorrecto o un método ausente. Para corregirlo reviso el diagnóstico y el código indicado. En el taller, la prueba de nota necesaria no compiló porque el método todavía no existía; ese rojo fue intencional y mostró que registré la prueba antes de implementar la función.

Cuando falla una prueba, el código pudo compilar, pero el resultado observado no coincide con lo esperado o no cumple la condición comprobada. En TDD comienzo con una prueba roja, implemento lo mínimo para pasar y después puedo refactorizar conservando las pruebas en verde. Si la implementación sigue fallando, debo revisar el comportamiento y la expectativa contra el requisito. En la comprobación de protección cambié deliberadamente la expectativa para 0.0 a `Excelente`, aunque el resultado correcto era `Reprobado`.

El fallo por cobertura es diferente: las pruebas pueden pasar y aun así ejecutar una proporción insuficiente de las líneas del programa. Esto ocurrió al incorporar `concepto` sin pruebas: pasaron las 16 pruebas existentes, pero la cobertura fue 76,9 %, inferior al 80 %. JaCoCo rechazó el build en la fase de verificación. La recuperación consistió en agregar pruebas para el código nuevo y mantener el umbral.

## Qué garantiza y qué no garantiza el 80 %

Alcanzar el 80 % demuestra que las pruebas ejecutaron al menos esa proporción de las líneas evaluadas por JaCoCo. No confiaría únicamente en ese porcentaje: una prueba puede llamar al método y recorrer código sin comprobar el resultado. El `assert` expresa la condición que exijo; si el resultado no la cumple, la prueba debe fallar.

Para organizar esas comprobaciones utilizo Arrange, Act y Assert: preparo los datos y el objeto, ejecuto el comportamiento y comparo el resultado con lo esperado. La cobertura y la aserción cumplen funciones distintas: una muestra ejecución y la otra comprueba el resultado del caso.

Los límites son importantes porque una nota cualquiera dentro de un intervalo puede ocultar un error en la condición. Probar 2.9 y 3.0 comprueba el cambio de reprobado a aprobado. Si escribiera `> 3.0` en lugar de `>= 3.0`, alguien con exactamente 3.0 reprobaría. Una prueba con 3.2 o 3.8 podría pasar sin detectar ese error, incluso con cobertura alta. También compruebo entradas fuera del rango permitido, como -0.1 y 5.1, para verificar su rechazo. Por eso, superar el mínimo no sustituye las aserciones ni la selección de casos límite.

## Por qué el umbral está en el POM

El POM reúne las dependencias, la configuración y las condiciones que Maven utiliza para construir y verificar el proyecto. Al ejecutar `mvn verify` en mi computador, Maven comprueba esas condiciones. Después, GitHub ejecuta el mismo comando en otro entorno y lee la misma configuración. Esto permite aplicar el mismo mínimo de cobertura en ambos lugares; si cada entorno tuviera reglas diferentes, un resultado local aprobado podría no cumplir lo exigido por CI.

Surefire comprueba los resultados esperados de las pruebas y JaCoCo mide las líneas ejecutadas. La ejecución con 16 pruebas aprobadas y 76,9 % de cobertura me permitió distinguir esas dos comprobaciones: las aserciones existentes pasaban, pero faltaba cubrir código nuevo.

Detectar el incumplimiento localmente me permite corregir antes de subir el cambio. Si parto de una versión estable y agrego una función, puedo revisar las pruebas que faltan y recuperar el mínimo antes de compartirla. En una aplicación con despliegue, esta verificación también sería una condición previa a enviar la versión a producción; el pipeline de este taller todavía no contiene esa etapa.

## Adaptación al proyecto del tercer corte

Conservaría la integración continua y el pipeline, porque permiten verificar los cambios del proyecto automáticamente. Primero adaptaría el POM para ejecutar sus pruebas y comprobar la cobertura con JaCoCo. La intención es que las pruebas cumplan sus condiciones y que una proporción suficiente del código esté cubierta, manteniendo las aserciones y los casos límite. Me interesa entender estas comprobaciones y utilizarlas para revisar el trabajo antes de integrarlo.

El siguiente paso sería trasladar esa configuración al repositorio real del proyecto y comprobar sus resultados. El pipeline del taller verifica una calculadora pequeña; su ejecución aprobada no demuestra que las pruebas ni la configuración del proyecto estén listas.

Para trasladar el pipeline al proyecto del tercer corte, quedan estas condiciones por implementar y comprobar:

| Condición | Adaptación respecto al taller |
| --- | --- |
| Push y Pull Request | Ejecutar el workflow en el repositorio del proyecto ante ambos eventos. |
| Build, unitarias e integración del corte 2 | Configurar la ejecución de las pruebas reales del proyecto, incluyendo las de integración. Las 26 pruebas de este taller son unitarias. |
| Cobertura del dominio de al menos 70 % | Aplicar y verificar la regla sobre el dominio del proyecto. El 80 % global permanece como condición de este taller; para el proyecto también puede utilizarse un mínimo mayor. |
| Reportes como artefactos | Conservar los reportes de pruebas y cobertura correspondientes a cada ejecución del proyecto. |
| Caché y duración inferior a diez minutos | Reutilizar dependencias y medir el tiempo del pipeline con el proyecto real. Los tiempos de la calculadora no acreditan ese resultado. |
| PR, aprobación de otro integrante y checks en verde | Configurar la revisión del equipo, además de la protección por CI. Las cero aprobaciones del taller individual no cumplen esa condición del proyecto. |
| Badge en el README | Añadir la insignia vinculada al workflow del proyecto. |

Estas adaptaciones están pendientes en el repositorio del proyecto.
