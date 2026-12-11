# Sistema autónomo de monitorización y optimización hospitalaria

1.
    a. El hospital tiene los datos incompletos, de distintas fuentes, no sincronizados y no coordinados. Quiere un sistema que organice estos datos de forma autónoma, sea capaz de predecir la demanda y monitorizar la fluctuación de ocupación de camas, entre otros. Debe dar la información al personal médico de la forma más simple posible, para que sean ellos quien tomen una decisión final sobre pacientes individules. Asimismo, necesita optimizar el uso y peticiones de sus recursos.
    b. Comparar la estimación de la demanda futura y la demanda real. Minimizar falsos positivos y falsos negativos en la estimación de saturación de urgencias y camas. Material que falta/que sobra en la optimización de recursos.
    c. Gracias a una información más sincronizada y coordinada en tiempo real, los médicos o directores del hospital pueden tomar acciones o decisiones más rápidamente (la enfermedad no espera).
2.
    a. Urgencias, gestión de camas
    b. Ingresos, altas, recursos humanos, histórico hospitalario (más batch)
    c. Medallion architecture

3.

4.
    - Número de pacientes
    - 
    - Regresión

5.
    - Proceso continuo: monitorizando la llegada de eventos y lanzando alertas cuando los datos no se procesen correctamente, con un número limitado de reintentos por parte del orquestador.
    - Recuperación ante fallos: Monitorización del pipeline y logs. Como vamos guardando los datos históricos, podemos recuperarlos hasta el momento del fallo.
    - Control de duplicados: mediante transformación de los datos y claves primarias.
    - Monitorización de latencia: Con un timestamp
    - Seguridad y trazabilidad: podríamos añadir una columna con la fecha en cada dato.

6.

7. Dashboard y KPIs. Comparar los resultados de las reglas estáticas con los resultados del modelo.
