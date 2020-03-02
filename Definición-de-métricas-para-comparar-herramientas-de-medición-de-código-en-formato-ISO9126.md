
| Nombre medida        | Lenguaje de programación |
|----------------------|--------------------------|
| Propósito            | Saber la capacidad de la herramienta de medición de código para poder evaluar un proyecto desarrollado en cualquier lenguaje de programación                        |
| Método de aplicación | Contar el número de lenguajes de programación aceptados|
| Medición fórmula     | X = A.  Siendo A = número de lenguajes de programación aceptados en la herramienta a evaluar                                                                     |
| Interpretación       | Mejor cuanto mayor sea el número de lenguajes de programación aceptados    |
| Tipo escala          | Absoluta                         |
| Tipo medida          | X = count A                          |
| Fuente de medición   | Información oficial de la herramienta de medición                        |



| Nombre medida        | Integración con repositorios de gestión de proyectos (Github, Bitbucket, GitLab) |
|----------------------|----------------------------------------------------------------------------------|
| Propósito            | Saber la capacidad de la herramienta de medición de código para poderse integrar en cualquier repositorio de gestión de proyectos                                                                                 |
| Método de aplicación | Contar el número de repositorios aceptados por la herramienta y comparar con el mayor número de repositorios aceptados del conjunto de todas las herramientas |
| Medición fórmula     | X = A/B. Siendo A = número de repositorios en los que se puede integrar la herramienta a evaluar  y B = mayor número de repositorios aceptados del conjunto de todas las herramientas                                                                                 |
| Interpretación       | 0 <= X <=1.  Mejor cuanto más cerca a 1                          |
| Tipo escala          | Ratio|
| Tipo medida          | X = count/count A = count B = count                          |
| Fuente de medición   | Información oficial de la herramienta de medición                       |


| Nombre medida        | Tipo de servicio en que se utiliza |
|----------------------|---------------------------------- |
| Propósito            | Conocer el tipo de ejecución de la aplicación |
| Método de aplicación | Contar cuántos tipos de ejecución tiene la herramienta y comparar con el número total de métodos disponibles |
| Medición fórmula     | Cloud / Aplicación escritorio |
| Interpretación       | Mejor si emplea ambos métodos |
| Tipo escala          | Nominal |
| Tipo medida          | 3 valores: Cloud, Escritorio, ambos |
| Fuente de medición   | Información de cada herramienta |


| Nombre medida        | Cantidad de métricas(Lines of Code, Bugs Vulnerabilities, Code Smell, Coverage, Duplications) |
|----------------------|-----------------------------------------------------------------------------------------------|
| Propósito            | Conocer la capacidad de la herramienta para aportar información referente a métricas software
| Método de aplicación | Contar el número de métricas que aporta la herramienta y comparar con el mayor número de métricas del conjunto de herramientas evaluadas | 
| Medición fórmula     | X = A/B. Siendo A = número de métricas informadas por la herramienta a evaluar y B = mayor número de métricas del conjunto de herramientas evaluadas                                                                                              |
| Interpretación       | 0 <= X <=1. Mejor cuanto más cerca a 1                                                                                              |
| Tipo escala          | Ratio                                                                                               |
| Tipo medida          | X = count/count A = count B = count                                                                                              |
| Fuente de medición   | Evaluación manual de la herramienta                                                                                               |


| Nombre medida        | Número de características  (Reliability, Security, Maintainability...) |
|----------------------|------------------------------------------------------------------------|
| Propósito            | Conocer la capacidad de la herramienta para aportar información referente a distintas características del software
| Método de aplicación |  Contar el número de características que aporta la herramienta y comparar con el mayor número de características del conjunto de herramientas evaluadas |
| Medición fórmula     | X = A/B. Siendo A = número de características informadas por la herramienta a evaluar y B = mayor número de características del conjunto de herramientas evaluadas                                                                       |
| Interpretación       | 0 <= X <=1. Mejor cuanto más cerca a 1                                                                       |
| Tipo escala          | Ratio                                                                       |
| Tipo medida          | X = count/count A = count B = count                                                                          |
| Fuente de medición   | Evaluación manual de la herramienta                                                                       |


| Nombre medida        | Configuración de reglas/issue/heurísticas de calidad |
|----------------------|------------------------------------------------------|
| Propósito            | Conocer si la herramienta permite configurar reglas, issues o heurísticas. |
| Método de aplicación | Comprobar si la herramienta permite configurar reglas, issues o heurísticas. |
| Medición fórmula     | X = Verdadero o Falso. |
| Interpretación       | X = Verdadero, si permite la configuración. - X = Falso, si no la permite. |
| Tipo escala          | 2 Valores: Verdadero y Falso. |
| Tipo medida          | Nominal |
| Fuente de medición   | Información de cada una de las herramientas. |


| Nombre medida        | Exportación de resultados (cvs/html/xml) |
|----------------------|------------------------------------------|
| Propósito            | Conocer si la herramienta es capaz de exportar los datos. |
| Método de aplicación | Comprobar si la herramienta es capaz de exportar los datos. |
| Medición fórmula     | X = Verdadero o Falso. |
| Interpretación       | X = Verdadero, si permite la exportación. - X = Falso, si no lo permite. |
| Tipo escala          | 2 Valores: Verdadero y Falso. |
| Tipo medida          | Nominal |
| Fuente de medición   | Información de cada una de las herramientas. |


| Nombre medida        | Número indicadores gráficos con los que trabaja |
|----------------------|-------------------------------------------------|
| Propósito            | Valorar la capacidad de la herramienta de medición de código de ayudarnos a interpretar los resultados por medio de gráficos |
| Método de aplicación | Contar el número de gráficos que aporta la herramienta y comparar con el mayor número de gráficos del conjunto de todas las herramientas |
| Medición fórmula     | X = A/B. Siendo A = número de gráficos diferentes que ofrece la herramienta a evaluar y B = mayor número de gráficos del conjunto de todas las herramientas                                                                                 |
| Interpretación       | 0 <= X <=1.  Mejor cuanto más cerca a 1                          |
| Tipo escala          | Ratio |
| Tipo medida          | X = count/count A = count B = count                          |
| Fuente de medición   | Información oficial de la herramienta de medición                        |