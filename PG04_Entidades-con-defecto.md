En este apartado se presentan un conjunto de entidades de código con defectos identificadas. 
Para la identificación de defectos se utilizan herramientas específicas (InCode y PMD), herremientas de medición y valores umbrales (SourceMeter y RefactorIT) e inspecciones de código manual.

Por cada instancia del defecto identificada se debe crear una fila con la siguiente información:
C1: Nombre del defecto.
C2: Tipo de la entidad [subsistema|clase|método].
C3: Nombre único (cualificado) de la entidad anómala. Un mismo defecto puede involucrar varias entidades, una fila por cada una. 
C4: Rango de líneas de código donde aparece e hiperenlace al código fuente de la entidad del repositorio público  
C5: Conjunto de métricas e intervalos utilizados para su identificación si existen.
C6: Otras consultas aplicadas para la detección.

### Paquetes con defectos
|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |

### Clases con defectos


**Defectos dentro de clases- Medibles**

|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
|Long Method |Método     |GetStringFromWeatherCondition()| Líneas 194 - 436  https://github.com/davidmigloz/go-bees/blob/master/app/src/main/java/com/davidmiguel/gobees/utils/WeatherUtils.java       | CLOC = 9 (máximo) NLOC = 212 (Máximo) VG alto | PMD y SourceMeter |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |

**Defectos dentro de clases- Complejidad innecesaria**

|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |

**Defectos dentro de clases -  DuplicaciónLógica condicional**

|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
| Switch Statement | Clase | WeatherUtils | Toda la clase  https://github.com/davidmigloz/go-bees/blob/master/app/src/main/java/com/davidmiguel/gobees/utils/WeatherUtils.java | VG, NLOC=437(clase de mayor tamaño del proyecto) | PMD y SourceMeter |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |

**Defectos entre clases - Datos**

|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
| Data Class | Clase | MeteoRecord  | Toda clase https://github.com/davidmigloz/go-bees/blob/master/app/src/main/java/com/davidmiguel/gobees/data/model/MeteoRecord.java | LCOM  | InCode y Visual: sólo métodos set() y get() |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |

**Defectos entre clases – Herencia**

|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |

**Defectos entre clases – Responsabilidad**

|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |

**Defectos entre clases- Adecuación al cambio**

|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |

**Defectos entre clases- Biblioteca de clases**

|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |


### Métodos con defectos

|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |