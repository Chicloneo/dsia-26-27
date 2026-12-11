# Sistema autónomo de detección de operaciones sospechosas

1.
    a. Detección de operaciones frauduentas en un banco en base a una serie de datos.
    b. Dado que hemos detectado la operación como fraudulenta, cuál es fraudulenta de verdad. En porcentaje; dividiendo las reales entre las detectadas.
    Número de operciones posiblemente fraudulentas.
    Número de operaciones detectadas por cliente.
    c. Falso positivo: detectamos que vava hacer fraude. Si se le notifica, se reduce su satisfacción. Por ejemplo, le podríamso bloquear la cuenta sin necesidad real.
    Falso negativo: fraude y no nos damos cuenta xd.

2.
    a. Híbrida porque se requieren tanto datos reales como históricos.
    b. Número de operaciones que ha realizado recientemente, cantidad de dinero, geolocalización, con qué dispositivo, dinero disponible, ingresos recientes, ...
    c. Una vez tenemos los datos en bronce, usamos un EDA para realizar la transformación en la capa silver.

3.
    Obtenemos la información histórica de los clientes, actualizándola con sus datos diarios. Almacenaríamos features sobre su actividad, como se ha indicado antes (número de operaciones que ha realizado recientemente, cantidad de dinero, geolocalización, con qué dispositivo, dinero disponible, ingresos recientes, ...).

4.

5.
    - Proceso continuo: monitorizando la llegada de eventos y lanzando alertas cuando los datos no se procesen correctamente, con un número limitado de reintentos por parte del orquestador.
    - Recuperación ante fallos: Monitorización del pipeline y logs. Como vamos guardando los datos históricos, podemos recuperarlos hasta el momento del fallo.
    - Control de duplicados: mediante transformación de los datos y claves primarias.
    - Monitorización de latencia: Con un timestamp
    - Seguridad y trazabilidad: podríamos añadir una columna con la fecha en cada dato.

6.

7. Dashboard y KPIs. Comparar los resultados de las reglas estáticas con los resultados del modelo.
