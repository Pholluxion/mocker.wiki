Este documento describe el DSL (Domain Specific Language) utilizado para crear simulaciones. El DSL está basado en YAML y permite definir protocolos, generadores de datos y muestreadores para simular diferentes escenarios.

## Estructura del Archivo YAML

El archivo YAML tiene la siguiente estructura básica:

```yaml
name: <Nombre de la simulación>

protocols:
  - type: <mqtt/amqp>
    ...configuración específica...

sampler:
  type: sequential
  steps:
    - type: <step/burst/delay/...>
      ...parámetros...

generators:
  - type: <timestamp/boolean/random_integer/...>
    name: <Nombre del generador>
    ...parámetros...

```

### 1. **Protocolos**

Los protocolos definen cómo se enviarán los datos generados. Actualmente, se soportan dos tipos de protocolos: MQTT y AMQP.

#### MQTT

| Parámetro  | Descripción                                      | Ejemplo        |
|------------|--------------------------------------------------|----------------|
| `type`     | Tipo de protocolo (`mqtt`).                     | `mqtt`         |
| `host`     | Dirección del servidor MQTT.                    | `localhost`    |
| `port`     | Puerto del servidor MQTT.                       | `1883`         |
| `topic`    | Tema MQTT al que se enviarán los mensajes.      | `device-messages` |
| `clientId` | Identificador del cliente MQTT.                 | `mocker-client-1` |
| `username` | Nombre de usuario para autenticación.           | `user`         |
| `password` | Contraseña para autenticación.                  | `password`     |

#### AMQP

| Parámetro    | Descripción                                      | Ejemplo              |
|--------------|--------------------------------------------------|----------------------|
| `type`       | Tipo de protocolo (`amqp`).                     | `amqp`               |
| `host`       | Dirección del servidor AMQP.                    | `localhost`          |
| `port`       | Puerto del servidor AMQP.                       | `5672`               |
| `username`   | Nombre de usuario para autenticación.           | `guest`              |
| `password`   | Contraseña para autenticación.                  | `guest`              |
| `exchange`   | Nombre del exchange AMQP.                       | `simulation_exchange` |
| `routingKey` | Clave de enrutamiento para los mensajes.        | `simulation.key`     |
| `exchangeType` | Tipo del exchange AMQP.              | `fanout, direct, topic, headers`     |

### 2. **Sampler (Muestreador)**

Este componente permite determinar el ritmo y la forma en que se generan las muestras, adaptándose a los requisitos específicos de cada escenario. Con este enfoque, el sistema puede controlar de manera precisa el intervalo de tiempo entre muestras de las simulaciones. 

#### Tipos de Pasos

| Tipo             | Parámetros                | Descripción                                                                 | Ejemplo                     |
|------------------|---------------------------|-----------------------------------------------------------------------------|-----------------------------|
| `step`           | `duration`, `interval`    | Define un paso con una duración y un intervalo.                             | `duration: 10000`, `interval: 1000` |
| `burst`          | `delay`, `size`           | Envía un grupo de mensajes en ráfaga.                                       | `delay: 100`, `size: 10`    |
| `delay`          | `delay`                   | Introduce un retardo antes de continuar.                                    | `delay: 500`                |
| `count`          | `delay`, `count`          | Envía un número específico de mensajes.                                     | `delay: 200`, `count: 20`   |
| `random`         | `min`, `max`              | Introduce un retardo aleatorio entre mensajes.                              | `min: 100`, `max: 1000`     |
| `loop`           | `delay`                   | Repite el paso anterior un número indefinido de veces.                      | `delay: 300`                |
| `pulse`          | `pulse`, `idle`           | Envía mensajes en pulsos.                                                   | `pulse: 5000`, `idle: 100`  |
| `traffic-spike`  | `normalDuration`, `normalInterval`, `spikeDuration`, `spikeInterval` | Simula un pico de tráfico.                                               | `normalDuration: 10000`, `normalInterval: 1000`, `spikeDuration: 5000`, `spikeInterval: 200`, |
| `window`         | `active`, `inactive`, `interval` | Define una ventana de actividad e inactividad.                          | `active: 1000`, `inactive: 5000`, `interval: 200` |

### 3. **Generadores**

