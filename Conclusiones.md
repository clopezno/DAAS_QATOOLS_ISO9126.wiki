Una vez definidas las medidas sobre la calidad del producto software, es necesario indicar que no son suficientes para valorar la adecuación de las herramientas a cualquier proyecto software, dado que no todos tendrán las mismas necesidades y/o requisitos. Es por tanto necesario establecer un contexto para realizar una evaluación objetiva. En nuestro caso supondremos el siguiente escenario hipotético:
- Proyecto de desarrollo en Java sobre repositorio github. Dado que está cerrada la elección de entorno de desarrollo, el soporte de otros lenguajes o repositorios es interesante pero no crítico.
- El proyecto va a ser sometido a diferentes auditorías de calidad y seguridad, por lo que se prefieren sistemas que se adhieran lo más posible a los estándares de la industria y que dispongan de todas aquellas características que permitan efectuar un seguimiento detallado y realizar análisis e informes de calidad.
- Es preferible la ejecución local del proceso de revisión de código, aunque podría valorarse soluciones en la nube.
- El tiempo de evaluación de calidad del benchmark no será un factor determinante, aunque si lo tendremos en cuenta. Tras el análisis de la medida para las distintas herramientas, podríamos entrar a valorar si hay algún valor mucho más elevado que el resto, y tras determinar el número aproximado de veces que se va a ejecutar este benchmark en un intervalo determinado de tiempo, en caso de que sea un número considerable, añadir una penalización extra.
- Se valora favorablemente la generación de un badge para añadir a nuestro repositorio.

Con este escenario establecido, podemos cuantificar o ponderar las diferentes medidas para obtener un indicador final de adecuación de cada herramienta a nuestro proyecto, que llamaremos I. Estos criterios son en nuestro caso más o menos arbitrarios y en un escenario real habría que acordarlo con las diferentes partes implicadas.

|     Medida          | I          |
|---------------------|------------|
| Lenguaje            | X*0.1| 
| Integración         | X*1|
| #Métricas de código | X*10| 
| #Características    | X*20|
| #Configuración      | Verdadero: 50, Falso: 0| 
| Exportación         | Verdadero: 200, Falso: 0|
| #Gráficos           | X*5| 
| Modelo de Servicio  | Cloud:0, Local:50, Ambos:50| 
| T. eval. benchmark  | -(X*0,1)| 
| Badge               | Verdadero: 20, Falso: 0| 

Informados estos criterios, podemos entonces proceder a valorar objetivamente la adecuación de las diferentes herramientas:

|        Medida       | I(Codacy) | I(Codebeat) | I(Code Climate) | I(SonarQube) |
|---------------------|--------|----------|--------------|-----------|
| Lenguaje            |3.6 |1.5|1.1|2.7 | 
| Integración         |6   |5  |5  |5   | 
| #Métricas de código |30  |30 |40 |40  | 
| #Características    |60  |20 |60 |140 | 
| #Configuración      |50  |0  |50 |50  | 
| Exportación         |0   |200|0  |0   | 
| #Gráficos           |15  |5  |25 |25  | 
| Modelo de Servicio  |0   |0  |0  |50  | 
| T. eval. benchmark  |-6  |?  |?  |?   | 
| Badge               |20  |?  |?  |?   | 
||||||
| __Total__               |__180.6__ |__261.5__|__181.1__|__312.7__|

Por tanto en nuestro caso la elección sería Sonar Qube. La justificación se encuentra implícita en la propia definición de la métrica compuesta I, lo que convierte la elección en auditable. No obstante, es necesario indicar que el empleo de este tipo de métricas agregadas descarta gran cantidad de información, que no debe dejarse de lado sino formar parte de una segunda fase de análisis.
Faltaría añadir la baremación del tiempo de carga y el badge, ya que al faltar su medición en 3 herramientas no se ha tomado en cuenta.

### Conclusiones sobre Codebeat: 
La elección se ha basado en la posibilidad de comparación con otra de las herramientas que se ha planteado (Codacy), que ya he utilizado.

He podido comprobar como el número de gráficos (1 tabla respecto a las 3 de Codacy), características (sólo líneas de código frente a las 3 de Codacy) o lenguajes de programación soportados (10 frente a los 29 de Codacy) es bastante inferior a los presentados por Codacy.

Tampoco presenta la posibilidad de configurar las reglas, issues, etc., aunque sí permite ocultar aquellos que deseemos.
En cuanto a la exportación, aunque no permite el obtener informes directamente desde la página, sí permite la integración con librerías específicas de Ruby, Javascript, Typescript o Go que lo realizan.

Finalmente, el uso de estas métricas no muestra la buena organización que tiene la herramienta (en mi opinión, mejor que la de Codacy), que además permite el mostrar u ocultar determinados errores, warnings, etc.



