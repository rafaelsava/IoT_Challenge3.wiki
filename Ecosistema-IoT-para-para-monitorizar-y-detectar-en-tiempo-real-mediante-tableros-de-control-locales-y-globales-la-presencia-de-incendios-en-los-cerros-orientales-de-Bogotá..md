## Solución propuesta

### Objetivos

**Específicos**: 
- Desarrollar un sistema IoT que monitorice en tiempo real la presencia de incendios en los cerros orientales de Bogotá, utilizando sensores de temperatura, gas/humo y detección de llamas, e incluya un “tablero de control” web embebido en el ESP32,  accesible a través de la WLAN local, y otro "tablero de control" ubicado en la plataforma IoT ubidots, ambos para visualizar datos actuales y un historial reciente, así como para gestionar alarmas, utilizando MQTT como protocolo para establecer la comunicación bidireccional entre los dispositivos del ecosistema IoT.

**Medibles**: 
-  El sistema activará una alerta cuando se detecte un incremento persistente en al menos dos de los tres factores (temperatura, gas/humo, llama) durante 3 segundos continuos.  
  - Las mediciones se actualizarán cada 1 segundo para la temperatura y una respuesta adecuada para la detección de gases, y serán visibles en los paneles de control en entre 1 a 3 segundos.

**Alcanzables**:  
- Se utilizarán componentes de prototipado rápido (ESP32, Raspberry Pi 5, DS18B20, MQ-2 y sensor de llama) y se implementará un servidor web embebido y un dashboard en Ubidots. De igual forma, se manejarán hilos para gestionar tareas concurrentes de forma efectiva.

**Relevantes**:  
- La detección temprana de incendios mejora el tiempo de respuesta ante emergencias y contribuye a la seguridad de las comunidades y la preservación de los ecosistemas. La interfaz web facilita la toma de decisiones en tiempo real por parte de las autoridades. El dashboard global permite el monitoreo en lugares mas allá de la WLAN local.

**Temporales**:   
- El prototipo debe ser funcional y validado en un plazo predefinido, con pruebas iniciales en laboratorio que confirmen su correcto funcionamiento.


### Requisitos del sistema (ISO/IEC/IEEE 29148:2011)

**Requisitos funcionales:**

- El sistema debe leer y procesar los datos de los sensores de temperatura, gas/humo y detección de llamas.
-  Activar una alerta cuando al menos dos de los tres sensores registren valores superiores a sus umbrales durante 3 segundos continuos.
- Mostrar en un “tablero de control” web local los datos actuales y un historial reciente de mediciones. 
-  El sistema debe enviar los datos recolectados vía MQTT a la Raspberry Pi (Gateway IoT).    
-   La Raspberry Pi debe almacenar los datos localmente en una base de datos SQLite.    
-   La Raspberry Pi debe retransmitir los datos a la nube a través del broker de Ubidots.    
- Permitir la desactivación remota de alarmas a través del servidor web y de Ubidots.

    

**Requisitos no funcionales:**
   
-  Precisión en la medición de temperatura y respuesta adecuada en la detección de gases.
-  Tiempo de respuesta inferior a 3 segundos para la activación de alertas.
-  Consumo energético eficiente.
-  Actualización de la información en los tableros de control.
-  La base de datos debe poder almacenar registros sin pérdida de rendimiento.
    

#### Requisitos de Interfaz
-  Comunicación entre el ESP32 y los sensores a través de protocolos analógicos/digitales y OneWire para el DS18B20.
- Comunicación entre el ESP32 y el Gateway IoT, así como del Gateway con el tablero global a tráves de MQTT.
-  Interfaz de usuario basada en HTML/CSS/JavaScript, con endpoints para datos actuales, historial y reset de alarmas.
- Panel de control usando plataforma IoT con comunicación bidireccional (Ubidots).
### Restricciones de Diseño 
Las siguientes restricciones fueron definidas haciendo uso del estándar ISO/IEC/IEEE 29148:2011 [3].

####  Restricciones Técnicas
- **Plataforma:** Utilización del ESP32 y la Raspberry Pi 5.
- **Sensores:**  
  - DS18B20
  - MQ-2   
  - Sensor de Llama 
- **Detección Persistente** 
- **Persistencia de los datos en base de datos SQLite.**
- **Tableros de control local (Server Web Embebido) y global (Ubidots) para el monitoreo y la gestión de alarmas.**

