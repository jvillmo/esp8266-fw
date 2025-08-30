# 📦 NodeMCU 3.0.0 (ESP8266) 

| Módulo   | Explicación técnica | Uso práctico en este proyecto |
|----------|---------------------|-------------------------------|
| **file** | API para manipular archivos en la flash (SPIFFS/LFS). | Guardar estado del menú, contador, configuración (`state.json`). |
| **gpio** | Control de pines digitales: entrada/salida, interrupciones, resistencias pull-up. | Leer el encoder y botón, controlar el LED interno. |
| **i2c**  | Comunicación I²C como master. | Manejar el LCD 16x2 con adaptador PCF8574 y otros sensores I²C. |
| **mqtt** | Cliente MQTT para conectarse a un broker. | Enviar el estado del menú o del contador a Home Assistant / Node-RED. |
| **net**  | API de red TCP/UDP. | Conexiones crudas (HTTP, sockets), si se requiere comunicación personalizada. |
| **node** | Información/control del chip y firmware. | Mostrar ID de chip, reiniciar, consultar memoria. |
| **rotary** | Manejo de encoders rotatorios con botón (CW, CCW, click, longpress). | Navegar el menú de forma nativa sin lógica manual de debounce. |
| **sjson** | Serialización JSON en C (rápida y compacta). | Guardar/leer configuración y estados como JSON. |
| **spi**  | Comunicación SPI. | Reservado para displays SPI, memorias o periféricos futuros. |
| **timer** | Temporizadores no bloqueantes (`tmr`). | Actualizar pantallas, programar bucles sin bloquear el CPU. |
| **uart** | Comunicación serie hardware. | Consola de debug (115200 baudios), conexión con otros dispositivos serie. |
| **wifi** | Control WiFi STA/AP. | Conectar el ESP8266 a la red para servicios MQTT o HTTP. |
| **bit**  | Operaciones de bits rápidas en C. | Necesario para librerías como `liquidcrystal` (LCD), y manipulación de flags. |
| **cron** | Programar tareas usando expresiones tipo *cron*. | Auto-guardar cada minuto, apagar/encender backlight según horario. |

---