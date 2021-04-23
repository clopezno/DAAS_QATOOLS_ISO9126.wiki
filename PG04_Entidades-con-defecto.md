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
|Long Method |Método     |encodeBytesToBytes(byte[] source, int off, int len, int options)             |Líneas 648-770 https://github.com/TooTallNate/Java-WebSocket/blob/master/src/main/java/org/java_websocket/util/Base64.java          | VG = 25 (Máximo=10) NLOC = 123  (Máximo = 100)  |PMD y SourceMeter  
|            |           |             |          |                         |                         |

**Defectos dentro de clases- Complejidad innecesaria**

|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
| God Class | Clase | FachadaMetricasGitHub | Toda la clase: https://github.com/rlp0019/Activiti-Api/blob/master/src/lector/FachadaMetricasGitHub.java | WMC=47; ATFD=8; TCC=22,72% | inCode y PMD |
| God Class | Clase | Draft_6455 | Toda la clase: https://github.com/TooTallNate/Java-WebSocket/blob/master/src/main/java/org/java_websocket/drafts/Draft_6455.java | WMC = 189; ATFD = 168; TCC = 13,913% | inCode y PMD |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |

**Defectos dentro de clases -  Duplicación**

|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|

|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |


**Defectos dentro de clases -  Lógica condicional**

|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
| Switch Statement | Clase | WeatherUtils | Toda la clase  https://github.com/davidmigloz/go-bees/blob/master/app/src/main/java/com/davidmiguel/gobees/utils/WeatherUtils.java | VG, NLOC=437(clase de mayor tamaño del proyecto) | PMD y SourceMeter |
| Switch Density | Clase          | doHandshake             | Líneas 282-397 https://github.com/TooTallNate/Java-WebSocket/blob/master/src/main/java/org/java_websocket/SSLSocketChannel.java          | V(G)=27 (Máximo 10)                        | PMD y SourceMeter                        |
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |

**Defectos entre clases - Datos**

|     C1     |     C2    |     C3      |    C4    |          C5             |         C6              |
|------------|-----------|-------------|----------|-------------------------|-------------------------|
| Data Class | Clase | MeteoRecord  | Toda clase https://github.com/davidmigloz/go-bees/blob/master/app/src/main/java/com/davidmiguel/gobees/data/model/MeteoRecord.java | LCOM  | InCode y Visual: sólo métodos set() y get() |
| Data Class | Clase | Definicion | Toda la clase: https://github.com/rlp0019/Activiti-Api/blob/master/src/motormetricas/Descripcion.java | WOC = 0%  < 33% (mín) - Indica  que la clase en su totalidad está compuesta por variables y métodos de acceso a las mismas. NOAM > 5 (máx) y WMC = 10 < 50 (máx) – Indica que a pesar de tener muchos métodos de acceso, la clase tiene una complejidad de métodos baja. | inCode y PMD |
|     Data Class       |    Clase       |       MeteoRecord      |    33-265 https://github.com/davidmigloz/go-bees/tree/master/app/src/main/java/com/davidmiguel/gobees/data/model      |           -              |   inCode                      |
|     Data Clump       |    Clase       |       GoBeesDataSource.getRecording      |    https://github.com/davidmigloz/go-bees/blob/master/app/src/main/java/com/davidmiguel/gobees/data/source/GoBeesDataSource.java     |           -              |   inCode                      |
| Data Class | Clase | Descripcion | Toda la clase: https://github.com/rlp0019/Activiti-Api/blob/master/src/motormetricas/Descripcion.java | WOC=0%; NOPA=0; NOAM=9; WMC=10 | inCode y PMD |
| Data Class | Clase | SeparadorMetricas| Toda la clase: https://github.com/rlp0019/Activiti-Api/blob/master/src/motormetricas/csv/SeparadorMetricas.java | WOC=0%; NOPA=0; NOAM=18; WMC=32 | inCode y PMD |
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
| Feature Envy | Método | creaDatosTabla | Líneas 217-257: https://github.com/rlp0019/Activiti-Api/blob/master/src/motormetricas/csv/ManagerCSV.java | - | inCode |
| Feature Envy | Método | getMetricasRepositorioHtml | Líneas 260-290: https://github.com/rlp0019/Activiti-Api/blob/master/src/gui/PrincipalFX.java | - | inCode y PMD |
| Feature Envy | Método | testQuartiles | Líneas 183-228: https://github.com/rlp0019/Activiti-Api/blob/master/test/test/PrincipalTest.java | - | inCode y PMD |
| Feature Envy | Método | addMetricasProyecto | Líneas 145-154: https://github.com/rlp0019/Activiti-Api/blob/master/src/motormetricas/csv/ManagerCSV.java | - | inCode y PMD |
| Feature Envy | Método | testSeparadorMetricasCSV | Líneas 234-270: https://github.com/rlp0019/Activiti-Api/blob/master/test/test/PrincipalTest.java | - | inCode y PMD |
| Message Chains | Método | getMetricas | Líneas 75-108: https://github.com/rlp0019/Activiti-Api/blob/master/src/motormetricas/ResultadoMetrica.java | - | inCode |
| Message Chains | Método | comparaValores | Líneas 441-478: https://github.com/rlp0019/Activiti-Api/blob/master/src/lector/FachadaMetricasGitHub.java | - | inCode y PMD |
| Message Chains | Método | comparar | Líneas 386-430: https://github.com/rlp0019/Activiti-Api/blob/master/src/lector/FachadaMetricasGitHub.java | - | inCode y PMD |
| Message Chains | Método | generarArchivo | Líneas 567-574: https://github.com/rlp0019/Activiti-Api/blob/master/src/lector/FachadaMetricasGitHub.java | - | inCode |
| Feature Envy | Método | translateSingleFrame(ByteBuffer buffer) | Líneas 517-574: https://github.com/TooTallNate/Java-WebSocket/blob/master/src/main/java/org/java_websocket/drafts/Draft_6455.java | CBO: 33 (Máximo = 10); LCOM: 3 (Máximo = 1) | inCode y SourceMeter |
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
| Long Method | Método | FachadaMetricasGitHub | Líneas 87 a 239: https://github.com/rlp0019/Activiti-Api/blob/master/src/lector/FachadaMetricasGitHub.java | TLLOC = 151 > 104 (máx) | PMD y SourceMeter |
|    Feature Envy        |    Método       |  generateHive           |      207-227 https://github.com/davidmigloz/go-bees/tree/master/app/src/main/java/com/davidmiguel/gobees/data/source/local    |          -               |        inCode                 |
|    Feature Envy        |    Método       |  parseCurrentWeatherJson          |      74-169 https://github.com/davidmigloz/go-bees/blob/master/app/src/main/java/com/davidmiguel/gobees/data/source/network/OpenWeatherMapUtils.java    |          -               |        inCode                 |                       
|            |           |             |          |                         |                         |
|            |           |             |          |                         |                         |