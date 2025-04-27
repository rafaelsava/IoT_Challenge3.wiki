## Elaborado por: Andrea Sosa, Rafael Salcedo y Tomás Barrios

## Resumen General

Este proyecto presenta el diseño, implementación y validación de un sistema IoT de detección  de incendios forestales en los cerros orientales de Bogotá, utilizando un nodo de sensado basado en ESP32 y un gateway central basado en Raspberry Pi [3]. Se establece un esquema de monitoreo y control tanto local (servidor web embebido) como global (plataforma Ubidots), empleando comunicación bidireccional mediante MQTT [5] para la transmisión de datos y comandos. La arquitectura  garantiza la robustez, escalabilidad y adaptabilidad del este mismo.


## Motivación

La frecuencia de incendios forestales en áreas  como los cerros orientales de Bogotá resalta la necesidad urgente de sistemas de monitoreo en tiempo real que permitan una detección temprana, minimizando así daños ecológicos, sociales y económicos. La implementación de soluciones IoT accesibles y confiables contribuye a mejorar los tiempos de respuesta de las autoridades locales y a preservar los recursos naturales [4].

## Justificación

Frente a los retos actuales de conservación y seguridad, este proyecto ofrece una solución de bajo costo y alta eficiencia para la detección de incendios. Aprovechar la conectividad inalámbrica, el procesamiento distribuido y los estándares abiertos garantiza la viabilidad y la posibilidad de escalar el sistema a futuro. La combinación de monitoreo local autónomo y monitoreo remoto mediante plataformas IoT refuerza su aplicabilidad tanto en entornos urbanos como rurales.

## Estructura de la Documentación

La documentación se organiza en los siguientes apartados:

- **Solución Propuesta**: Definición de objetivos, requisitos, restricciones y arquitectura general del sistema.
- **Procedimientos Experimentales y Resultados:** Describe el protocolo de pruebas, la configuración experimental, resultados obtenidos y análisis de la eficacia del sistema.
- **Autoevaluacion Protocolo de Pruebas IoT**: Fortalezas y debilidades del protocolo de pruebas, asi como maneras de mejorarlo.
- **Conclusiones y Trabajo Futuro**: Reflexiones finales sobre el proyecto, retos enfrentados y propuestas de mejora para su evolución.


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


### Requisitos del sistema (ISO/IEC/IEEE 29148:2011) [2].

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

####  Restricciones Técnicas [2]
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
- **FreeRTOS y Semáforos en el ESP32:** 
   - En el código, FreeRTOS permite ejecutar tareas concurrentes, como la medición de sensores (sensorTask) y la gestión de MQTT (mqttTask) [1]. Los semaforos se usan para sincronizar el acceso a recursos compartidos, como los datos de los sensores y el historial, evitando conflictos entre tareas. Las funciones xSemaphoreTake() y xSemaphoreGive() permiten bloquear y liberar el acceso a estos recursos, asegurando que solo una tarea pueda modificarlos a la vez. 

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

-   **Procesamiento en Hilos con Colas en la Raspberry Pi:**
    -   Para garantizar que la recepción de datos, su almacenamiento, análisis y retransmisión se realicen de forma eficiente y sin pérdidas, la aplicación en la Raspberry Pi utiliza colas internas que desacoplan los procesos.
    -  Cada hilo de ejecución maneja una parte del flujo de datos, y el uso de estas colas permite procesar los eventos en paralelo, reduciendo la latencia general del sistema y mejorando su capacidad para manejar múltiples fuentes de información simultáneamente.  

#### Capa de conectividad

**Comunicación MQTT Local entre ESP32 y Raspberry Pi:**

-   El dispositivo ESP32, actuando como nodo de sensado, se comunican de forma local con la Raspberry Pi utilizando el protocolo MQTT. 
- Todos los mensajes de telemetría generados por los sensores son publicados al tópico `iot/fire/telemetry`, al cual la Raspberry Pi está suscrita. 
- La conexión local esta implementada mediante la configuracion de Mosquitto [6] en la Raspberry Pi para funcionar como broker MQTT y el script Python donde se configura la suscripción al tópico.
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