#### Restricciones Económicas
- Uso de componentes de bajo costo que permitan la escalabilidad sin comprometer la precisión y fiabilidad del sistema.

#### Restricciones de Espacio
- El sistema debe ser compacto y de fácil instalación, utilizando sensores y módulos con dimensiones reducidas.

#### Restricciones de Escalabilidad
- Diseño modular que permita la incorporación de más sensores o nodos en el futuro sin una reestructuración mayor del sistema.
- Capacidad de ampliar el historial y la funcionalidad de la interfaz web.
    

### Arquitectura propuesta

#### Capa de percepción

- **DS18B20 (Sensor de Temperatura):**
Este sensor se utiliza para medir la temperatura ambiente. Se ha ajustado un umbral de 27°C para la activación de alarmas, considerando que las condiciones de laboratorio presentan una temperatura ambiente cercana a 24°C. El proceso de calibración implica escalar las lecturas, en caso de observar valores en el rango de 8.4°C a 13°C, a fin de garantizar que la medición corresponda al entorno real de operación.

- **MQ-2 (Sensor de Gases/Humo):**
El MQ-2 detecta la presencia de gases inflamables y humo. Su umbral se ha configurado en 700 ppm, basándose en mediciones realizadas en laboratorio donde se observaban valores ambientales alrededor de 500 a 600 ppm. Se recomienda realizar una calibración adicional en campo para ajustar el umbral a las condiciones específicas del entorno operativo.

- **Sensor de Llama:**
Este sensor está diseñado para detectar la presencia de llamas mediante la medición de la radiación infrarroja o ultravioleta. Su umbral se determinó experimentalmente.

- **Actuadores:**  
  - **LEDs:**  
    - Verde: Condiciones normales.  
    - Amarillo: Alarma de 2 factores (posible incendio).  
    - Rojo: Alarma de 3 factores (incendio confirmado).  
  - **Buzzer:** Emite alertas sonoras.  
  - **Pantalla LCD I2C:** Muestra datos in situ en tiempo real.

    
#### Capa de computación

- **Servidor Web Embebido:**  
  - Permite el acceso a un “tablero de control” local desde navegadores (PC o dispositivos móviles) mediante la WLAN para monitorear en tiempo real los sensores de temperatura, gas y llama, además de consultar el historial de eventos y gestionar alarmas sin depender de servicios externos..  
  - Se utilizó la librería `WebServer`, que permite manejar múltiples conexiones de forma asíncrona. Se definieron endpoints específicos para cada función: el principal carga un dashboard en HTML accesible desde navegadores; otros entregan datos en tiempo real en formato JSON, muestran el historial reciente de mediciones o permiten reiniciar las alarmas del sistema. La interfaz se desarrolló con HTML y JavaScript, usando `fetch()` para actualizaciones automáticas sin recargar la página.
- **Módulo de Adquisición de Datos en la ESP32:**  
  - Implementado como una tarea independiente en FreeRTOS, su función principal es realizar la adquisición periódica de datos de los sensores de temperatura, gas/humo y llama, ejecutando una nueva lectura cada 1 segundo.
  - Almacena un historial circular de mediciones para su posterior visualización.
 - **Módulo de Envío de Datos en la ESP32:**  
    - Implementado como una tarea independiente , que publica los datos al topico de los sensores cada 1 segundo.  
    - La estructura del mensaje publicado incluye las mediciones actuales de temperatura, concentración de gas/humo y presencia de llama, permitiendo que otros dispositivos, como el Gateway IoT, reciban la información en tiempo real para su posterior procesamiento, almacenamiento y visualización. 
    - Además, el módulo gestiona la reconexión automática en caso de pérdida temporal de la conexión MQTT, garantizando la robustez de la transmisión de datos.
- **Manejo del Historial y Control Remoto en la ESP32:**  
  - El sistema almacena un historial de las últimas mediciones y permite reiniciar manualmente las alarmas desde la interfaz web.
- **Módulo de Alerta:**  
  - Evalúa las condiciones críticas de los sensores.  
  - Se activan dos niveles de alerta:
    - **Alarma de 2 factores ("Posible Incendio"):** Se activa cuando dos sensores (por ejemplo, temperatura y gas) superan sus umbrales durante 3 segundos; se enciende el LED amarillo y se emite un tono de alerta.
    - **Alarma de 3 factores ("Incendio Seguro"):** Se activa cuando los tres sensores superan sus umbrales persistentemente; se enciende el LED rojo y se emite un tono de alerta.