Este componente es responsable de crear datos que imitan el comportamiento de sensores reales. Estos pueden generar valores booleanos, numéricos, cadenas de texto o seguir distribuciones estadísticas específica, permitiendo ajustar parámetros como media o probabilidad de ocurrencia.

#### Tipos de Generadores

| Tipo                       | Parámetros                          | Descripción                                                                 | Ejemplo                     |
|----------------------------|-------------------------------------|-----------------------------------------------------------------------------|-----------------------------|
| `timestamp`                | `name`                             | Genera una marca de tiempo.                                                 | `name: TimestampGenerator`  |
| `boolean`                  | `name`, `probability`              | Genera un valor booleano.                                                   | `name: BooleanGenerator`, `probability: 0.5` |
| `random_integer`           | `name`, `min`, `max`               | Genera un número entero aleatorio.                                          | `name: RandomInteger`, `min: 10`, `max: 100` |
| `random_double`            | `name`, `min`, `max`, `decimals`   | Genera un número decimal aleatorio.                                         | `name: RandomDouble`, `min: 10`, `max: 100`, `decimals: 3` |
| `continuous_exponential`   | `name`, `lambda`, `decimals`       | Genera valores de una distribución exponencial.                             | `name: ExponentialDistribution`, `lambda: 1`, `decimals: 2` |
| `continuous_log_normal`    | `name`, `mean`, `stddev`, `decimals` | Genera valores de una distribución log-normal.                             | `name: LogNormalDistribution`, `mean: 2`, `stddev: 0.5`, `decimals: 2` |
| `continuous_normal`        | `name`, `mean`, `stddev`, `decimals` | Genera valores de una distribución normal.                                 | `name: NormalDistribution`, `mean: 10`, `stddev: 2`, `decimals: 2` |
| `continuous_triangular`    | `name`, `min`, `max`, `mode`, `decimals` | Genera valores de una distribución triangular.                           | `name: TriangularDistribution`, `min: 10`, `max: 100`, `mode: 55`, `decimals: 3` |
| `continuous_uniform`       | `name`, `min`, `max`, `decimals`   | Genera valores de una distribución uniforme continua.                       | `name: UniformContinuousDistribution`, `min: 10`, `max: 100`, `decimals: 3` |
| `discrete_bernoulli`       | `name`, `probability`              | Genera valores de una distribución de Bernoulli.                            | `name: BernoulliDistribution`, `probability: 0.5` |
| `discrete_binomial`        | `name`, `trials`, `probability`    | Genera valores de una distribución binomial.                                | `name: BinomialDistribution`, `trials: 3`, `probability: 0.5` |
| `discrete_geometric`       | `name`, `probability`              | Genera valores de una distribución geométrica.                              | `name: GeometricDistribution`, `probability: 0.5` |
| `discrete_poisson`         | `name`, `lambda`                   | Genera valores de una distribución de Poisson.                              | `name: PoissonDistribution`, `lambda: 1` |
| `discrete_uniform`         | `name`, `min`, `max`               | Genera valores de una distribución uniforme discreta.                       | `name: UniformDiscreteDistribution`, `min: 10`, `max: 100` |
| `string`                   | `name`, `sampling`, `values`, `weights` | Genera cadenas de texto.                                               | `name: StringWeightedGenerator`, `sampling: weighted`, `values: ["test-1", "test-2", "test-3"]`, `weights: [0.5, 0.3, 0.2]` |

---


## **Protocolo MQTT (Message Queuing Telemetry Transport)**

### **Configuración YAML**:
```yaml
protocols:
  - type: mqtt
    host: mqtt.example.com  # Dirección del servidor MQTT
    port: 1883              # Puerto del servidor MQTT
    topic: iot/sensors      # Tema MQTT
    clientId: sensor-client # Identificador del cliente
    username: user          # Nombre de usuario
    password: password      # Contraseña
```

### **Parámetros Clave**:
- **host**: Dirección del servidor MQTT.
- **port**: Puerto del servidor (por defecto: 1883).
- **topic**: Tema al que se publican o suscriben los mensajes.
- **clientId**: Identificador único del cliente.
- **username** y **password**: Credenciales de autenticación.

---

## **Protocolo AMQP (Advanced Message Queuing Protocol)**

