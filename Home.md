# Bienvenido a la documentación oficial del **Simulador de Sensores Smart Campus UIS**

Una solución diseñada para facilitar la generación, emulación y transmisión de datos sintéticos desde sensores virtuales, ideal para pruebas, validación de sistemas IoT y desarrollo de aplicaciones basadas en eventos.

Este software nace con el objetivo de replicar de manera flexible y precisa el comportamiento de sensores reales dentro de entornos controlados, permitiendo a desarrolladores, investigadores y equipos técnicos simular escenarios complejos sin necesidad de desplegar hardware físico. A través de archivos YAML altamente configurables, es posible definir con exactitud las características de cada simulación, incluyendo:

✅ **Protocolos de comunicación** como MQTT y AMQP, para enviar datos simulados a servidores, aplicaciones o plataformas de monitoreo.  
✅ **Estrategias de muestreo** para controlar la frecuencia, los ciclos y los patrones temporales de generación de datos.  
✅ **Generadores de datos personalizados** que permiten modelar distintos tipos de información, desde valores numéricos hasta fechas, textos y estados booleanos.  

---

## ¿Para qué sirve este simulador?

- **Pruebas de integración**: Simula sensores antes de instalar dispositivos físicos para verificar la comunicación, procesamiento y almacenamiento de datos en sistemas productivos.
- **Desarrollo ágil**: Facilita a los equipos de software la validación de funcionalidades dependientes de entradas sensorizadas sin demoras por disponibilidad de hardware.
- **Investigación y docencia**: Permite a investigadores y estudiantes modelar comportamientos complejos de redes de sensores y evaluar resultados de manera controlada.
- **Escenarios extremos**: Genera patrones anormales o de alta carga para validar la tolerancia y respuesta de sistemas ante situaciones críticas.

---

## ¿Cómo funciona?

El simulador se basa en una configuración YAML que describe detalladamente cada componente de la simulación:

| Componente  | Descripción |
|-------------|------------|
| **name** | Identifica la simulación de manera única. |
| **protocols** | Define cómo se envían los datos generados, especificando el tipo de protocolo y sus parámetros. |
| **sampler** | Controla la temporalidad del flujo de datos mediante estrategias y pasos configurables. |
| **generators** | Generan los valores de cada dato simulado, pudiendo ser números aleatorios, fechas, textos, secuencias o estados booleanos. |

---