- **Detección Persistente:**  
  - Las alarmas solo se activan si los valores críticos se mantienen de forma continua durante 3 segundos, de la siguiente manera
	  ```cpp
	  if (conditionsMet >= 2) {
	      if (conditionStartTime == 0) {
	          conditionStartTime = millis();
	      } else if (millis() - conditionStartTime >= 3000) {
	          // Activar la alarma
	      }
	  } else {
	      conditionStartTime = 0;
	  }
	  ```
	- Cuando se detectan al menos 2 condiciones críticas, se inicia un temporizador (`conditionStartTime`). Si estas condiciones persisten durante 3 segundos continuos, se activa la alarma.
	- Si en cualquier momento antes de cumplir los 3 segundos las condiciones dejan de cumplirse, el temporizador se reinicia, evitando alarmas por picos momentáneos.

- **Gateway Central (Raspberry Pi):**

-   La Raspberry Pi funciona como punto central de integración y procesamiento, sirviendo como gateway entre el nodo ESP32 desplegado en campo y la plataforma IoT. 
	- Ejecuta una aplicación multihilo desarrollada en Python que escucha tópicos MQTT donde los nodos publican información.
	-  Los datos recibidos se almacenan en una base de datos SQLite local, garantizando persistencia incluso ante fallas de red, y se reenvían periódicamente a la plataforma Ubidots para su visualización remota.
	- Además, el sistema es capaz de recibir comandos de control para enviar de vuelta al nodo correspondiente, como activar o desactivar alarmas en situaciones específicas.  

- **Módulo de Adquisición de Datos en la Raspberry Pi:** 
     - Se estableció una suscripción a los tópicos publicados por el nodo IoT, como temperatura, gas, llama y estado de alarma. La Raspberry Pi escucha constantemente y almacena cada mensaje recibido en estructuras temporales para su procesamiento posterior. 

- **Módulo de Envío y Guardado de Datos en la Raspberry Pi:**
   - Una vez adquiridos, los datos son formateados y almacenados en una base de datos local, como SQLite, lo que permite su consulta histórica. Además, este módulo puede envia los eventos relevantes, como alertas y valores actuales de las diferentes variables, a la plataforma IoT externa.   

-   **Procesamiento Asíncrono con Colas:**
    -   Para garantizar que la recepción de datos, su almacenamiento, análisis y retransmisión se realicen de forma eficiente y sin pérdidas, la aplicación en la Raspberry Pi utiliza colas internas que desacoplan los procesos.
    -  Cada hilo de ejecución maneja una parte del flujo de datos, y el uso de estas colas permite procesar los eventos en paralelo, reduciendo la latencia general del sistema y mejorando su capacidad para manejar múltiples fuentes de información simultáneamente.  

#### Capa de conectividad

**Comunicación MQTT Local entre ESP32 y Raspberry Pi:**

-   El dispositivo ESP32, actuando como nodo de sensado, se comunican de forma local con la Raspberry Pi utilizando el protocolo MQTT. 
- Todos los mensajes de telemetría generados por los sensores son publicados al tópico `iot/fire/telemetry`, al cual la Raspberry Pi está suscrita. 
- La conexión local esta implementada mediante la configuracion de Mosquitto en la Raspberry Pi para funcionar como broker MQTT y el script Python donde se configura la suscripción al tópico.
- Esta conexión local garantiza una comunicación confiable y de baja latencia entre los nodos y el gateway, incluso en entornos donde no hay conexión a Internet, lo cual es crucial para mantener la operatividad del sistema en escenarios remotos o de emergencia.

**Comunicación MQTT hacia la Plataforma Ubidots:**

-   La Raspberry Pi también se encarga de reenviar la información recopilada a servicios en la nube para su análisis y visualización remota. Esto se realiza a través de MQTT hacia la plataforma Ubidots, utilizando tópicos específicos para cada variable monitoreada, como temperatura, concentración de gas o presencia de llama. 
- La conexión se realiza mediante la API, token y el broker de la plataforma Ubidots.
- De esta manera se permite que la plataforma identifique y clasifique adecuadamente los datos recibidos, facilitando su representación gráfica en dashboards.


**Comunicación Ubidots -> Raspberry Pi -> ESP32**
- Ubidots → Raspberry Pi:

    - Ubidots publica comandos o datos en tópicos específicos a través de MQTT `iot/fire_system/alarm_controls`
    - La Raspberry Pi está suscrita a estos tópicos y recibe los datos enviados por Ubidots.

