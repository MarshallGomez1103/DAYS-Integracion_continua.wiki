# El pipeline

El archivo [`.github/workflows/ci.yml`](https://github.com/MarshallGomez1103/DAYS-Integracion_continua/blob/main/.github/workflows/ci.yml) define la automatización utilizada en el taller. El workflow forma parte de la base del proyecto. Las ejecuciones y la protección configuradas en el fork permiten comprobar su funcionamiento con cambios concretos.

Entiendo el pipeline como una secuencia: preparar el entorno, descargar el código, instalar Java, compilar, probar, verificar cobertura, mostrar el resumen y publicar reportes. Esa secuencia quedó visible en los pasos de Actions durante las ejecuciones del taller.

## Nombre y eventos

```yaml
name: CI
on:
  push:
  pull_request:
    branches: [main]
  workflow_dispatch:
```

`CI` identifica el workflow en Actions. `push` lo activa al subir cambios a cualquier rama; `pull_request` comprueba las propuestas dirigidas a `main`. `workflow_dispatch` permite iniciarlo manualmente. Una rama con un PR abierto puede generar dos ejecuciones, una por push y otra por el evento del PR, como ocurrió en la prueba de bloqueo.

## Permisos

```yaml
permissions:
  contents: read
```

El token del workflow recibe permiso de lectura del contenido del repositorio. El build necesita obtener el código, pero no modificarlo. Este bloque aplica el principio de mínimo privilegio.

## Trabajo y runner

```yaml
jobs:
  build-y-pruebas:
    name: Build, pruebas y cobertura
    runs-on: ubuntu-latest
```

`build-y-pruebas` es el identificador del trabajo. Su nombre visible, `Build, pruebas y cobertura`, coincide con el check obligatorio del ruleset. `ubuntu-latest` selecciona un runner de GitHub con Ubuntu; cada trabajo utiliza un entorno nuevo. Los pasos siguientes se ejecutan en orden dentro de ese trabajo.

## Obtener el código

```yaml
- name: Descargar el código
  uses: actions/checkout@v7
```

Checkout coloca en el runner la versión correspondiente a la ejecución. Esto permite que Maven encuentre `pom.xml`, las clases y las pruebas. El runner comprueba la versión recibida por GitHub, por lo que un archivo modificado localmente pero sin subir no forma parte de la ejecución remota.

## Preparar Java y la caché

```yaml
- name: Instalar Java 17 (con caché de dependencias Maven)
  uses: actions/setup-java@v6
  with:
    distribution: temurin
    java-version: '17'
    cache: maven
```

Setup Java selecciona Temurin 17, compatible con la versión de compilación definida en `pom.xml`. La caché de Maven reutiliza dependencias descargadas y reduce el tiempo de preparación. Las pruebas siguen ejecutándose: recuperar dependencias no equivale a recuperar un resultado aprobado.

## Compilar, probar y verificar

```yaml
- name: Compilar, probar y verificar cobertura
  run: mvn -B verify
```

`-B` ejecuta Maven en modo batch, apropiado para un proceso automático. `verify` recorre el ciclo de build hasta la verificación: compila código y pruebas, ejecuta JUnit mediante Surefire, empaqueta el JAR y ejecuta los objetivos de reporte y verificación de JaCoCo configurados en el POM.

Si el código no compila, falla una prueba o no se alcanza el mínimo de cobertura, Maven devuelve un estado de error y este paso queda en rojo. `mvn test` ejecuta las pruebas, pero en este proyecto no llega a los objetivos `report` y `check` enlazados a `verify`.

## Resumen de cobertura

El paso `Resumen de cobertura` utiliza `if: always()` para intentar escribir el diagnóstico aunque haya fallado el paso anterior. Busca `target/site/jacoco/jacoco.csv`. Si existe, `awk` omite la cabecera, suma líneas perdidas y cubiertas de todas las clases y calcula:

```text
cobertura = líneas cubiertas / (líneas cubiertas + líneas perdidas) × 100
```

El resultado se escribe en `GITHUB_STEP_SUMMARY`, que aparece en el resumen de Actions. Si no existe el CSV, el resumen informa que no se generó el reporte. Este paso presenta la medición; la decisión de aprobar o rechazar el umbral corresponde a `jacoco:check` en Maven.

En CI #4 el build falló después de generar el reporte: el resumen pudo mostrar 76,9 %. En el fallo de compilación, Maven no alcanzó la generación de JaCoCo.

## Conservar reportes

```yaml
- name: Publicar reportes de pruebas y cobertura
  if: always()
  uses: actions/upload-artifact@v7
  with:
    name: reportes
    path: |
      target/surefire-reports/
      target/site/jacoco/
    if-no-files-found: ignore
```

El artefacto `reportes` conserva los archivos de Surefire y JaCoCo que se hayan generado. `if: always()` permite intentar la publicación después de un fallo. `if-no-files-found: ignore` evita añadir otro fallo cuando no existen archivos para subir. No produce reportes ausentes ni convierte el build fallido en aprobado.

Surefire sirve para revisar qué pruebas fallaron. El HTML de JaCoCo permite explorar las líneas y ramas ejecutadas. La [página de cobertura](https://github.com/MarshallGomez1103/DAYS-Integracion_continua/wiki/Cobertura) relaciona esos archivos con la versión evaluada.

## Pasos automáticos que aparecen en el log

Actions también muestra `Set up job`, los pasos `Post` de Setup Java y Checkout, y `Complete job`. Son tareas de preparación y cierre realizadas por el runner y las acciones utilizadas. Por ejemplo, el paso posterior de Setup Java puede guardar la caché de dependencias; Checkout realiza su limpieza. No corresponden a comandos de negocio adicionales escritos en el YAML.

## Relación con la rama protegida

El workflow realiza las verificaciones y GitHub publica su resultado como un check. El ruleset de `main` utiliza ese check para impedir la integración de un PR fallido. La comprobación completa está en [Rama protegida](https://github.com/MarshallGomez1103/DAYS-Integracion_continua/wiki/Rama-protegida).