### **Configuración YAML**:
```yaml
protocols:
  - type: amqp
    host: amqp.example.com  # Dirección del servidor AMQP
    port: 5672              # Puerto del servidor AMQP
    username: guest         # Nombre de usuario
    password: guest         # Contraseña
    exchange: orders        # Nombre del intercambio
    routingKey: order.created # Clave de enrutamiento
```

### **Parámetros Clave**:
- **host**: Dirección del servidor AMQP.
- **port**: Puerto del servidor (por defecto: 5672).
- **username** y **password**: Credenciales de autenticación.
- **exchange**: Nombre del intercambio
- **routingKey**: Clave de enrutamiento para los mensajes.
- **exchangeType**: Tipo del intercambio (direct, fanout, topic, headers).
---


## **Casos de Uso para Muestreadores (Samplers)**

### 1. **`step`**
   - **Descripción**: Define un paso con una duración y un intervalo entre envíos.
   - **Caso de Uso**: Simular el envío de datos de sensores IoT en intervalos regulares.
     - **Ejemplo**: Un sensor de temperatura que envía datos cada 5 segundos durante 1 minuto.
     ```yaml
     - type: step
       duration: 60000
       interval: 5000
     ```

### 2. **`burst`**
   - **Descripción**: Envía un grupo de mensajes en ráfaga con un retardo entre ráfagas.
   - **Caso de Uso**: Simular un evento en el que múltiples dispositivos envían datos simultáneamente.
     - **Ejemplo**: Un sistema de alarmas que envía 10 alertas en ráfaga cada 100 ms.
     ```yaml
     - type: burst
       delay: 100
       size: 10
     ```

### 3. **`delay`**
   - **Descripción**: Introduce un retardo antes de continuar con el siguiente paso.
   - **Caso de Uso**: Simular una pausa en el envío de datos.
     - **Ejemplo**: Un sistema que espera 5 segundos antes de reiniciar el envío de datos.
     ```yaml
     - type: delay
       delay: 5000
     ```

### 4. **`count`**
   - **Descripción**: Envía un número específico de mensajes con un retardo entre ellos.
   - **Caso de Uso**: Simular un número limitado de eventos, como notificaciones.
     - **Ejemplo**: Un sistema que envía 20 notificaciones con un retardo de 200 ms entre cada una.
     ```yaml
     - type: count
       delay: 200
       count: 20
     ```

### 5. **`random`**
   - **Descripción**: Introduce un retardo aleatorio entre mensajes.
   - **Caso de Uso**: Simular un comportamiento impredecible, como el envío de datos desde dispositivos móviles.
     - **Ejemplo**: Un sistema que envía datos con un retardo aleatorio entre 100 ms y 1000 ms.
     ```yaml
     - type: random
       min: 100
       max: 1000
     ```

### 6. **`loop`**
   - **Descripción**: Repite el paso anterior un número indefinido de veces.
   - **Caso de Uso**: Simular un proceso continuo, como el monitoreo constante de un sistema.
     - **Ejemplo**: Un sistema que envía datos cada 300 ms en un bucle infinito.
     ```yaml
     - type: loop
       delay: 300
     ```

### 7. **`pulse`**
   - **Descripción**: Envía mensajes en pulsos con un tiempo de inactividad entre ellos.
   - **Caso de Uso**: Simular un sistema que envía datos en intervalos cortos seguidos de periodos de inactividad.
     - **Ejemplo**: Un sistema que envía datos cada 5 segundos durante 100 ms y luego permanece inactivo.
     ```yaml
     - type: pulse
       pulse: 5000
       idle: 100
     ```

### 8. **`traffic-spike`**
   - **Descripción**: Simula un pico de tráfico con un tráfico normal y un tráfico intenso durante un tiempo específico.
   - **Caso de Uso**: Simular un evento en el que el tráfico aumenta drásticamente, como una venta flash en un e-commerce.
     - **Ejemplo**: Un sistema que normalmente envía datos cada 10 segundos, pero durante 30 segundos envía datos cada 100 ms.
     ```yaml
     - type: traffic-spike
       normalDuration: 5000
       normalInterval: 1000
       spikeDuration: 1000
       spikeInterval: 100
     ```

