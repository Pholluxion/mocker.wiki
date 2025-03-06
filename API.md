<html>
<body>
<!--StartFragment--><html><head></head><body>
<hr>
<h1>📄 Documentación de la API - <strong>Mocker</strong></h1>

<hr>
<h2>📂 Endpoints</h2>
<h3>🎛️ Schemas (<code inline="">/api/v1/schema</code>)</h3>
<h4>Obtener lista de schemas</h4>
<ul>
<li><strong>GET</strong> <code inline="">/api/v1/schema</code></li>
<li><strong>Respuesta 200</strong>: Lista de schemas detallados.</li>
</ul>
<h4>Obtener lista corta de schemas</h4>
<ul>
<li><strong>GET</strong> <code inline="">/api/v1/schema/short</code></li>
<li><strong>Respuesta 200</strong>:
<pre><code class="language-json">[
    {
        "id": "67c9c972a0286832b837ad58",
        "name": "Test",
        "status": true
    }
]
</code></pre>
</li>
</ul>
<h4>Obtener lista corta de schemas en stream</h4>
<ul>
<li><strong>GET</strong> <code inline="">/api/v1/schema/short/stream?interval=&lt;integer&gt;</code></li>
<li><strong>Headers</strong>: <code inline="">Accept: text/event-stream</code></li>
</ul>
<h4>Obtener schema por ID</h4>
<ul>
<li><strong>GET</strong> <code inline="">/api/v1/schema/:id</code></li>
<li><strong>Path Param</strong>: <code inline="">id</code> (string, requerido)</li>
</ul>
<h4>Crear schema</h4>
<ul>
<li><strong>POST</strong> <code inline="">/api/v1/schema</code></li>
<li><strong>Body (JSON)</strong>:
<pre><code class="language-json">{
    "name": "Test",
    "protocols": [
        {
            "type": "mqtt",
            "host": "localhost",
            "port": 1883,
            "topic": "device-messages",
            "clientId": "mocker-client",
            "username": "user",
            "password": "password"
        }
    ],
    "sampler": {
        "type": "sequential",
        "steps": [
            {
                "type": "loop",
                "delay": 2500
            }
        ]
    },
    "generators": [
        {
            "type": "timestamp",
            "name": "TimestampGenerator"
        },
        {
            "type": "boolean",
            "name": "BooleanGenerator",
            "probability": 0.5
        },
        {
            "type": "random_integer",
            "name": "RandomInteger",
            "min": 25,
            "max": 30
        },
        {
            "type": "random_double",
            "name": "RandomDouble",
            "min": 50,
            "max": 70,
            "decimals": 2
        }
    ]
}
</code></pre>
</li>
</ul>
<h4>Actualizar template de schema</h4>
<ul>
<li><strong>PUT</strong> <code inline="">/api/v1/schema/template/:id</code></li>
<li><strong>Body</strong>: <pre><code class="language-txt">{
  "deviceUUID": "1",
  "timeStamp": "{{TimestampGenerator}}",
  "topic": "device-message",
  "alert": {{BooleanGenerator}},
  "status": "OK",
  "values": {
    "Temperature": {{RandomInteger}},
    "Pressure": {{RandomDouble}}
  }
}
</code></pre></li>
</ul>
<h4>Eliminar schema</h4>
<ul>
<li><strong>DELETE</strong> <code inline="">/api/v1/schema/:id</code></li>
</ul>
<hr>
<h3>🛠️ Simulations (<code inline="">/api/v1/simulation</code>)</h3>
<h4>Obtener todas las simulaciones</h4>
<ul>
<li><strong>GET</strong> <code inline="">/api/v1/simulation</code></li>
</ul>
<h4>Obtener estado de simulación</h4>
<ul>
<li><strong>GET</strong> <code inline="">/api/v1/simulation/state/:id</code></li>
</ul>
<h4>Iniciar simulación</h4>
<ul>
<li><strong>GET</strong> <code inline="">/api/v1/simulation/start/:id</code></li>
</ul>
<h4>Detener simulación</h4>
<ul>
<li><strong>GET</strong> <code inline="">/api/v1/simulation/stop/:id</code></li>
</ul>
<h4>Terminar simulación (kill)</h4>
<ul>
<li><strong>GET</strong> <code inline="">/api/v1/simulation/kill/:id</code></li>
</ul>
<h4>Logs de simulación en stream</h4>
<ul>
<li><strong>GET</strong> <code inline="">/api/v1/simulation/logs/:id?interval=&lt;integer&gt;</code></li>
<li><strong>Headers</strong>: <code inline="">Accept: text/event-stream</code></li>
</ul>
<h4>Stream de simulaciones</h4>
<ul>
<li><strong>GET</strong> <code inline="">/api/v1/simulation/stream?interval=&lt;integer&gt;</code></li>
<li><strong>Headers</strong>: <code inline="">Accept: text/event-stream</code></li>
</ul>
<hr>
<h2>⚠️ Códigos de respuesta comunes</h2>

Código | Descripción
-- | --
200 | OK
400 | Bad Request
500 | Internal Server Error


<hr>
<h2>🧰 Notas adicionales</h2>
<ul>
<li>Para los endpoints tipo stream, asegúrate de manejar correctamente los eventos SSE (Server-Sent Events).</li>
<li>Los valores <code inline="">&lt;string&gt;</code>, <code inline="">&lt;integer&gt;</code>, etc., deben ser reemplazados por datos reales según el contexto de uso.</li>
</ul>
<hr>

</body></html><!--EndFragment-->
</body>
</html>