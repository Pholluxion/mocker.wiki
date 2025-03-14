# MOCKER WEB

MOCKER WEB es una plataforma diseñada para que desarrolladores, ingenieros y equipos de investigación puedan configurar, gestionar y monitorear simulaciones de sensores a través de una interfaz intuitiva. La herramienta optimiza la validación y prueba en proyectos IoT, facilitando la innovación y maximizando la eficiencia en el desarrollo.

## Guía de Uso

Esta sección detalla las instrucciones básicas para utilizar MOCKER WEB.

### Vista de Esquemas

1. **Acceder a la Vista de Esquemas**  
   Dirígete a la sección **Esquemas**. Si no se ha cargado ningún esquema, la tabla mostrará el mensaje _“No hay esquemas...”_.

   <div align="center">
     <img src="https://drive.google.com/uc?export=view&id=19Rib7WSOoVBenNqUjIvvcT9n_UO9brI4" alt="Vista Esquemas (main)" style="max-width: 100%; display: block; margin: 1rem auto;">
   </div>

2. **Subir un Esquema**  
   Sigue estos pasos:
   1. Presiona el botón **Subir esquema**.
   2. Selecciona el archivo `.yaml` que define la simulación.
   3. Haz clic en **Abrir** para cargar el archivo.

   <div align="center">
     <img src="https://drive.google.com/uc?export=view&id=1E4miklD9tOcwWhv31S9ar3Y5lwok06rW" alt="Subir Esquema" style="max-width: 100%; display: block; margin: 1rem auto;">
   </div>

3. **Visualizar el Nuevo Esquema**  
   Una vez confirmada la carga, la aplicación notificará que el esquema se ha cargado correctamente y se mostrará en la tabla junto con su ID y Nombre.

   <div align="center">
     <img src="https://drive.google.com/uc?export=view&id=1s-N-AEc3HSkrwoTOSjjob4AiQazbtXxU" alt="Carga del Esquema" style="max-width: 100%; display: block; margin: 1rem auto;">
   </div>

  **Acciones Disponibles**  

   <div align="center">

   | **Acción**             | **Descripción**                                                                                          | **Imagen**                                                                                                                                              |
   | ---------------------- | -------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
   | **Subir Template**     | Permite subir un archivo **.txt** que define cómo se presentarán los logs de la simulación.                | ![Botón Template](https://drive.google.com/uc?export=view&id=1sDy0tXVMMskgNFR9Rq0XHV1IcbJDXtEI)                                                        |
   | **Iniciar Simulación** | Inicia la simulación. Una vez activada, este botón se reemplaza por **Pausar**.                           | ![Botón Play](https://drive.google.com/uc?export=view&id=103Rz_slkfCWtW8jwBMFRhsch2PzZSky4)                                                           |
   | **Eliminar Esquema**   | Elimina el esquema de la lista.                                                                          | ![Botón Eliminar](https://drive.google.com/uc?export=view&id=1huo6nD3r9hUt2ITen_zKlfb9yrfmc-pL)                                                        |

   </div>

4. Tras iniciar la simulación, podrás navegar a las vistas de **Simulaciones** (Gestión y Monitoreo) para supervisar el proceso.


### Vista de Simulaciones

En esta vista se listan todas las simulaciones derivadas de los esquemas cargados. Cada simulación muestra:

- **ID y Nombre:**  
  Datos de identificación que facilitan la correlación con el esquema original.
- **Estado:**  
  Indicador del estado actual de la simulación: "En Ejecución" o "Suspendido".


<!-- Imagen adicional debajo de la Vista de Simulaciones -->
<div align="center" style="margin-top: 1rem;">
  <img src="https://drive.google.com/uc?export=view&id=1E5gM6Qr9F6bm61Zharcbay1lMPXXN_98" alt="Vista de Simulaciones - Adicional" style="max-width: 100%; display: block; margin: 1rem auto;">
</div>


  **Acciones Disponibles**  

<div align="center">

| **Acción**                | **Descripción**                                                                                              | **Imagen**                                                                                                                                                    |
| ------------------------- | ------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Iniciar Simulación**    | Botón para comenzar la simulación (al iniciar, se muestra el botón **Pausar** en la misma ubicación).          | ![Botón Play](https://drive.google.com/uc?export=view&id=103Rz_slkfCWtW8jwBMFRhsch2PzZSky4)                                                                     |
| **Pausar Simulación**     | Permite suspender temporalmente la simulación.                                                               | ![Botón Pausa](https://drive.google.com/uc?export=view&id=1Afm4mckRS16deLI4qa0Gd6vg6oGL0-O_)                                                                    |
| **Eliminar Simulación**   | Opción para eliminar la simulación de la lista.                                                              | ![Botón Eliminar](https://drive.google.com/uc?export=view&id=1huo6nD3r9hUt2ITen_zKlfb9yrfmc-pL)                                                                    |

</div>

5. Además, al hacer clic en el ID, nombre o estado (cualquier parte de la fila excepto las acciones) se accederá a la vista de logs detallados de la simulación.


### Vista de Logs

La vista de Logs proporciona acceso en tiempo real a los registros de la simulación para un análisis detallado del comportamiento del sistema. Desde esta vista también es posible pausar, iniciar o eliminar la simulación.

<div align="center">
  <img src="https://drive.google.com/uc?export=view&id=1cuSyTF8AamJfYV5OoiRRR77z5_a8CVMd" alt="Logs" style="max-width: 100%; display: block; margin: 1rem auto;">
</div>