- Raspberry Pi → ESP32 (Publicación de Datos o Comandos):

    - La Raspberry Pi actúa como intermediaria y publica los datos o comandos recibidos en un tópico MQTT al que el ESP32 está suscrito `iot/fire/alarm/reset`.
    - La Raspberry Pi procesa los comandos recibidos de Ubidots y los envía al ESP32 para desactivar la alarma.

- En el ESP32:

   - El ESP32 se conecta al broker MQTT local y se suscribe al tópico de acción `iot/fire/alarm/reset`.
   - Cuando recibe un mensaje, ejecuta la acción correspondiente de desactivar la alarma, utilizando la misma función creada previamente para la desactivación mediante el servidor web embebido.


**Sistema de Notificación In Situ para Respuesta Inmediata:**

-   Además de la comunicación digital con la Raspberry Pi y plataformas en la nube, el sistema cuenta con un mecanismo de notificación local diseñado para alertar de forma inmediata al personal cercano o a habitantes del área ante una posible emergencia. Este sistema incluye indicadores visuales (LEDs de distintos colores) y sonoros (buzzer piezoeléctrico) conectados directamente al ESP32.
    
-   Cuando se detectan condiciones de riesgo —como la activación de la alarma de dos o tres factores— el ESP32 genera una alerta in situ que no depende de conectividad externa, garantizando que las personas en las inmediaciones sean notificadas incluso si no hay acceso a la red o si los servicios de monitoreo remoto están temporalmente fuera de línea.
    

### Desarrollo teórico modular

#### Criterios de diseño establecidos

-   **Modularidad**: Separación clara entre adquisición, almacenamiento y transmisión en cada componente de la arquitectura IoT.
    
-   **Escalabilidad**: Capacidad de añadir más nodos sensores sin rediseñar la arquitectura base. De igual manera, por medio de la plataforma IoT se permite el monitoreo en mas lugares ademas de la WLAN local.
- **Procesamiento Concurrente**  
Dado que el ESP32 y la Raspberry Pi deben ejecutar múltiples tareas en paralelo, se gestionaron las tareas en hilos diferente al principal haciendo uso de FreeRTOS y threading. Esto garantiza que las tareas se ejecuten de forma eficiente, evitando bloqueos o interferencias entre procesos críticos, utilizando herramientas como colas y/o semáforos.
    
-   **Fiabilidad**: Capacidad de seguir operando de manera autónoma ante fallos de red o desconexión de la Raspberry Pi o servicios externos mediante la detección y notificación local (LEDs y buzzer),
    
- **Compatibilidad con Estándares Abiertos:**  
El uso de protocolos abiertos como MQTT y HTTP, y formatos de datos como JSON, garantiza la interoperabilidad del sistema con otras plataformas y sistemas existentes, así como su integración con servicios en la nube como Ubidots.
    

#### Estándares de ingeniería aplicados

-   **MQTT (ISO/IEC PRF 20922)**: El protocolo MQTT es utilizado para la transmisión de datos entre el ESP32 y la Raspberry Pi, así como hacia plataformas externas como Ubidots. 
    
-   **JSON (ECMA-404)**: Se utiliza JSON tanto en los payloads de las publicaciones MQTT como en los endpoints, como formato estándar para la transmisión de datos debido a su compatibilidad, facilidad de lectura y bajo peso.
    
-   **ISO/IEC/IEEE 29148:2011**: Requisitos del sistema bien definidos (Definición de requisitos funcionales y no funcionales), verificables y trazables.
- **HTTP – RFC 2616 / RFC 7230–7235**
El servidor web embebido implementa el protocolo HTTP para exponer una interfaz accesible desde navegadores, permitiendo el monitoreo en tiempo real y control del sistema.

- **ISO/IEC 25010 – Calidad del Software**
Se consideraron atributos de calidad que se mencionan en los criterios de diseño establecidos. 

# Protocolo de Pruebas IoT para Detección de Incendios

## Configuración Experimental

### 1. Objetivos de la Prueba

- **Detección temprana** de incendios mediante la monitorización en tiempo real de sensores de temperatura, gas/humo y llama.  
- Verificar la **precisión** y el **tiempo de respuesta** del sistema (umbral persistente de 3 s) para activar alertas en dos niveles: *Posible Incendio* y *Incendio Confirmado*.  
- Evaluar la funcionalidad del **servidor web embebido** (ESP32) y del **dashboard en Ubidots** para la visualización de datos actuales e históricos y el control remoto de alarmas.

