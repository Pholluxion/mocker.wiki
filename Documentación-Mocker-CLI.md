## Introducción
Mocker CLI es una herramienta de línea de comandos diseñada para la gestión de simulaciones y esquemas. Permite administrar simulaciones y definir esquemas de datos de manera sencilla y eficiente.

## Definir Variables de Entorno: `MOCKER_HOST` y `MOCKER_PORT`

## Windows

#### **CMD:**
```cmd
set MOCKER_HOST=localhost
set MOCKER_PORT=8090
```

#### **PowerShell:**
```powershell
$env:MOCKER_HOST="localhost"
$env:MOCKER_PORT="8090"
```

## Linux y macOS

```bash
export MOCKER_HOST=localhost
export MOCKER_PORT=8090
```



## Verificación
Para verificar la instalación de Mocker CLI, ejecute el siguiente comando:
```sh
$ mocker --version

output: 
 _____         _
|     |___ ___| |_ ___ ___
| | | | . |  _| '_| -_|  _|
|_|_|_|___|___|_,_|___|_| v0.12.0
```

## Uso
La herramienta proporciona las siguientes opciones y comandos:

```sh
Usage: mocker [-hV] [COMMAND]
Mocker CLI tool
  -h, --help      Show this help message and exit.
  -V, --version   Print version information and exit.
Commands:
  simulation, sim  Manage simulations.
  schema, s        Manage schemas.
```

### Opciones Globales
- `-h, --help` → Muestra la ayuda de la herramienta y finaliza la ejecución.
- `-V, --version` → Muestra la versión actual de Mocker CLI.

# Comandos

## `schema, s`
Administra los esquemas de datos utilizados en las simulaciones.

```sh
Usage: mocker schema [-hV] [COMMAND]
Manage schemas.
  -h, --help      Show this help message and exit.
  -V, --version   Print version information and exit.
Commands:
  create, c    Create a new schema.
  list, ls     List all schemas.
  delete, d    Delete a schema.
  template, t  Set the schema template.
```

#### `schema create`
Crea un nuevo esquema a partir de un archivo YAML.

```sh
Usage: mocker schema create [-hV] -f=<path>
Create a new schema.
  -f, --file=<path>   Path to the YAML file.
  -h, --help          Show this help message and exit.
  -V, --version       Print version information and exit.
```

Ejemplo de uso:
```sh
mocker schema create --file schema.yaml
```

#### `schema list`
Lista todos los esquemas disponibles.

```sh
Usage: mocker schema list [-hV]
List all schemas.
  -h, --help      Show this help message and exit.
  -V, --version   Print version information and exit.
```

Ejemplo de uso:
```sh
mocker schema list
```

#### `schema delete`
Elimina un esquema especificado por su ID.

```sh
Usage: mocker schema delete [-hV] -i=<id>
Delete a schema.
  -h, --help      Show this help message and exit.
  -i, --id=<id>   Schema ID.
  -V, --version   Print version information and exit.
```

Ejemplo de uso:
```sh
mocker schema delete --id <schemaId>
```

#### `schema template`
Establece una plantilla de esquema desde un archivo de texto.

```sh
Usage: mocker schema template [-hV] -f=<path> -i=<id>
Set the schema template.
  -f, --file=<path>   Path to the template file.
  -h, --help          Show this help message and exit.
  -i, --id=<id>       Schema ID.
  -V, --version       Print version information and exit.
```

Ejemplo de uso:
```sh
mocker schema template --file template.txt --id <schemaId>
```


## `simulation, sim`
Administra las simulaciones en la herramienta.

```sh
Usage: mocker simulation [-hV] [COMMAND]
Manage simulations.
  -h, --help      Show this help message and exit.
  -V, --version   Print version information and exit.
Commands:
  create, c   Create a new simulation.
  list, ls    List all simulations.
  start, run  Start a simulation.
  stop        Stop a simulation.
  kill, k     Kill a simulation.
```

#### `simulation create`
Crea una nueva simulación basada en un esquema existente.

```sh
Usage: mocker simulation create [-hV] -i=<id>
Create a new simulation.
  -h, --help      Show this help message and exit.
  -i, --id=<id>   Schema ID.
  -V, --version   Print version information and exit.
```

Ejemplo de uso:
```sh
mocker simulation create --id <schemaId>
```

#### `simulation list`
Lista todas las simulaciones disponibles.

```sh
Usage: mocker simulation list [-hV]
List all simulations.
  -h, --help      Show this help message and exit.
  -V, --version   Print version information and exit.
```

Ejemplo de uso:
```sh
mocker simulation list
```

#### `simulation start`
Inicia una simulación específica.

```sh
Usage: mocker simulation start [-hV] -i=<id>
Start a simulation.
  -h, --help      Show this help message and exit.
  -i, --id=<id>   Schema ID.
  -V, --version   Print version information and exit.
```

Ejemplo de uso:
```sh
mocker simulation start --id <schemaId>
```

#### `simulation stop`
Detiene una simulación en ejecución.

```sh
Usage: mocker simulation stop [-hV] -i=<id>
Stop a simulation.
  -h, --help      Show this help message and exit.
  -i, --id=<id>   Schema ID.
  -V, --version   Print version information and exit.
```

Ejemplo de uso:
```sh
mocker simulation stop --id <schemaId>
```

#### `simulation kill`
Finaliza inmediatamente una simulación en ejecución.

```sh
Usage: mocker simulation kill [-hV] -i=<id>
Kill a simulation.
  -h, --help      Show this help message and exit.
  -i, --id=<id>   Schema ID.
  -V, --version   Print version information and exit.
```

Ejemplo de uso:
```sh
mocker simulation kill --id <schemaId>
```



## Ejemplos de Uso

1. **Crear un schema**
   ```sh
   mocker schema create --file schema.yaml
   ```

2. **Definir una plantilla de esquema**
   ```sh
   mocker schema template --file template.txt --id <schemaId>
   ```

3. **Crear una simulación**
   ```sh
   mocker simulation create --id <schemaId>
   ```

4. **Listar todas las simulaciones**
   ```sh
   mocker simulation list
   ```

5. **Ejecutar una simulación**
   ```sh
   mocker simulation start --id <simulationId>
   ```

6. **Detetener una simulación**
   ```sh
   mocker simulation stop --id <simulationId>
   ```

7. **Eliminar una simulación**
   ```sh
   mocker simulation kill --id <simulationId>
   ```


