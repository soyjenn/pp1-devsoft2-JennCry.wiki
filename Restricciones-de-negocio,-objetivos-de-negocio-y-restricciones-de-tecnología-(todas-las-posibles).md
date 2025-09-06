**Restricciones de negocio**

|Descripcion de la restricción|Usuario que expresa esta restricción|Justificación para esta restricción|Cómo considera que pueda afectar la arquitectura del sistema esta restricción|
|-|-|-|-|
|El diseño de la arquitectura debe completarse en 4 meses|Jefe de Proyecto|Un nuevo competidor ingresará al mercado, por lo que se requiere una respuesta rápida para no perder ventaja competitiva.|La arquitectura no debe ser muy complicada ni usar tecnologías raras o difíciles. Debe enfocarse en un diseño claro, práctico y que se pueda ajustar rápido.|
|El producto debe estar en operación en 12 meses|Jefe de Proyecto|Es el tiempo máximo disponible para desarrollar, probar y desplegar la solución completa.|Impulsa la necesidad de una arquitectura que facilite el desarrollo paralelo, Se favorecerán tecnologías y patrones conocidos por el equipo para reducir la curva de aprendizaje.|
|Se cuenta con presupuesto para un equipo de desarrollo de 4 personas|Director Financiero / PMO|Limitación presupuestaria para la fase de desarrollo inicial.|La arquitectura debe ser lo suficientemente simple para ser entendida, mantenida.

**Objetivos de negocio**
|Descripción de restricción|Usuario que expresa esta restricción|Justificación para esta restricción|Cómo considera que pueda afectar la arquitectura del sistema esta restricción|
|-|-|-|-|
|Aumentar la base de clientes de 2,500 a 30,000 en 12 meses|Alta Gerencia / Área Comercial|Crecimiento masivo para alcanzar el liderazgo en el mercado nacional. La métrica es el número total de clientes activos.|La arquitectura debe ser escalable  para soportar una carga de señales, usuarios y datos diez veces mayor sin necesidad de rediseñar el sistema.|
|Expandir la operación a 10 países en 3 años|Alta Gerencia / Área de Expansión|Estrategia de crecimiento regional e internacional. La métrica es el número de países con operación activa.|La arquitectura debe ser configurable y localizable. Debe facilitar la adición de nuevos países con sus monedas, impuestos y normas legales sin impactar el núcleo del sistema.|
|Ofrecer servicios diferenciadores con tecnología de punta|Alta Gerencia / Área de Innovación|Diferenciarse de la competencia y agregar valor para justificar el precio del servicio.|La arquitectura debe ser extensible, permitiendo integrar motores de analítica y ML sin desestabilizar los servicios.|
|Garantizar un servicio confiable y de alta disponibilidad (99.95%)|Área de Operaciones / Compromiso con el Cliente|Es un requisito fundamental para un servicio de monitoreo y alarmas|La arquitectura debe ser tolerante a fallos para cumplir con el SLA de disponibilidad.|

**Restricciones de tecnologia**
|Descripción de restricción|Usuario que expresa esta restricción|Justificación para esta restricción|Cómo considera que pueda afectar la arquitectura del sistema esta restricción|
|-|-|-|-|
|El sistema debe estar basado en Python|CTO / Líder Técnico|Decisión de la empresa. Se toma según la experiencia que tiene y lo que quiere lograr a futuro.|Define la tecnología base para el backend. La arquitectura debe elegir frameworks, librerías y patrones de diseño.|
|La herramienta de desarrollo a utilizar será Visual Studio Code|Líder de Desarrollo|Estándar definido sirve para unificar el entorno de trabajo y mejorar la productividad usando las mismas configuraciones y herramientas.|Afecta a la arquitectura, pero influye en la productividad del equipo. Se pueden elegir tecnologías que tengan buen soporte en VSCode.|
|La base de datos a utilizar deberá ser PostgreSQ|LArquitecto de Software / DBA|Decisión estratégica. PostgreSQL es una base de datos SQL robusta, que se alinean con las necesidades del sistema.|La arquitectura debe diseñar un esquema de base de datos eficiente y aprovechar las características de PostgreSQL.|