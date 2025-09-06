**Historias de Usuario (con Criterios de Aceptación)**

HU-01: Como usuario, quiero establecer una regla o una instrucción para que se envíe un mensaje a mi familia si se abre una puerta mientras mi casa está vacía.

Criterios de Aceptación:

CA1: La regla se crea y guarda correctamente en el sistema.

CA2: La regla entra en efecto en menos de 5 segundos después de guardada.

CA3: Cuando se cumple la condición (puerta abierta + ubicación vacía), el mensaje se envía automáticamente a los números de contacto previamente configurados en el sistema.

HU-02: Como adulto mayor, quiero un botón de pánico en mi app móvil para alertar tanto a la central como a mis contactos en caso de una emergencia médica o urgencia.

Criterios de Aceptación:

CA1: El botón es visible, fácil de acceder y accionar en la aplicación.

CA2: Al presionar el boton, la central recibe la señal de alarma en menos de 2 segundos.

CA3: El sistema notifica automáticamente a la lista de contactos de emergencia que la persona tenga registrada.

CA4: En caso de no haber conexion la app muestra un mensaje de error y esta reintenta enviar la alerta cada 10 segundos hasta que la conexion se restablezca correctamente

HU-03: Como operario de la central, quiero ver en un mapa satelital todas las ubicaciones de algun sector de la ciudad que hayan perdido comunicación para priorizar su revisión.

Criterios de Aceptación:

CA1: Al seleccionar un sector en la interfaz, el sistema carga el mapa de la zona seleccionada.

CA2: Las ubicaciones que han perdido el contacto se muestran destacadas por un color resaltante en el mapa (preferiblemente rojo).

CA3: Toda la información se es visible en menos de 2 segundos desde que se realizó la selección.

HU-04: Como admin, quiero agregar la configuración para un nuevo país (moneda, impuestos, normas legales) para expandir nuestros servicios.

Criterios de Aceptación:

CA1: Poder crear o agregar un nuevo pais junto con su moneda, porcentaje de impuestos y normas legales, y poder guardar esa informacion desde el panel de administracion correctamente.

CA2: El nuevo país aparece como opción para los clientes durante el registro.

CA3: Al registrar un cliente en el nuevo pais, los cálculos de precios e impuestos se aplican correctamente segun la configuracion guardada.

CA4: Puedo editar la configuracion de un pais existente y los cambios se aplican de inmediato para los nuevos clientes

HU-05: Como usuario, quiero generar un reporte en formato PDF de todos los eventos de monitoreo de mi oficina de la última semana.

Criterios de Aceptación:

CA1: Puedo seleccionar la ubicación que requiera como por ejemplo "Oficina" y el rango de fechas de los últimos 7 días.

CA2: Al solicitar el este reporte, este se genera y descarga en menos de 3 segundos en el formato mencionado.

CA3: El reporte incluye todos los eventos (aperturas, mediciones ambientales, etc.) del período.

HU-06: Como hijo de un adulto mayor, quiero recibir una notificación en mi celular si los signos vitales de mi padre superan un umbral peligroso.

Criterios de Aceptación:

CA1: Puedo configurar el umbral para cada signo vital de la persona como lo es la frecuencia cardíaca (menor de 120).

CA2: Cuando el sensor reporta un valor que supera el umbral, el sistema procesa la señal en menos de 2 segundos.

CA3: Recibo una notificación en mi teléfono de manera inmediata después del procesamiento.

HU-07: Como operario, necesito que el sistema me alerte visual y sonoramente cuando una ubicación pierde contacto con la central.

Criterios de Aceptación:

CA1: La alerta aparece en mi pantalla y en el mapa en menos de 1 segundo desde la pérdida de señal.

CA2: La alerta identifica claramente la ubicación en el mapa y el cliente afectado.

CA3: El sistema registra la alerta y mi acción posterior en el log de auditoría.

HU-08: Como usuario, quiero acceder a la app web para ver el estado actual de todas mis ubicaciones monitoreadas.

Criterios de Aceptación:

CA1: Me autentico en el sistema y me permite el ingreso en menos de 3 segundos.

CA2: Una vez logueado, el panel principal con el estado de todas mis ubicaciones se carga en menos de 2 segundos.

CA3: El estado (seguro, alarma, sin comunicación) se muestra claramente para cada ubicación.

HU-09: Como arquitecto, necesito que el sistema pueda manejar un pico de 50,000 señales por minuto sin degradar el tiempo de respuesta para otros usuarios.

Criterios de Aceptación:

CA1: En una prueba de carga con 50k señales pór minuto, el 99% de las señales se procesan en un tiempo menor o igual a 2 segundos.

CA2: Durante la prueba, el tiempo de respuesta para la app web y de operadores se mantiene dentro de los límites definidos menor o igual a 3 segundos, menor o igual a 2 segundos).

CA3: El sistema no cae durante la prueba de estrés.

HU-10: Como analista de datos, quiero que el sistema ejecute automáticamente el modelo predictivo de riesgo para identificar ubicaciones con alta probabilidad de incidente.

Criterios de Aceptación:

CA1: El modelo se ejecuta automáticamente según una programación definida (ejemplo, cada 1 hora, 3 horas, etc).

CA2: La ejecución del modelo sobre los eventos recientes tarda menos de 4 segundos en realizarse.

CA3: Los resultados de las ubicaciones en riesgo se presentan en una lista priorizada solo para operadores autorizados.