
| Nombre medida        | Número de lenguajes de programación soportados|
|----------------------|--------------------------|
| Propósito            | ¿Cuántos lenguajes de programación soporta la herramienta?                      |
| Método de aplicación | Contar el número de lenguajes de programación aceptados|
| Medición fórmula     | X = A.  Siendo A = número de lenguajes de programación aceptados en la herramienta a evaluar                                                                     |
| Interpretación       | Mejor cuanto mayor sea el número de lenguajes de programación aceptados    |
| Tipo escala          | Ratio                       |
| Tipo medida          | X = count                         |
| Fuente de medición   | Información oficial de la herramienta de medición                        |


| Nombre medida        | Número de repositorios de gestión de proyectos soportados |
|----------------------|----------------------------------------------------------------------------------|
| Propósito            | ¿Cuántos repositorios de gestión de proyectos soporta la herramienta?                                                                        |
| Método de aplicación | Contar el número de repositorios aceptados por la herramienta|
| Medición fórmula     | X = número de repositorios en los que se puede integrar la herramienta a evaluar                                              |
| Interpretación       | 0 <= X.  Mejores valores mayores.                       |
| Tipo escala          | Ratio|
| Tipo medida          | X = count                         |
| Fuente de medición   | Información oficial de la herramienta de medición                       |


| Nombre medida        | Cantidad de métricas(Lines of Code, Bugs Vulnerabilities, Code Smell, Coverage, Duplications) |
|----------------------|-----------------------------------------------------------------------------------------------|
| Propósito            | ¿Cuántas métricas de calidad de código fuente proporciona la herramienta?
| Método de aplicación | Contar el número de métricas que aporta la herramienta | 
| Medición fórmula     | X = número de métricas informadas por la herramienta a evaluar                                                                                      |
| Interpretación       | 0 < X. Mejores valores mayores.                                                                                             |
| Tipo escala          | Ratio                                                                                               |
| Tipo medida          | X = count                                                                                            |
| Fuente de medición   | Evaluación manual de la herramienta                                                                                               |


| Nombre medida        | Número de características  (Reliability, Security, Maintainability...) |
|----------------------|------------------------------------------------------------------------|
| Propósito            | ¿Cuántas características de calidad del software según ISO 9126 soporta la herramienta?
| Método de aplicación |  Contar el número de características que aporta la herramienta. |
| Medición fórmula     | X = número de características informadas por la herramienta a evaluar                                                                      |
| Interpretación       | 0 <= X . Mejores valores mayores.                                                                    |
| Tipo escala          | Ratio                                                                       |
| Tipo medida          | X = count                                                                          |
| Fuente de medición   | Evaluación manual de la herramienta                                                                       |


| Nombre medida        | Configuración de reglas/issue/heurísticas de calidad |
|----------------------|------------------------------------------------------|
| Propósito            | ¿Permite la herramienta configurar reglas, issues o heurísticas? |
| Método de aplicación | Comprobar si la herramienta permite configurar reglas, issues o heurísticas. |
| Medición fórmula     | X = Verdadero o Falso. |
| Interpretación       | X = Verdadero, si permite la configuración. - X = Falso, si no la permite. |
| Tipo escala          | 2 Valores: Verdadero y Falso. |
| Tipo medida          | Nominal |
| Fuente de medición   | Información de cada una de las herramientas. |


| Nombre medida        | Exportación de resultados (cvs/html/xml) |
|----------------------|------------------------------------------|
| Propósito            | ¿Permite la herramienta exportar los datos? |
| Método de aplicación | Comprobar si la herramienta es capaz de exportar los datos. |
| Medición fórmula     | X = Verdadero o Falso. |
| Interpretación       | X = Verdadero, si permite la exportación. - X = Falso, si no lo permite. |
| Tipo escala          | 2 Valores: Verdadero y Falso. |
| Tipo medida          | Nominal |
| Fuente de medición   | Información de cada una de las herramientas. |


| Nombre medida        | Número indicadores gráficos con los que trabaja |
|----------------------|-------------------------------------------------|
| Propósito            | ¿De cuántos indicadores gráficos dispone cada herramienta? |
| Método de aplicación | Contar el número de gráficos que aporta la herramienta|
| Medición fórmula     | X = número de gráficos diferentes que ofrece la herramienta a evaluar                                                                                 |
| Interpretación       | 0 <= X.  Mejores valores mayores                    |
| Tipo escala          | Ratio |
| Tipo medida          | X = count                        |
| Fuente de medición   | Información oficial de la herramienta de medición                        |


| Nombre medida        | Modelo de servicio |
|----------------------|---------------------------------- |
| Propósito            | ¿Sobre qué modelo de computación se presta el servicio proporcionado por la herramienta? |
| Método de aplicación | Comprobar si la herramienta se presta en modo Cloud, Escritorio o si soporta ambas opciones. |
| Medición fórmula     | Cloud / Aplicación escritorio |
| Interpretación       | Mejor si emplea ambos métodos |
| Tipo escala          | Nominal |
| Tipo medida          | 3 valores: Cloud, Escritorio, ambos |
| Fuente de medición   | Información de cada herramienta |


| Nombre medida        | Tiempo de evaluación de calidad del benchmark |
|----------------------|---------------------------------- |
| Propósito            | ¿Cuánto tarda el benchmark en evaluar la calidad del proyecto? |
| Método de aplicación | Cronometrar el tiempo que tarda en evaluar un proyecto. |
| Medición fórmula     | X = A. Siendo A = tiempo transcurrido para el benchmark |
| Interpretación       | 0 <= X Cuanto pequeño mejor Mejor cuanto menor |
| Tipo escala          | Intervalo |
| Tipo medida          | Time X = count (segundos) |
| Fuente de medición   | Proyecto base para medida de tiempo: https://github.com/aav0038/poolobject |


| Nombre medida        | Badge para el repositorio |
|----------------------|---------------------------------- |
| Propósito            | ¿Genera un badge personalizado para nuestro repositorio? |
| Método de aplicación | Comprobar si la herramienta nos genera un badge. |
| Medición fórmula     | X = Verdadero o Falso. |
| Interpretación       | X = Verdadero, si tiene badge - X = Falso, si no lo tiene |
| Tipo escala          | Nominal |
| Tipo medida          | 2 Valores: Verdadero y Falso. |
| Fuente de medición   | Información de cada una de las herramientas. |


| Nombre medida        | Métodos de autenticación de usuarios |
|----------------------|---------------------------------- |
| Propósito            | ¿De cuántos métodos de autenticación dispone la herramienta? |
| Método de aplicación | Contar el número de métodos de autenticación que provee la herramienta. |
| Medición fórmula     | X = número de métodos de autenticación aceptados en la herramienta a evaluar. |
| Interpretación       | 0 <= X. Mejor cuanto mayor. |
| Tipo escala          | Ratio |
| Tipo medida          | X = count |
| Fuente de medición   | Páginas de la documentación de cada herramienta. |