### Conclusiones sobre Code Climate: 

Se ha escogido esta aplicación para poder conocer una nueva aplicación desconocida hasta la fecha que nos permite evaluar códigos de programación de varios lenguajes de los más utilizados.

Es inferior en cuanto a lenguajes soportados que Codacy y es similar a Codebeat. Lo mismo pasa con la integración de otros repositorios.
Es mejor que el resto en gráficos, siendo este su punto fuerte ya que de un solo vistazo nos permite ver los aspectos más relevantes del análisis realizado.

Su ejecución es únicamente online. Pero dispone de un plug-in utilizable con Github. lo cuál es una ventaja competitiva frente al resto de opciones.


### Conclusiones sobre Codacy:

Codacy es una herramienta de análisis de código y calidad sencilla de utilizar, en la que se ofrece de forma rápida todas las funcionalidades necesarias y que permite una configuración altamente personalizada.

Fijándonos en la tabla de evaluación podemos destacar las siguientes virtudes y defectos (comparándola a las otras dos herramientas que están incluidas a la hora de redactar estas conclusiones).

#### Virtudes:
- Gran número de lenguajes de programación que permite evaluar. Codacy es capaz de evaluar 36 lenguajes de programación frente a los 27 de SonarQube. Esta característica adquiere una mayor importancia si el lenguaje elegido para el desarrollo de la aplicación a controlar sólo está incluido en Codacy. Pero también puede desvirtuar la valoración, ya que habría que analizar para cada lenguaje el porcentaje de utilización que tiene en el mundo de la programación. Sería posible que con los 10 programas que analiza Codebeat y Code Climate se llegase al 99% de los lenguajes y que Codacy no incluyese alguno de los lenguajes importantes. Por eso, se debería modificar o ampliar esta métrica, incluyendo de alguna forma los lenguajes en concreto y su porcentaje de utilización.
- Integración. Capaz de integrarse con los 3 repositorios
- Características.  3 características. Igual número que Code Climate. Muy por debajo se queda Codebeat con una única.
- Configuración. Permitido al igual que Code Climate y a diferencia de Codebeat
- Badge. Aporta un badge que podemos añadir a nuestro repositorio.

#### Defectos:
- Exportación. No se permite exportar resultados. A diferencia de Codebeat que sí que se permite.
- Gráficos. Pobre representación gráfica (0.6). Aunque es cierto que Codebeat está por debajo (0.2), CodeClimate está muy por encima (5/5)

Por eso, podemos asegurar que, comparándola con Codebeat y Code Climate en la tabla de evaluación de herramientas, Codacy nos ofrece mayores prestaciones.
Está por encima en lenguajes, integración.
Tiene el valor más alto, junto otras, en características y configuración.
Tan sólo está ligeramente por debajo al resto en métricas de código y gráficos.
Se tiene que comprobar para las otras herramientas si disponen de badge y de su tiempo de carga para poder valorar estos criterios.

### Conclusiones sobre Sonarqube:

Sonarqube (anteriormente conocido como Sonar) ha sido una herramienta pionera en
la industría de software de análisis de código y calidad. Los resultados de la evaluación 
confirman que aún a día de hoy es una muy buena opción: 
- Soporta un gran número de lenguajes de programación (23), cerca del primer clasificado en
esta categoría  (Codacy - 30 lenguajes) y con una gran ventaja sobre el siguiente clasificado en esta categoría (Codebeat, Code Climate - 10 lenguajes). 
- Es la herramienta más versátil en cuanto al tipo de servicio. Además de ofrecer un servicio SaaS, Sonarqube puede descargarse e instalarse en un servidor de forma que puede ser accesible offline. 
- Es líder en cuanto a características del software que permite medir (Reliability, Security, Maintainability, Coverage, Duplications, Size, Complexity), si bien es posible que en la evaluación del resto de herramientas  solo se hayan considerado tres características (Reliability, Security, Maintainability...)
- Permite la configuración de métricas así como el mantenimiento de diversos perfiles de los conjuntos de métricas.
- Se integra con los repositorios online más importantes (Github y Bitbucket) así como con Azure Repos.
- No permite exportación de informes si bien ofrece la posibilidad de acceder a los datos "en bruto" a través de API 
- Ofrece gráficos que permiten identificar de un vistazo los puntos más conflictivos del código así como la evolución de valores de las distintas métricas.
- Podemos resolver defectos como: duplicidad de código, problemas de diseño, detección de vulnerabilidades, y monitorización de cobertura.
- Se integra correctamente con herramientas de integración continua como Jenkins, por lo que podemos automatizar este análisis cada vez que un desarrollador sube código.