### 9. **`window`**
   - **Descripción**: Define una ventana de actividad e inactividad.
   - **Caso de Uso**: Simular un sistema que opera en ciclos de actividad e inactividad.
     - **Ejemplo**: Un sistema que está activo durante 1 segundo, inactivo durante 5 segundos, y repite este ciclo.
     ```yaml
     - type: window
       active: 1000
       inactive: 5000
       interval: 200
     ```

---

## **Casos de Uso para Generadores (Generators)**

### 1. **`timestamp`**
   - **Descripción**: Genera una marca de tiempo.
   - **Caso de Uso**: Simular el registro de eventos con marcas de tiempo.
     - **Ejemplo**: Un sistema de logs que registra eventos con la hora exacta.
     ```yaml
     - type: timestamp
       name: TimestampGenerator
       format: "yyyy-MM-dd HH:mm:ss"
     ```
---

Formato| Ejemplo formateado 
-- | -- |
ISO_DATE | 2025-04-24+00:00 
ISO_DATE_TIME | 2025-04-24T15:00:00.123 
ISO_LOCAL_DATE | 2025-04-24 
ISO_LOCAL_DATE_TIME | 2025-04-24T15:00:00.123 
ISO_OFFSET_DATE | 2025-04-24+02:00 
ISO_OFFSET_DATE_TIME | 2025-04-24T15:00:00.123+02:00 
ISO_TIME | 15:00:00.123+00:00 
ISO_LOCAL_TIME | 15:00:00.123 
ISO_ZONED_DATE_TIME | 2025-04-24T15:00:00.123+02:00[Europe/Paris] 
ISO_INSTANT | 2025-04-24T13:00:00Z 
ISO_ORDINAL_DATE | 2025-114 (día 114 del año 2025) 
ISO_WEEK_DATE | 2025-W17-4 (semana 17, jueves) 
ISO_OFFSET_TIME | 15:00:00.123+02:00 
BASIC_ISO_DATE | 20250424 
RFC_1123_DATE_TIME | Thu, 24 Apr 2025 15:00:00 GMT 


---

### 2. **`boolean`**
   - **Descripción**: Genera un valor booleano con una probabilidad específica.
   - **Caso de Uso**: Simular un sistema de alertas que se activa o desactiva.
     - **Ejemplo**: Un sistema que genera una alerta con un 50% de probabilidad.
     ```yaml
     - type: boolean
       name: BooleanGenerator
       probability: 0.5
     ```

### 3. **`random_integer`**
   - **Descripción**: Genera un número entero aleatorio dentro de un rango.
   - **Caso de Uso**: Simular datos de sensores que miden valores discretos.
     - **Ejemplo**: Un sensor que mide la cantidad de personas en una habitación (entre 10 y 100).
     ```yaml
     - type: random_integer
       name: RandomInteger
       min: 10
       max: 100
     ```

### 4. **`random_double`**
   - **Descripción**: Genera un número decimal aleatorio dentro de un rango.
   - **Caso de Uso**: Simular datos de sensores que miden valores continuos.
     - **Ejemplo**: Un sensor de temperatura que mide valores entre 20.0 y 30.0 grados.
     ```yaml
     - type: random_double
       name: RandomDouble
       min: 20.0
       max: 30.0
       decimals: 2
     ```

### 5. **`continuous_exponential`**
   - **Descripción**: Genera valores de una distribución exponencial.
   - **Caso de Uso**: Simular tiempos entre eventos en un sistema de colas.
     - **Ejemplo**: Simular el tiempo entre llegadas de clientes a un servidor.
     ```yaml
     - type: continuous_exponential
       name: ExponentialDistribution
       lambda: 1
       decimals: 2
     ```

### 6. **`continuous_log_normal`**
   - **Descripción**: Genera valores de una distribución log-normal.
   - **Caso de Uso**: Simular datos con una distribución sesgada, como ingresos o tamaños de archivos.
     - **Ejemplo**: Simular el tamaño de archivos subidos a un servidor.
     ```yaml
     - type: continuous_log_normal
       name: LogNormalDistribution
       mean: 2
       stddev: 0.5
       decimals: 2
     ```

### 7. **`continuous_normal`**
   - **Descripción**: Genera valores de una distribución normal.
   - **Caso de Uso**: Simular datos con una distribución simétrica, como errores de medición.
     - **Ejemplo**: Simular errores en mediciones de sensores.
     ```yaml
     - type: continuous_normal
       name: NormalDistribution
       mean: 10
       stddev: 2
       decimals: 2
     ```

