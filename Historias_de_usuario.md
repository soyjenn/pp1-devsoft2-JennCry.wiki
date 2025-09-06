**Historias de Usuario (con Criterios de Aceptación)**

HU-001: Como usuario, quiero definir una regla para que se envíe un mensaje a mi familia si se abre una puerta mientras mi casa está vacía.

Criterios de Aceptación:

CA1: La regla se crea y guarda correctamente en el sistema.

CA2: La regla entra en efecto en menos de 5 segundos después de guardada.

CA3: Cuando se cumple la condición (puerta abierta + ubicación vacía), el mensaje se envía automáticamente a los números configurados.

HU-002: Como adulto mayor, quiero un botón de pánico en mi app móvil para alertar a la central y a mis contactos en caso de una emergencia médica.

Criterios de Aceptación:

CA1: El botón es visible y fácil de accionar en la aplicación.

CA2: Al presionarlo, la central recibe la señal de alarma en menos de 2 segundos.

CA3: El sistema notifica automáticamente a la lista de contactos de emergencia designada.

HU-003: Como operador de la central, quiero ver en un mapa todas las ubicaciones de un sector de la ciudad que han perdido comunicación para priorizar su revisión.

Criterios de Aceptación:

CA1: Al seleccionar un sector en la interfaz, el sistema carga el mapa.

CA2: Las ubicaciones con pérdida de contacto se muestran destacadas (ej., color rojo) en el mapa.

CA3: Toda la información se visualiza en menos de 2 segundos desde la selección.

HU-004: Como administrador, quiero agregar la configuración para un nuevo país (moneda, impuestos, normas legales) para expandir nuestros servicios.

Criterios de Aceptación:

CA1: La tarea se completa con un esfuerzo no mayor a 40 horas/hombre.

CA2: El nuevo país aparece como opción para los clientes durante el registro.

CA3: Los cálculos de precios e impuestos se aplican correctamente para los clientes del nuevo país.

HU-005: Como usuario, quiero generar un reporte PDF de todos los eventos de monitoreo de mi oficina de la última semana.

Criterios de Aceptación:

CA1: Puedo seleccionar la ubicación "Oficina" y el rango de fechas de los últimos 7 días.

CA2: Al solicitar el reporte, este se genera y descarga en menos de 3 segundos.

CA3: El reporte incluye todos los eventos (aperturas, mediciones ambientales, etc.) del período.

HU-006: Como hijo de un adulto mayor, quiero recibir una notificación en mi celular si los signos vitales de mi padre superan un umbral peligroso.

Criterios de Aceptación:

CA1: Puedo configurar el umbral para cada signo vital (ej., frecuencia cardíaca > 120).

CA2: Cuando el sensor reporta un valor que supera el umbral, el sistema procesa la señal en <2s.

CA3: Recibo una notificación push en mi teléfono inmediatamente después del procesamiento.

HU-007: Como operador, necesito que el sistema me alerte visual y sonoramente cuando una ubicación pierde contacto con la central.

Criterios de Aceptación:

CA1: La alerta aparece en mi pantalla y en el mapa en menos de 1 segundo desde la pérdida de señal.

CA2: La alerta identifica claramente la ubicación y el cliente afectado.

CA3: El sistema registra la alerta y mi posterior acción en el log de auditoría.

HU-008: Como usuario, quiero acceder a la app web para ver el estado actual de todas mis ubicaciones monitoreadas.

Criterios de Aceptación:

CA1: Me autentico en el sistema en menos de 3 segundos.

CA2: Tras el login, el dashboard principal con el estado de todas mis ubicaciones se carga en menos de 2 segundos.

CA3: El estado (seguro, alarma, sin comunicación) se muestra claramente para cada ubicación.

HU-009: Como arquitecto, necesito que el sistema pueda manejar un pico de 50,000 señales por minuto sin degradar el tiempo de respuesta para otros usuarios.

Criterios de Aceptación:

CA1: En una prueba de carga con 50k señales/min, el 99% de las señales se procesan en ≤ 2s.

CA2: Durante la prueba, el tiempo de respuesta para la app web y de operadores se mantiene dentro de los límites definidos (≤3s, ≤2s).

CA3: El sistema no cae durante la prueba de estrés.

HU-010: Como analista de datos, quiero que el sistema ejecute automáticamente el modelo predictivo de riesgo para identificar ubicaciones con alta probabilidad de incidente.

Criterios de Aceptación:

CA1: El modelo se ejecuta automáticamente según una programación definida (ej., cada hora).

CA2: La ejecución del modelo sobre los eventos recientes tarda menos de 4 segundos.

CA3: Los resultados (ubicaciones en riesgo) se presentan en una lista priorizada solo para operadores autorizados.