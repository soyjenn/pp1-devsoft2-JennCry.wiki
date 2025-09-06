|Requerimiento RF|ID|Descripción|
|-|-|-|
|RF-01|Gestión de Ubicaciones|Los usuarios deben poder crear y administrar las ubicaciones para monitorear casa, oficina, etc. A través de una app móvil y web.|
|RF-02|Monitoreo Básico|El sistema debe monitorear y alertar sobre la apertura de puertas y ventanas.|
|RF-03|Monitoreo Ambiental|El sistema debe medir y alertar sobre temperatura, humedad, niveles de CO2, y presencia de humo o gas.|
|RF-04|Monitoreo de Salud|El sistema debe permitir el control de signos vitales para el cuidado de adultos mayores.|
|RF-05|Gestión de Reglas|Los usuarios deben poder definir reglas personalizadas que manden  mensajes, notificaciones, alarmas a autoridades a los eventos.|
|RF-06|Botón de Pánico|El sistema debe ofrecer un botón de pánico físico y en app.|
|RF-07|Generación de Reportes|Los usuarios deben poder generar reportes de monitoreo entre rangos de fechas.|
|RF-08|Dashboard de Operadores|La central debe mostrar en un mapa el estado de las ubicaciones y alertar en menos de 1s ante pérdida de contacto.|
|RF-09|Anticipación de eventos|El sistema debe aprovechar la información pasada para predecir problemas que puedan ocurrir.|
|RF-10|Auditoría de Operadores|Todas las actividades de los operadores de la central deben quedar registradas para auditoría.|

|Requerimiento RNF|ID|Descripción|
|-|-|-|
|RNF-01|Escalabilidad de Señales|El sistema debe procesar normalmente 10,000 señales/minuto, con picos de hasta 50,000.|
|RNF-02|Rendimiento|El procesamiento de una señal en la central debe tomar en menos de 2 segundos.|
|RNF-03|Rendimiento de Reglas|Una nueva regla debe estar operativa en menos 5 segundos.|
|RNF-04|UI/UX|El login debe tomar menos de  3s. La consulta de ubicaciones, eventos 24h y reglas debe tomar en menos de 2s. La generación de reportes debe tomar menos de 3s.|
|RNF-05|Rendimiento - Visualización|La visualización de la pérdida de contacto en el mapa de operadores debe ser en 1s. Visualizar el estado de clientes por sector en el mapa debe tomar  menos de 2s.|
|RNF-06|Disponibilidad|La central y la aplicación deben tener una disponibilidad 7x24x365. La central debe tener una disponibilidad del 99.95%.|
RNF-07|	Escalabilidad de Usuarios|El sistema debe soportar el crecimiento de operadores de 20 a 100.|
|RNF-08|Seguridad|Todos los datos de usuarios, reglas, alarmas y dispositivos deben ser privados y estar protegidos.|
|RNF-09|Autenticación|Se debe garantizar que no haya suplantación de usuarios.|
|RNF-10|Mantenibilidad|Los cambios por actualización de sensores deben realizarse en menos de 20 horas/hombre. Agregar un nuevo país moneda, normas debe tomar menos de 40 horas/hombre.|
|RNF-11|Confiabilidad|El botón de pánico debe tener la mayor disponibilidad posible.|

















