# MOCKER WEB  

## 📌 Guía de Uso  

Esta sección detalla las instrucciones básicas para utilizar **MOCKER WEB**.  

---

## 🖥️ Vista de Esquemas  

### 1️⃣ Acceder a la Vista de Esquemas  
Dirígete a la sección **Esquemas**. Si no se ha cargado ningún esquema, la tabla mostrará el mensaje _“No hay esquemas...”_.  

![Vista Esquemas](https://drive.google.com/uc?export=view&id=1Rk0j7UJWl9XS4ZtJzCVAydXcI04d-zvr)  

---

### 2️⃣ Subir un Esquema  
Sigue estos pasos:  

1) **Presiona el botón** Subir esquema.  
2) **Selecciona el archivo** `.yaml` que define la simulación.  
3) **Haz clic en** Abrir para cargar el archivo.  

![Subir Esquema](https://drive.google.com/uc?export=view&id=1E4miklD9tOcwWhv31S9ar3Y5lwok06rW)  

---

### 3️⃣ Visualizar el Nuevo Esquema  
Una vez confirmada la carga, la aplicación notificará que el esquema se ha cargado correctamente y se mostrará en la tabla junto con su **ID y Nombre**.  

![Carga del Esquema](https://drive.google.com/uc?export=view&id=1ej3mhcIWUIMHsaTmBCGlWpyhGzTdp9gR)  

---

### ⚠️ **Recomendación: Subir un Template**  
Después de subir un esquema, se recomienda cargar un **template** (archivo `.txt`). Aunque esta acción es opcional, ayuda a definir cómo se presentarán los logs de la simulación, mejorando la claridad y organización de la información.  

Para hacerlo, simplemente presiona el botón **Subir Template** y selecciona el archivo correspondiente.  

---

## ✅ Acciones Disponibles  

| **Acción**             | **Descripción**                                                                  | **Imagen**  |
|------------------------|----------------------------------------------------------------------------------|------------|
| **Subir Template**     | Permite subir un archivo **.txt** que define cómo se presentarán los logs.      | ![Botón Template](https://drive.google.com/uc?export=view&id=1sDy0tXVMMskgNFR9Rq0XHV1IcbJDXtEI) |
| **Iniciar Simulación** | Inicia la simulación. Una vez activada, este botón se reemplaza por **Pausar**. | ![Botón Play](https://drive.google.com/uc?export=view&id=103Rz_slkfCWtW8jwBMFRhsch2PzZSky4) |
| **Eliminar Esquema**   | Elimina el esquema de la lista.                                                  | ![Botón Eliminar](https://drive.google.com/uc?export=view&id=1huo6nD3r9hUt2ITen_zKlfb9yrfmc-pL) |

---

### 4️⃣ Navegar a la Vista de Simulaciones  
Tras iniciar la simulación, podrás navegar a la sección **Simulaciones** para supervisar el proceso en tiempo real.  

---

## 📊 Vista de Simulaciones  

En esta vista se listan todas las simulaciones derivadas de los esquemas cargados. Cada simulación muestra:  

- **ID y Nombre:** Datos de identificación que facilitan la correlación con el esquema original.  
- **Estado:** Indicador del estado actual de la simulación: _“En Ejecución”_ o _“Suspendido”_.  

![Vista de Simulaciones](https://drive.google.com/uc?export=view&id=1E5gM6Qr9F6bm61Zharcbay1lMPXXN_98)  

---

## 🚀 Acciones Disponibles  

| **Acción**                | **Descripción**                                                           | **Imagen**  |
|--------------------------|---------------------------------------------------------------------------|------------|
| **Iniciar Simulación**   | Botón para comenzar la simulación (al iniciar, se muestra **Pausar**).  | ![Botón Play](https://drive.google.com/uc?export=view&id=103Rz_slkfCWtW8jwBMFRhsch2PzZSky4) |
| **Pausar Simulación**    | Permite suspender temporalmente la simulación.                         | ![Botón Pausa](https://drive.google.com/uc?export=view&id=1Afm4mckRS16deLI4qa0Gd6vg6oGL0-O_) |
| **Eliminar Simulación**  | Opción para eliminar la simulación de la lista.                        | ![Botón Eliminar](https://drive.google.com/uc?export=view&id=1huo6nD3r9hUt2ITen_zKlfb9yrfmc-pL) |

---

### 5️⃣ Acceder a los Logs  
Al hacer clic en el **ID, nombre o estado** (cualquier parte de la fila excepto las acciones), se abrirá la vista de logs detallados de la simulación.  

---

## 📜 Vista de Logs  

La vista de Logs proporciona acceso en tiempo real a los registros de la simulación para un análisis detallado del comportamiento del sistema. Desde esta vista también es posible pausar, iniciar o eliminar la simulación.  

![Logs](https://drive.google.com/uc?export=view&id=1CHKgVfiqgXJ5jvRNew3xQJR4CqOaDc69)  

---

## 📝 Notas Importantes  

⚠️ **Persistencia de Simulaciones:**  
Cuando subes un esquema y lo simulas, puedes dirigirte a la vista de **Simulaciones**, donde aparecerá la ejecución en curso. Sin embargo, si vuelves a la vista de **Esquemas** y eliminas el esquema, **este desaparecerá de la lista, pero la simulación continuará mostrándose en la vista de Simulaciones**.  

⚠️ **Relación entre Esquemas y Simulaciones:**  
Si eliminas una simulación desde la vista de **Simulaciones**, puedes volver a ejecutarla desde la vista de **Esquemas**, siempre que el esquema original no haya sido eliminado.  

⚠️ **Consejo de Gestión:**  
Si deseas mantener un control estricto sobre las simulaciones activas, asegúrate de eliminar tanto el **esquema** como su **simulación asociada** para evitar confusiones en el monitoreo del sistema.  

---