### 8. **`continuous_triangular`**
   - **Descripción**: Genera valores de una distribución triangular.
   - **Caso de Uso**: Simular datos con un valor más probable (moda) dentro de un rango.
     - **Ejemplo**: Simular tiempos de respuesta en un sistema con un valor más probable.
     ```yaml
     - type: continuous_triangular
       name: TriangularDistribution
       min: 10
       max: 100
       mode: 55
       decimals: 3
     ```

### 9. **`continuous_uniform`**
   - **Descripción**: Genera valores de una distribución uniforme continua.
   - **Caso de Uso**: Simular datos con igual probabilidad dentro de un rango.
     - **Ejemplo**: Simular la selección aleatoria de un valor entre 10 y 100.
     ```yaml
     - type: continuous_uniform
       name: UniformContinuousDistribution
       min: 10
       max: 100
       decimals: 3
     ```

### 10. **`discrete_bernoulli`**
   - **Descripción**: Genera valores de una distribución de Bernoulli (éxito/fracaso).
   - **Caso de Uso**: Simular eventos binarios, como fallos en un sistema.
     - **Ejemplo**: Simular un sistema que falla con un 50% de probabilidad.
     ```yaml
     - type: discrete_bernoulli
       name: BernoulliDistribution
       probability: 0.5
     ```

### 11. **`discrete_binomial`**
   - **Descripción**: Genera valores de una distribución binomial.
   - **Caso de Uso**: Simular el número de éxitos en un número fijo de intentos.
     - **Ejemplo**: Simular el número de respuestas correctas en un examen de 3 preguntas.
     ```yaml
     - type: discrete_binomial
       name: BinomialDistribution
       trials: 3
       probability: 0.5
     ```

### 12. **`discrete_geometric`**
   - **Descripción**: Genera valores de una distribución geométrica.
   - **Caso de Uso**: Simular el número de intentos hasta el primer éxito.
     - **Ejemplo**: Simular el número de intentos hasta que un dispositivo se conecte correctamente.
     ```yaml
     - type: discrete_geometric
       name: GeometricDistribution
       probability: 0.5
     ```

### 13. **`discrete_poisson`**
   - **Descripción**: Genera valores de una distribución de Poisson.
   - **Caso de Uso**: Simular el número de eventos en un intervalo de tiempo.
     - **Ejemplo**: Simular el número de mensajes recibidos en un servidor en un minuto.
     ```yaml
     - type: discrete_poisson
       name: PoissonDistribution
       lambda: 1
     ```

### 14. **`discrete_uniform`**
   - **Descripción**: Genera valores de una distribución uniforme discreta.
   - **Caso de Uso**: Simular la selección aleatoria de un valor entero dentro de un rango.
     - **Ejemplo**: Simular la selección de un número entre 10 y 100.
     ```yaml
     - type: discrete_uniform
       name: UniformDiscreteDistribution
       min: 10
       max: 100
     ```

### 15. **`string` (weighted o random)**
   - **Descripción**: Genera cadenas de texto con muestreo ponderado o aleatorio.
   - **Caso de Uso**: Simular la selección de categorías o etiquetas.
     - **Ejemplo**: Simular la selección de un tipo de evento (test-1, test-2, test-3) con probabilidades ponderadas.
     ```yaml
     - type: string
       name: StringWeightedGenerator
       sampling: weighted
       values:
         - test-1
         - test-2
         - test-3
       weights:
         - 0.5
         - 0.3
         - 0.2
     ```


### 16. **`double_list  `**
**Descripción:** Genera valores numéricos decimales a partir de una lista predefinida. Puede recorrer los valores en orden secuencial o de forma aleatoria.

**Caso de Uso:** Simular una ruta GPS donde la longitud cambia gradualmente en una secuencia fija.

**Ejemplo:** Un generador que simula una serie de posiciones longitudinales:

```yaml
- type: double_list
  name: Longitude
  sampling: sequential
  values:
    - 30.0
    - 30.1
    - 30.2
    - 30.3
    - 30.4
    - 30.5
    - 30.6
    - 30.7
    - 30.8
    - 30.9
    - 30.10
```