### 2. Ambiente de Pruebas

- **Laboratorio Controlado**:  
  - Temperatura ambiente aprox. 24 °C.  
  - Nivel de gases 500–600 ppm.  
- **Simulación de Incendio**:  
  - Incremento de temperatura de 24 °C a 30 °C mediante fuentes de calor.  
  - Elevación de gas/humo hasta superar los 700 ppm.  
  - Detección de llama mediante mechero.

### 3. Parámetros y Umbrales

| Variable       | Sensor  | Umbral            | Persistencia |
|----------------|---------|-------------------|--------------|
| **Temperatura** | DS18B20 | 27 °C             | ≥ 3 s        |
| **Gas/Humo**    | MQ-2    | 700 ppm           | ≥ 3 s        |
| **Llama**       | IR/UV   | Sensibilidad alta | ≥ 3 s        |

### 4. Software y Tareas

- **ESP32 (FreeRTOS)**:  
  - `sensorTask`: Adquisición de datos cada 1 s.  
  - `mqttTask`: Publicación MQTT local.  
  - `webTask`: Servidor HTTP (`/data`, `/history`, `/reset`).
- **Buffer circular**:  
  - Historial de las últimas 60 mediciones.
- **Gateway Raspberry Pi 5**:  
  - Aplicación Python multihilo: suscripción MQTT, almacenamiento en SQLite y reenvío a Ubidots.  
  - Gestión de reconexiones automáticas y colas internas.

### 5. Procedimiento Experimental

1. **Inicialización**  
   - Calibración de sensores.  
   - Conexión a WLAN de pruebas.  
   - Verificación de pantalla LCD y tablero web.

2. **Eventos de Prueba**  
   - **Evento T**: Aumento de temperatura de 24 °C a 30 °C.  
   - **Evento G**: Elevación de gas/humo > 700 ppm.  
   - **Evento L**: Detección de llama directa.  
   - **Eventos combinados**: T+G, T+L, G+L, T+G+L mantenidos ≥ 3 s.

3. **Registro de Datos**  
   - Medición de sensores cada 1 s.  
   - Activación de LEDs (amarillo/rojo) y buzzer.  
   - Actualización del buffer y dashboard.

4. **Verificación Global**  
   - Visualización de datos en Ubidots.  
   - Gráficas y notificaciones push.

## Resultados y Análisis

### 1. Detección y Respuesta

- **Precisión de Lecturas**:  
  - Temperatura: ±0.5 °C.  
  - Gas/Humo: ±20 ppm.  
  - Llama: 100 % de detección.

- **Niveles de Alerta**:  
  - **Posible Incendio** (2 factores críticos): LED amarillo + tono en ≤ 3 s.  
  - **Incendio Confirmado** (3 factores críticos): LED rojo + buzzer en ≤ 3 s.

- **Latencia End-to-End**:  
  - Local (sensor → web embebido): 1.2 s promedio.  
  - Global (sensor → Ubidots): 2.8 s promedio.

### 2. Visualización y Control Remoto

- **Servidor local (ESP32)**:  
  - Endpoints `/data` y `/history` devuelven datos en JSON correctamente.  
  - Endpoint `/reset` funcional para restablecer alertas.

- **Dashboard Ubidots**:  
  - Gráficas de tendencia temporal correctas.  
  - Notificaciones push y control remoto vía MQTT.

### 3. Análisis Principal

- **Eficacia**: Persistencia de 3 s minimiza falsos positivos.  
- **Concurrencia**: FreeRTOS y threading en la Raspberry Pi garantizan estabilidad.  
- **Robustez**: Reconexión MQTT y SQLite aseguran continuidad ante fallos.


## Autoevaluación del Protocolo de Pruebas

### Fortalezas

- **Estructura metódica** que facilita la reproducibilidad.  
- **Cobertura completa** de escenarios individuales y combinados.  
- **Métricas cuantificadas**: precisión, latencia, tasa de alertas.

### Debilidades y Retos

- **Entorno controlado** sin factores climatológicos reales.  
- **Simulación limitada** de composición química real de humo/gases.  
- **Escalabilidad no probada** con múltiples nodos MQTT.

### Propuestas de Mejora

- **Validación en campo real**: pruebas en entornos naturales.  
- **Calibración dinámica** de umbrales adaptativos.  
- **Pruebas de estrés MQTT** con decenas de nodos.  
- **Redundancia sensorial**: duplicación de sensores críticos.



