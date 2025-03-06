<html>
<body>
<!--StartFragment--><html><head></head><body>
<hr>
<h1>🚀 Introducción al Software de Simulación de Sensores</h1>
<p>Bienvenido a la documentación oficial del <strong>Simulador de Sensores Smart Campus UIS</strong>, una solución diseñada para facilitar la generación, emulación y transmisión de datos sintéticos desde sensores virtuales, ideal para pruebas, validación de sistemas IoT y desarrollo de aplicaciones basadas en eventos.</p>
<p>Este software nace con el objetivo de replicar de manera flexible y precisa el comportamiento de sensores reales dentro de entornos controlados, permitiendo a desarrolladores, investigadores y equipos técnicos simular escenarios complejos sin necesidad de desplegar hardware físico. A través de archivos YAML altamente configurables, es posible definir con exactitud las características de cada simulación, incluyendo:</p>
<p>✅ <strong>Protocolos de comunicación</strong> como MQTT y AMQP, para enviar datos simulados a servidores, aplicaciones o plataformas de monitoreo.<br>
✅ <strong>Estrategias de muestreo</strong> para controlar la frecuencia, los ciclos y los patrones temporales de generación de datos.<br>
✅ <strong>Generadores de datos personalizados</strong> que permiten modelar distintos tipos de información, desde valores numéricos hasta fechas, textos y estados booleanos.</p>
<hr>
<h2>🎯 ¿Para qué sirve este simulador?</h2>
<ul>
<li><strong>Pruebas de integración</strong>: Simula sensores antes de instalar dispositivos físicos para verificar la comunicación, procesamiento y almacenamiento de datos en sistemas productivos.</li>
<li><strong>Desarrollo ágil</strong>: Facilita a los equipos de software la validación de funcionalidades dependientes de entradas sensorizadas sin demoras por disponibilidad de hardware.</li>
<li><strong>Investigación y docencia</strong>: Permite a investigadores y estudiantes modelar comportamientos complejos de redes de sensores y evaluar resultados de manera controlada.</li>
<li><strong>Escenarios extremos</strong>: Genera patrones anormales o de alta carga para validar la tolerancia y respuesta de sistemas ante situaciones críticas.</li>
</ul>
<hr>
<h2>🔍 ¿Cómo funciona?</h2>
<p>El simulador se basa en una configuración YAML que describe detalladamente cada componente de la simulación:</p>

Componente | Descripción
-- | --
name | Identifica la simulación de manera única.
protocols | Define cómo se envían los datos generados, especificando el tipo de protocolo y sus parámetros.
sampler | Controla la temporalidad del flujo de datos mediante estrategias y pasos configurables.
generators | Generan los valores de cada dato simulado, pudiendo ser números aleatorios, fechas, textos, secuencias o estados booleanos.


<hr>
<p>Con este software, obtendrás una plataforma potente y configurable que reduce los tiempos de desarrollo, mejora la calidad del software y permite validar sistemas IoT desde sus etapas iniciales hasta ambientes de producción.</p>
<hr>
</body></html><!--EndFragment-->
</body>
</html>