### Diagramas
#### Diagrama de Bloques de Hardware
![DIaBloHW3](https://github.com/user-attachments/assets/11ad0aa8-f391-4af9-93c2-7f3a9c209937)

El diagrama de bloques de hardware representa la arquitectura del sistema IoT de detección de incendios.
- El ESP32 actúa como nodo principal, conectando sensores de temperatura (OneWire), gas (ADC) y llama (GPIO) para realizar el sensado de variables críticas. Además, gestiona actuadores locales como una alarma LED, un buzzer sonoro y un LCD display (vía I2C) para alertas inmediatas.
- El ESP32 utiliza WiFi para exponer un dashboard local de monitoreo y, simultáneamente, comunica los datos vía MQTT hacia un servidor local en la Raspberry Pi (que funciona como broker y cliente MQTT). Desde allí, la información es reenviada hacia la plataforma Ubidots en la nube para su visualización remota, almacenamiento y administración de las alarmas.

#### Diagrama de Bloques de Software
![DiagBloqSW3](https://github.com/user-attachments/assets/9c3e8785-9b63-4fd1-8fe9-9f3c4b364917)

El diagrama de bloques de software muestra la estructura modular del sistema IoT para detección de incendios. 
- El ESP32 gestiona el sensado de sensores, el servidor web embebido y la gestión de alarmas de manera local. La comunicación MQTT permite enviar y recibir datos de manera bidireccional con la Raspberry Pi, que actúa como broker MQTT local y almacena la información en una base de datos.
- A su vez, la Raspberry Pi se conecta a la plataforma Ubidots mediante su cliente MQTT, permitiendo la visualización remota de los datos en dashboards y la configuración de alarmas.
- La estructura favorece la operación tanto local como en la nube, garantizando flexibilidad, monitoreo en tiempo real y control distribuido.

#### Diagrama de Actividades 
![DiagActiIoT3](https://github.com/user-attachments/assets/3dce7ed8-7c2a-4717-909c-ae442b9a72cf)
El diagrama muestra el flujo de actividades en el sistema de detección de incendios, dividido en tres componentes principales: ESP32, Raspberry Pi y Ubidots.

- **ESP32**:
    - Se encarga de leer los datos de los sensores (temperatura, gas y llama), publicar la telemetría vía MQTT y actualizar el estado en un servidor web embebido para monitoreo local. Además, puede recibir comandos de "reset" para desactivar la alarma, tanto desde mensajes MQTT como desde solicitudes al servidor web.

- **Raspberry Pi**:
    - Actúa como gateway entre la ESP32 y la nube. Recibe los datos MQTT, los almacena en una base de datos SQLite y reenvía las variables a la plataforma de Ubidots. También escucha comandos de control desde Ubidots y los reenvía a la ESP32 para ejecutar acciones como apagar la alarma.

- **Ubidots**:
    - Permite la visualización remota de las variables (temperatura, gas, llama y estado de alarma) y el envío de comandos de "reset" para desactivar la alarma de manera remota.

#### Esquema de interconexión

![WhatsApp Image 2025-03-24 at 12 56 12 PM](https://github.com/user-attachments/assets/c33267e0-dbae-4d04-a1e1-4e47064396a5)

- Conexión Física

    - Buzzer
        - Conectar el pin positivo del buzzer a `GPIO27`.
        - Conectar el pin negativo a `GND`.

    - Sensor de Gas
        - Salida analógica del sensor a `GPIO35`.
        - `VCC` → `3.3V` o `5V`.
        - `GND` → `GND`.

    - Botón de Flama
        - Un extremo del botón a `GPIO15`.
        - Otro extremo a `GND`.

    - LEDs
        - **LED Rojo**: Ánodo a `GPIO19`, cátodo a `GND`.
        - **LED Verde**: Ánodo a `GPIO18`, cátodo a `GND`.
        - **LED Amarillo**: Ánodo a `GPIO5`, cátodo a `GND`.


    - Sensor de Temperatura DS18B20
        - Cable de datos a `GPIO4`.
        - `VCC` a `3.3V` o `5V`.
        - `GND` a `GND`.

    - Pantalla LCD I2C
        - `SDA` → `GPIO21`.
        - `SCL` → `GPIO22`.
        - `VCC` → `5V`.
        - `GND` → `GND`.

![Diseño sin título](https://github.com/user-attachments/assets/4ce4f0da-2220-4c91-9aa5-858820d49594)

El esquema muestra al sistema de detección de incendios, que utiliza Wi-Fi para la comunicación entre los dispositivos. 
- El ESP32, con sensores de temperatura, gas y llama, envían los datos a la Raspberry Pi mediante Wi-Fi usando el protocolo MQTT. 
- Luego, la Raspberry Pi mediante Wifi igualemente, transmite estos datos a la plataforma en la nube, como Ubidots, para su monitoreo remoto en tiempo real. 
- La interconexión de todos estos dispositivos a través de Wi-Fi asegura que el sistema sea flexible, escalable y fácil de mantener, sin necesidad de cables o conexiones físicas complicadas.

## Protocolo de Pruebas IoT para Detección de Incendios

### Configuración Experimental

#### Objetivos de la Prueba
- Validar la detección temprana de incendios mediante la monitorización en tiempo real de los sensores de temperatura, gas/humo y sensor de llama.
- Verificar la precisión y el tiempo de respuesta del sistema para activar alertas basadas en la detección persistente (≥ 3 segundos).
- Evaluar la funcionalidad del servidor web embebido (ESP32) y la plataforma remota Ubidots para la visualización de datos actuales e históricos, así como para el control remoto (reset de alarmas).

#### Ambiente de Pruebas
- **Laboratorio controlado**: Temperatura ambiente de aproximadamente 24 °C y niveles normales de gases entre 500–600 ppm.

##### Simulación de condiciones de incendio:
- Incremento controlado de temperatura mediante fuentes de calor (24 °C a 30 °C).
- Generación de gases/humo para alcanzar concentraciones superiores a 700 ppm.
- Emisión de llama directa utilizando un mechero.

#### Configuración de Umbrales

| Variable      | Sensor   | Umbral   | Persistencia |
|---------------|----------|----------|--------------|
| Temperatura   | DS18B20  | 27 °C    | ≥ 3 s        |
| Gas/Humo      | MQ-2     | 700 ppm  | ≥ 3 s        |
| Llama         | IR/UV    | Sensibilidad alta | ≥ 3 s  |

#### Software Implementado

##### ESP32:
- **FreeRTOS** gestionando tareas concurrentes:
  - `sensorTask`: Adquisición de datos cada 1 s.
  - `mqttTask`: Publicación de datos a un broker MQTT local y reenvío hacia Ubidots.
  - `webTask`: Servidor HTTP embebido con endpoints `/data`, `/history` y `/reset`.
- Almacenamiento local de 60 mediciones en un buffer circular.

##### Raspberry Pi 5 (Gateway):
- Aplicación Python multihilo:
  - Suscripción al tópico MQTT local.
  - Almacenamiento de datos en base de datos SQLite.
  - Reenvío de datos a la plataforma Ubidots utilizando HTTP/MQTT.
  - Mecanismos de reconexión automática y manejo de colas para desacoplar procesos.

### Procedimiento Experimental

#### Inicialización del Sistema
- Calibración inicial de los sensores y verificación de su correcto funcionamiento.
- Conexión del ESP32 a la red WLAN de pruebas.
- Verificación de la visualización en la pantalla LCD y acceso al tablero de control web embebido.

#### Simulación de Eventos
- **Evento T (Temperatura)**: Incremento progresivo de la temperatura ambiente de 24 °C a 30 °C.
- **Evento G (Gas/Humo)**: Elevación controlada de gases hasta superar 700 ppm.
- **Evento L (Llama)**: Detección de llama directa mediante exposición al mechero.
- **Eventos combinados**: Combinaciones de dos o tres condiciones críticas simultáneamente durante un mínimo de 3 segundos.

#### Recopilación y Publicación de Datos
- Registro de valores de los sensores cada 1 segundo.
- Activación de alertas visuales y sonoras:
  - LED amarillo y tono de advertencia para dos factores críticos activos.
  - LED rojo y alarma sonora para tres factores críticos activos.
- Actualización continua del buffer circular y del tablero web embebido.
- Publicación de los datos actuales vía MQTT hacia el broker local y reenvío automático a la nube (Ubidots).

### Resultados y Análisis

#### Detección y Respuesta

##### Detección de Incrementos
- Detección adecuada de incrementos de temperatura, gas/humo y presencia de llama.
- Activación oportuna de alertas al superar umbrales con persistencia de 3 segundos.

##### Alerta de Incendio Seguro
- Activación correcta de la alerta crítica (LED rojo + buzzer) al cumplirse las condiciones de los tres sensores simultáneamente.

##### Tiempo de Respuesta
- Tiempos de activación de alertas inferiores a 3 segundos.

#### Visualización y Control Remoto

##### Tablero de Control Local (ESP32)
- `/data`: Datos actuales proporcionados correctamente en formato JSON.
- `/history`: Historial completo de mediciones entregado sin errores.
- `/reset`: Permite desactivar alarmas y reiniciar el sistema de forma remota.

##### Plataforma Ubidots
- Confirmación de recepción de datos provenientes de la Raspberry Pi.
- Visualización en tiempo real de variables mediante dashboards personalizados.
- Configuración de notificaciones push automáticas ante eventos críticos.
- Control remoto de alarmas y monitoreo histórico funcionando correctamente.
#### Análisis Principal
##### Eficacia de la Detección
- Combinación de sensores y verificación de persistencia de eventos redujo falsos positivos.

##### Fiabilidad del Sistema
- FreeRTOS en ESP32 permitió adquisición y procesamiento de datos concurrente y eficiente.
- Raspberry Pi proporcionó almacenamiento robusto y reenvío confiable hacia Ubidots.

##### Latencia de Comunicación
- Latencia local (sensor a web embebido): aproximadamente 1.2 segundos.
- Latencia global (sensor a plataforma Ubidots): aproximadamente 2.8 segundos.

### Autoevaluación del Protocolo de Pruebas

#### Fortalezas del Protocolo

##### Metodología Sistemática
- Protocolo estructurado en fases claras: inicialización, simulación, recopilación y análisis de datos.

##### Simulación Realista
- Incrementos controlados de temperatura, concentración de gases y detección de llama para aproximarse a condiciones reales de incendio.

##### Medición en Tiempo Real
- Datos sensados cada segundo y procesamiento inmediato de alertas.

##### Flexibilidad y Escalabilidad
- Diseño modular permite fácil incorporación de nuevos sensores, nodos o protocolos de comunicación.

#### Debilidades y Retos Encontrados

##### Limitaciones del Ambiente Controlado
- Las condiciones de laboratorio no replican fenómenos meteorológicos reales como lluvia, viento o humedad elevada.

##### Simulación Limitada de Composición de Humo
- Generadores de humo no reproducen fielmente la composición química de incendios forestales reales.

##### Escalabilidad aún no Probada a Gran Escala
- No se realizaron pruebas con múltiples nodos conectados simultáneamente.

### Propuestas de Mejora

- **Validación en Campo**: Realizar pruebas en escenarios naturales, como zonas de bosque controladas.
- **Calibración Adaptativa**: Implementar algoritmos de ajuste automático de umbrales en función de condiciones ambientales.
- **Pruebas de Estrés de MQTT**: Simular decenas de nodos publicando simultáneamente para evaluar estabilidad del broker y reenvío hacia Ubidots.
- **Redundancia Sensorial**: Incorporar sensores duplicados para cada variable crítica, aumentando la robustez ante fallos individuales.

## Conclusiones

El sistema desarrollado cumplió satisfactoriamente con los objetivos planteados, demostrando la capacidad de detectar incrementos persistentes de temperatura, presencia de gas y llama, activando alertas visuales como los LEDS, sonoras y notificando a las plataformas locales y remotas en menos de 3 segundos.  
El uso de MQTT y FreeRTOS en el ESP32, junto con un gateway intermedio (Raspberry Pi) para gestión de datos y control remoto, permitió lograr una solución óptima y fácilmente escalable.  
La dualidad de tableros de control —uno embebido en el nodo local y otro basado en la nube— proporciona redundancia y mejora el alcance del monitoreo.

## Retos Presentados Durante el Desarrollo

- **Conectividad:** La estabilidad de la red Wi-Fi local fue crítica, y requirió ajustes en la configuración para evitar desconexiones del ESP32.
- **Calibración de Sensores:** La interpretación de las señales del sensor MQ-2 y del sensor de llama presentó desafíos, dado que su comportamiento varía con las condiciones ambientales.
- **Persistencia de Datos:** Asegurar que los datos no se perdieran ante fallas de conexión implicó un manejo riguroso de colas y reconexiones en la Raspberry Pi.
- **Latencia de Comunicación:** Se optimizaron los ciclos de adquisición y envío para garantizar tiempos de respuesta aceptables tanto en el dashboard  como en Ubidots.

## Trabajo Futuro

- **Validación en Campo Real:** Realizar pruebas en entornos naturales reales para evaluar el comportamiento del sistema frente a fenómenos atmosféricos como viento, lluvia o variaciones extremas de temperatura.
- **Ampliación de Nodos IoT:** Escalar la red incorporando múltiples nodos ESP32 y midiendo el rendimiento del sistema ante una alta concurrencia de mensajes MQTT.
- **Mejoras en Inteligencia del Sistema:** Integrar algoritmos de machine learning para el ajuste dinámico de umbrales de detección y predicción de condiciones de incendio.
- **Redundancia de Sensores:** Incluir sensores redundantes y auto-diagnóstico para aumentar la fiabilidad y reducir falsos positivos.

## Referencias

[1] FreeRTOS, "FreeRTOS Documentation Overview," FreeRTOS.org. [En línea]. Disponible en: https://www.freertos.org/Documentation/00-Overview. [Accedido: 24-mar-2025].

[2] ISO/IEC/IEEE, ISO/IEC/IEEE 29148:2011 - Systems and software engineering — Life cycle processes — Requirements engineering, ISO, Geneva, Switzerland, 2011.

[3] ESPRESSIF. ESP32 Datasheet. Disponible en: https://www.alldatasheet.es/datasheet-pdf/view/1148023/ESPRESSIF/ESP32.html

[4] UTPL, "La tecnología y la inteligencia artificial son herramientas clave para la prevención de incendios forestales," Noticias UTPL. [En línea]. Disponible: https://noticias.utpl.edu.ec/la-tecnologia-y-la-inteligencia-artificial-son-herramientas-clave-para-la-prevencion-de-incendios-forestales. [Accedido: 24-mar-2025].​

[5] MQTT. "MQTT - The Standard for IoT Messaging," MQTT.org, 2025. [Enlace: https://mqtt.org/]. [Accedido: 27-abr-2025].

[6] Eclipse Mosquitto. "Mosquitto Documentation," Eclipse Mosquitto, 2025. [Enlace: https://mosquitto.org/documentation/]. [Accedido: 27-abr-2025].
