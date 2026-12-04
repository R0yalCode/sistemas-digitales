# Sistema inteligente de monitoreo de temperatura con LM35 y pantalla LCD 16x2 mediante ESP32

## 1. Descripción del proyecto

El presente proyecto consiste en el diseño, montaje, programación y simulación de un sistema de monitoreo de temperatura utilizando un sensor LM35, una placa de desarrollo ESP32 y una pantalla LCD de 16x2 caracteres con comunicación I2C.

El sistema permite medir la temperatura del entorno, procesar las lecturas mediante un filtro de media móvil, visualizar el valor obtenido en una pantalla LCD y activar una alarma visual mediante un LED cuando se alcanza una temperatura determinada.

Para el desarrollo se realizaron pruebas individuales de los componentes, verificaciones de funcionamiento, programación por etapas y simulaciones en la plataforma Wokwi. Esto permitió identificar y corregir inconvenientes antes de integrar el sistema completo.

### Objetivos

- Identificar y seleccionar los componentes electrónicos necesarios para implementar el sistema.
- Comprender el funcionamiento de los componentes mediante sus hojas de datos (*datasheets*).
- Implementar la lectura de temperatura mediante el sensor LM35 y el ADC del ESP32.
- Aplicar un filtro de media móvil para reducir las variaciones de las mediciones.
- Visualizar la temperatura en una pantalla LCD 16x2 mediante comunicación I2C.
- Implementar una alarma visual mediante un LED utilizando histéresis.
- Verificar el funcionamiento del sistema mediante pruebas físicas y simulaciones en Wokwi.

---

## 2. Materiales y componentes utilizados

Para construir el sistema se seleccionaron componentes compatibles con el ESP32 y adecuados para cumplir los requerimientos de la práctica.

La selección se realizó considerando las características eléctricas, la disponibilidad de los componentes y su compatibilidad con el circuito que se debía implementar.

| N.º | Material o componente | Cantidad | Función dentro del proyecto |
|---|---|---:|---|
| 1 | ESP32 DevKit V1 | 1 | Unidad principal de procesamiento y control del sistema. |
| 2 | Sensor de temperatura LM35DZ | 1 | Medición de la temperatura del entorno. |
| 3 | Pantalla LCD 16x2 con módulo I2C PCF8574T | 1 | Visualización de los valores de temperatura y estado de la alarma. |
| 4 | LED | 1 | Indicador visual de activación de la alarma. |
| 5 | Resistencia de 330 Ω | 1 | Limitación de corriente para proteger el LED. |
| 6 | Condensador cerámico de 100 nF | 1 | Desacoplamiento de alimentación del sensor LM35. |
| 7 | Protoboard | 1 | Montaje temporal y conexión de los componentes. |
| 8 | Cables jumper | Varios | Interconexión entre los componentes electrónicos. |
| 9 | Cable USB de datos | 1 | Alimentación y programación de la placa ESP32. |
| 10 | Computadora | 1 | Configuración del entorno de desarrollo, programación y simulación. |

### 2.1. Función de los componentes principales

**ESP32 DevKit V1**

Es la placa de desarrollo encargada de ejecutar el programa, adquirir las señales del sensor, procesar los datos, controlar el LED y comunicarse con la pantalla LCD.

**Sensor LM35DZ**

Es un sensor analógico de temperatura cuya salida presenta una variación de aproximadamente 10 mV por cada grado Celsius. Su señal analógica se conecta a una entrada ADC del ESP32 para realizar la conversión correspondiente a temperatura.

**Pantalla LCD 16x2 con módulo I2C**

Permite mostrar información del sistema utilizando dos filas de dieciséis caracteres. El módulo I2C facilita la comunicación con el ESP32 utilizando las líneas SDA y SCL, reduciendo la cantidad de conexiones necesarias.

**LED y resistencia de 330 Ω**

Constituyen el indicador visual de la alarma. El LED se activa cuando la temperatura alcanza el umbral establecido y se desactiva cuando desciende hasta el límite inferior de histéresis. La resistencia limita la corriente que circula por el LED.

**Condensador de 100 nF**

Se utiliza como elemento de desacoplamiento para contribuir a la estabilidad de la alimentación del sensor.

### 2.2. Documentación técnica de los componentes

Antes de realizar las conexiones se consultaron las características técnicas de los componentes, prestando especial atención a sus terminales, alimentación, señales de entrada y salida y condiciones de funcionamiento.

Se recomienda incorporar aquí los enlaces a los datasheets utilizados:

- [Datasheet del ESP32](https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf)
- [Datasheet del LM35 – Texas Instruments](https://www.ti.com/lit/ds/symlink/lm35.pdf)
- [Documentación del PCF8574 – Texas Instruments](https://www.ti.com/lit/ds/symlink/pcf8574.pdf)

---

## 3. Procedimiento de desarrollo

El desarrollo del proyecto se llevó a cabo de manera progresiva. Se inició con la identificación y selección de los componentes, continuando con la adquisición, investigación técnica, montaje, configuración del entorno de programación y pruebas individuales. Finalmente, se integraron los elementos y se verificó el funcionamiento del sistema completo.

### 3.1. Identificación y selección de los componentes

En primer lugar, se analizó el objetivo de la práctica para identificar qué componentes electrónicos eran necesarios para implementar el sistema de monitoreo de temperatura.

Se consideraron las funciones que debía cumplir cada elemento: adquisición de temperatura, procesamiento de datos, visualización de información y activación de una alarma.

Posteriormente, se verificó la compatibilidad de los componentes con la placa ESP32, prestando atención a los niveles de voltaje, tipos de señales y protocolos de comunicación.

Esta etapa permitió seleccionar los componentes adecuados para evitar incompatibilidades durante el montaje.

**Evidencia fotográfica:**

![Identificación de componentes](imagenes/procedimiento/01_identificacion_componentes.jpg)

*Figura 1. Identificación de los componentes electrónicos seleccionados para el desarrollo del proyecto.*

### 3.2. Investigación de disponibilidad y adquisición de materiales

Una vez identificados los componentes necesarios, se investigó su disponibilidad en los establecimientos de venta de componentes electrónicos de la ciudad de Loja.

Se consultaron diferentes opciones para conocer la disponibilidad, características y precios de los materiales requeridos.

Posteriormente, se acudió a los establecimientos seleccionados para consultar directamente sobre los componentes y realizar su adquisición.

Esta etapa permitió reunir los materiales necesarios para iniciar el montaje físico del circuito.

**Evidencia fotográfica:**

![Materiales adquiridos](imagenes/procedimiento/02_materiales_adquiridos.jpg)

*Figura 2. Componentes electrónicos adquiridos para la implementación del sistema.*

### 3.3. Investigación del funcionamiento mediante datasheets

Después de adquirir los materiales, se procedió a investigar el funcionamiento de cada componente mediante sus respectivas hojas de datos.

Se revisaron principalmente las características del sensor LM35, la placa ESP32 y el módulo de comunicación I2C de la pantalla LCD.

En el caso del LM35, se identificó su principio de funcionamiento y la relación entre el voltaje de salida y la temperatura medida.

Para el ESP32, se revisaron las características de sus entradas analógicas, pines GPIO y comunicación I2C.

En cuanto a la pantalla LCD, se investigó el funcionamiento del controlador PCF8574T, encargado de facilitar la comunicación entre la pantalla y el microcontrolador.

Esta investigación permitió determinar las conexiones apropiadas y comprender las condiciones eléctricas necesarias para trabajar con los componentes.

### 3.4. Análisis de los requerimientos de la práctica

Una vez comprendido el funcionamiento de los componentes, se revisaron detalladamente las indicaciones de la práctica para identificar las funcionalidades que debía implementar el sistema.

Se establecieron los siguientes requerimientos:

- Realizar lecturas de temperatura mediante el sensor LM35.
- Utilizar el ADC del ESP32 para obtener los valores de voltaje.
- Convertir las mediciones a grados Celsius.
- Implementar un filtro de media móvil.
- Configurar un periodo de muestreo de 100 ms.
- Visualizar los datos de temperatura en el monitor serial y en la pantalla LCD.
- Implementar una alarma visual mediante un LED.
- Utilizar histéresis con activación a 28 °C y desactivación a 26 °C.

A partir de estos requerimientos se organizó el desarrollo del programa en tres etapas principales: código A, código B y código C.

### 3.5. Montaje del circuito por etapas

El montaje físico se realizó progresivamente para evitar errores de conexión y facilitar la identificación de posibles fallos.

En lugar de conectar todos los componentes simultáneamente, se trabajó por partes, verificando cada conexión antes de continuar con la siguiente.

**Primera etapa: conexión del ESP32 y el sensor LM35**

Se conectó el sensor LM35 a la placa ESP32, identificando sus terminales de alimentación, tierra y salida analógica.

La salida del sensor se conectó al GPIO34, configurado como entrada analógica del microcontrolador. También se incorporó el condensador de 100 nF entre la alimentación y tierra del sensor.

**Segunda etapa: conexión del LED**

Se conectó un LED en serie con una resistencia de 330 Ω. El circuito se vinculó al GPIO19 del ESP32 para controlar su encendido y apagado desde el programa.

**Tercera etapa: conexión de la pantalla LCD**

Se conectó la pantalla LCD 16x2 con su módulo I2C, utilizando los pines GPIO21 y GPIO22 del ESP32 para las líneas SDA y SCL, respectivamente.

Se verificaron las conexiones de alimentación, tierra y comunicación.

| Componente | Terminal | ESP32 |
|---|---|---|
| LM35 | Vout | GPIO34 |
| LM35 | +Vs | VIN / 5 V |
| LM35 | GND | GND |
| LED | Ánodo mediante resistencia de 330 Ω | GPIO19 |
| LED | Cátodo | GND |
| LCD I2C | SDA | GPIO21 |
| LCD I2C | SCL | GPIO22 |
| LCD I2C | GND | GND |
| LCD I2C | VCC | Alimentación adecuada del módulo |

**Nota de seguridad eléctrica:** las líneas SDA y SCL del ESP32 trabajan con lógica de 3,3 V. Si el módulo LCD alimentado a 5 V eleva sus líneas I2C mediante resistencias pull-up a ese voltaje, se debe utilizar un conversor de niveles lógicos bidireccional para proteger el ESP32.

**Evidencia fotográfica:**

![Conexiones del circuito](imagenes/procedimiento/03_montaje_por_etapas.jpg)

*Figura 3. Montaje y conexión progresiva de los componentes electrónicos.*

### 3.6. Configuración del entorno de desarrollo Arduino IDE

Una vez terminado el montaje físico, se procedió a preparar el entorno de desarrollo para programar el ESP32 y controlar la pantalla LCD.

Se utilizó Arduino IDE como entorno de programación.

En primer lugar, se configuró el soporte para las placas ESP32 mediante el gestor de placas de Arduino IDE. Se instaló el paquete **esp32 de Espressif Systems**, que permite compilar y cargar programas en las placas de esta familia.

Posteriormente, se instaló la biblioteca necesaria para controlar la pantalla LCD mediante comunicación I2C.

#### Bibliotecas y paquetes utilizados

| Nombre | Tipo | Función |
|---|---|---|
| ESP32 by Espressif Systems | Paquete de placas | Permite compilar y cargar programas en el ESP32 desde Arduino IDE. |
| LiquidCrystal_I2C | Biblioteca | Facilita el control de la pantalla LCD 16x2 mediante el módulo I2C. |
| Wire | Biblioteca incluida en el entorno ESP32 | Gestiona la comunicación I2C entre el ESP32 y la pantalla. |

La biblioteca LiquidCrystal_I2C utilizada corresponde a la versión de Frank de Brabander.

**Nota:** ESP32 by Espressif Systems no es una biblioteca convencional, sino un paquete de soporte de placas. Wire forma parte del entorno de desarrollo del ESP32, por lo que no fue necesario instalarla de manera independiente.

Después de instalar los componentes de software, se seleccionó la placa ESP32 Dev Module y el puerto correspondiente al dispositivo conectado.

### 3.7. Prueba independiente de la pantalla LCD

Antes de integrar la pantalla al programa principal, se realizó una prueba independiente para comprobar su funcionamiento.

Para ello, se desarrolló un programa sencillo utilizando la biblioteca LiquidCrystal_I2C. El programa inicializó la comunicación I2C, encendió la retroiluminación y envió dos mensajes de texto a la pantalla.

Se comprobó que la pantalla podía recibir y mostrar correctamente los caracteres enviados desde el ESP32.

Esta prueba permitió verificar la comunicación entre ambos dispositivos antes de continuar con la integración del sistema.

**Programa utilizado:** `prueba_lcd.ino`

**Evidencia fotográfica:**

![Prueba de LCD](imagenes/procedimiento/04_prueba_independiente_lcd.jpg)

*Figura 4. Prueba independiente de la pantalla LCD 16x2 mediante el ESP32.*

### 3.8. Prueba y corrección del funcionamiento del LED

Durante las primeras pruebas del sistema se presentó un inconveniente: el LED no se encendía cuando se activaba la condición de alarma.

Para identificar el origen del problema se revisaron las conexiones físicas y la configuración del pin utilizado en el programa.

Después de realizar las comprobaciones, se identificó que el inconveniente estaba relacionado con una asignación incorrecta del pin de control del LED.

Para solucionarlo, se realizó una prueba independiente del circuito de alarma, verificando el funcionamiento del GPIO correspondiente y la conexión del LED con su resistencia limitadora.

Una vez corregida la asignación del pin GPIO19, se comprobó que el LED respondía correctamente a las instrucciones del programa.

Esta prueba permitió validar el funcionamiento del indicador antes de integrarlo al código completo.

**Evidencia fotográfica:**

![Prueba del LED](imagenes/procedimiento/05_prueba_led.jpg)

*Figura 5. Verificación independiente del LED y corrección del pin de control de la alarma.*

### 3.9. Implementación del código A: lectura del sensor y filtro de media móvil

Una vez verificadas las conexiones básicas, se procedió a desarrollar y cargar el primer programa, denominado `parte_A_filtro.ino`.

El objetivo de esta etapa fue comprobar la adquisición de datos del sensor LM35 y el procesamiento de las mediciones mediante un filtro digital.

El programa realiza las siguientes operaciones:

1. Configura el GPIO34 como entrada analógica.
2. Establece la atenuación del ADC mediante `ADC_0db`.
3. Obtiene las lecturas del sensor utilizando `analogReadMilliVolts()`.
4. Convierte el voltaje medido a grados Celsius, considerando la sensibilidad nominal del LM35 de 10 mV/°C.
5. Realiza el muestreo cada 100 ms utilizando la función `millis()`.
6. Almacena las mediciones en un arreglo circular.
7. Calcula el promedio de las últimas muestras para obtener la temperatura filtrada.
8. Envía los valores de temperatura sin filtrar y filtrados al monitor serial.

Para verificar el comportamiento del filtro se contemplaron diferentes tamaños de ventana, entre ellos N=1, N=10 y N=30.

El programa permite observar cómo cambia la estabilidad de las mediciones al modificar la cantidad de muestras utilizadas para calcular el promedio.

**Evidencia fotográfica:**

![Código A](imagenes/procedimiento/06_prueba_codigo_A.jpg)

*Figura 6. Ejecución del código A para adquirir y filtrar las mediciones de temperatura del LM35.*

### 3.10. Implementación del código B: comunicación I2C y detección de la pantalla LCD

Después de verificar la lectura del sensor, se desarrolló el segundo programa, denominado `parte_B_i2c_scanner.ino`.

El objetivo de esta etapa fue identificar la dirección I2C del módulo conectado a la pantalla LCD y comprobar la comunicación entre el ESP32 y el dispositivo.

El programa realiza las siguientes operaciones:

1. Inicializa la comunicación I2C mediante `Wire.begin(21, 22)`.
2. Recorre las direcciones I2C disponibles.
3. Envía solicitudes de comunicación a cada dirección.
4. Detecta los dispositivos que responden correctamente.
5. Muestra en el monitor serial las direcciones encontradas.
6. Repite el procedimiento periódicamente para verificar la disponibilidad del dispositivo.

La dirección detectada se utiliza posteriormente en la inicialización de la pantalla LCD. En el programa integrado se debe colocar la dirección real encontrada, por ejemplo, `0x27` o `0x3F`.

**Evidencia fotográfica:**

![Código B](imagenes/procedimiento/07_prueba_codigo_B.jpg)

*Figura 7. Ejecución del escáner I2C para identificar la dirección del módulo de la pantalla LCD.*

### 3.11. Implementación del código C: integración del sistema completo

Una vez comprobado el funcionamiento individual del sensor, el LED y la pantalla LCD, se desarrolló el tercer programa, denominado `parte_C_sistema_completo.ino`.

Este programa integra todos los elementos del proyecto en un único sistema de monitoreo.

Sus principales funciones son:

1. Adquirir las mediciones de temperatura del LM35 mediante el GPIO34.
2. Realizar el muestreo cada 100 ms.
3. Aplicar el filtro de media móvil para estabilizar las mediciones.
4. Actualizar la información mostrada en la pantalla LCD cada 500 ms.
5. Mostrar la temperatura filtrada en grados Celsius.
6. Evaluar las condiciones de activación y desactivación de la alarma.
7. Controlar el LED conectado al GPIO19.
8. Informar el estado de la alarma en la pantalla LCD y el monitor serial.

#### Funcionamiento de la alarma mediante histéresis

Para evitar que el LED se encienda y apague constantemente cuando la temperatura se encuentra cerca del umbral, se implementó una condición de histéresis.

| Condición de temperatura | Estado del LED |
|---|---|
| Temperatura igual o superior a 28 °C | Encendido |
| Temperatura entre 26 °C y 28 °C | Conserva el estado anterior |
| Temperatura igual o inferior a 26 °C | Apagado |

De esta manera, la alarma se activa al alcanzar los 28 °C y permanece activa hasta que la temperatura desciende a 26 °C.

**Evidencia fotográfica:**

![Código C](imagenes/procedimiento/08_prueba_codigo_C.jpg)

*Figura 8. Integración del sensor LM35, la pantalla LCD y la alarma visual mediante el código C.*

---

## 4. Simulación del sistema en Wokwi

Además del montaje físico, se realizaron simulaciones en la plataforma Wokwi con el propósito de comprobar el funcionamiento lógico de los programas y verificar las conexiones antes de realizar o complementar las pruebas con los componentes reales.

La simulación permitió representar el ESP32 y los elementos electrónicos del sistema dentro de un entorno virtual, facilitando la observación del comportamiento de cada etapa.

Se organizaron tres simulaciones, correspondientes a los códigos A, B y C.

### 4.1. Simulación A: lectura del LM35 y filtro de media móvil

**Enlace de simulación:** [Pegar aquí el enlace de Wokwi de la simulación A]

**Descripción:**

Esta simulación representa la adquisición de temperatura mediante el sensor LM35 conectado al ESP32.

Se verifica la lectura analógica, la conversión del voltaje a grados Celsius y el procesamiento de las mediciones mediante el filtro de media móvil.

También permite observar los valores de temperatura enviados al monitor serial y analizar las diferencias entre las mediciones originales y las filtradas.

**Figura 9. Simulación A: lectura de temperatura y aplicación del filtro de media móvil.**

![Simulación A](imagenes/wokwi/09_simulacion_A.png)

*En esta figura se debe mostrar el circuito virtual y, cuando corresponda, el monitor serial con las mediciones obtenidas.*

### 4.2. Simulación B: comunicación I2C y detección de dispositivos

**Enlace de simulación:** [Pegar aquí el enlace de Wokwi de la simulación B]

**Descripción:**

En esta etapa se representa la conexión entre el ESP32 y el módulo LCD mediante el protocolo I2C.

Se utiliza el programa escáner I2C para comprobar la comunicación e identificar la dirección del dispositivo conectado.

Esta simulación permite verificar la configuración de los pines SDA y SCL y observar la respuesta del módulo ante las solicitudes de comunicación realizadas por el microcontrolador.

**Figura 10. Simulación B: identificación de la dirección I2C del módulo LCD.**

![Simulación B](imagenes/wokwi/10_simulacion_B.png)

*En esta figura se debe mostrar el montaje virtual y el resultado de la búsqueda de dispositivos en el monitor serial.*

### 4.3. Simulación C: integración del sistema de monitoreo y alarma

**Enlace de simulación:** [Pegar aquí el enlace de Wokwi de la simulación C]

**Descripción:**

Esta simulación representa el sistema completo de monitoreo de temperatura, integrando el ESP32, el sensor LM35, la pantalla LCD 16x2 y el LED indicador de alarma.

Se comprueba la adquisición y filtrado de temperatura, la visualización de los datos en la pantalla LCD y el comportamiento de la alarma mediante histéresis.

La simulación permite modificar la temperatura de entrada del sensor para observar las condiciones de activación y desactivación del LED.

**Figura 11. Simulación C: funcionamiento integrado del sistema de monitoreo de temperatura.**

![Simulación C](imagenes/wokwi/11_simulacion_C.png)

*En esta figura se debe mostrar el circuito virtual completo, con la temperatura presentada en la LCD y el estado correspondiente de la alarma.*

### 4.4. Enlaces generales de las simulaciones

| Simulación | Descripción | Enlace |
|---|---|---|
| A | Lectura del LM35 y filtro de media móvil | [Abrir simulación A](PEGAR_ENLACE_A) |
| B | Escáner y comunicación I2C | [Abrir simulación B](PEGAR_ENLACE_B) |
| C | Sistema completo con LCD y alarma | [Abrir simulación C](PEGAR_ENLACE_C) |

**Nota:** los enlaces deben dirigir a las simulaciones compartidas de Wokwi, no únicamente a la página principal de la plataforma.

---

## 5. Resultados obtenidos

Una vez completadas las etapas de selección, montaje, configuración, programación y simulación, se procedió a verificar el funcionamiento del sistema físico.

Las pruebas permitieron comprobar la conexión de los componentes, la comunicación con la pantalla LCD, la adquisición de temperatura y la activación de la alarma visual.

En este apartado se presentan las evidencias finales del montaje físico.

### 5.1. Montaje físico del circuito

Se presenta una fotografía general del circuito implementado en la protoboard, en la que se identifican la placa ESP32, el sensor LM35, la pantalla LCD, el LED y las conexiones correspondientes.

**Figura 12. Montaje físico del sistema de monitoreo de temperatura.**

![Montaje físico completo](imagenes/resultados/12_circuito_fisico.jpg)

*En esta figura se debe observar el circuito real y las conexiones de los componentes utilizados.*

### 5.2. Funcionamiento de la pantalla LCD

Se presenta la evidencia del funcionamiento de la pantalla LCD 16x2 conectada al ESP32.

La prueba permite comprobar que el módulo recibe correctamente la información enviada por el microcontrolador y muestra los caracteres correspondientes.

**Figura 13. Funcionamiento de la pantalla LCD 16x2.**

![Pantalla LCD funcionando](imagenes/resultados/13_lcd_funcionando.jpg)

*En esta figura se debe observar claramente el contenido mostrado en la pantalla LCD.*

### 5.3. Funcionamiento del sistema completo

Se presenta la evidencia final del sistema integrado, mostrando el funcionamiento del sensor de temperatura, la visualización de los valores en la pantalla LCD y el indicador LED correspondiente al estado de la alarma.

**Figura 14. Sistema completo de monitoreo de temperatura en funcionamiento.**

![Sistema completo funcionando](imagenes/resultados/14_sistema_completo.jpg)

*En esta figura se debe observar el sistema físico funcionando con sus componentes integrados.*

### 5.4. Resumen de las verificaciones realizadas

| Elemento evaluado | Verificación realizada | Resultado |
|---|---|---|
| Sensor LM35 | Lectura de temperatura mediante el ESP32 | Completar según las pruebas |
| Filtro de media móvil | Procesamiento de las mediciones | Completar según las pruebas |
| Comunicación I2C | Detección del módulo LCD | Completar según las pruebas |
| Pantalla LCD | Visualización de información | Completar según las pruebas |
| LED | Encendido y apagado mediante GPIO19 | Completar según las pruebas |
| Alarma | Activación a 28 °C y desactivación a 26 °C | Completar según las pruebas |
| Sistema integrado | Funcionamiento conjunto de los componentes | Completar según las pruebas |

---

## 6. Estructura del repositorio

El repositorio se organiza para separar los programas desarrollados, las evidencias fotográficas, las simulaciones y la documentación del proyecto.

```text
sistema-monitoreo-temperatura-esp32/
│
├── README.md
│
├── codigo/
│   ├── prueba_lcd.ino
│   ├── parte_A_filtro.ino
│   ├── parte_B_i2c_scanner.ino
│   └── parte_C_sistema_completo.ino
│
├── imagenes/
│   ├── procedimiento/
│   │   ├── 01_identificacion_componentes.jpg
│   │   ├── 02_materiales_adquiridos.jpg
│   │   ├── 03_montaje_por_etapas.jpg
│   │   ├── 04_prueba_independiente_lcd.jpg
│   │   ├── 05_prueba_led.jpg
│   │   ├── 06_prueba_codigo_A.jpg
│   │   ├── 07_prueba_codigo_B.jpg
│   │   └── 08_prueba_codigo_C.jpg
│   │
│   ├── wokwi/
│   │   ├── 09_simulacion_A.png
│   │   ├── 10_simulacion_B.png
│   │   └── 11_simulacion_C.png
│   │
│   └── resultados/
│       ├── 12_circuito_fisico.jpg
│       ├── 13_lcd_funcionando.jpg
│       └── 14_sistema_completo.jpg
│
└── documentacion/
    ├── datasheets/
    └── informe_final.pdf
```

---

## 7. Integrantes y distribución de responsabilidades

El desarrollo del proyecto se distribuyó entre cinco integrantes, asignando responsabilidades específicas para trabajar de manera organizada y cubrir las diferentes etapas de la práctica.

| Integrante | Responsabilidad principal | Actividades realizadas |
|---|---|---|
| Integrante 1 | Montaje físico e integración del proyecto | Identificación y adquisición de componentes, armado del circuito, pruebas físicas, recopilación de evidencias, administración del repositorio e integración de los aportes del equipo. |
| Integrante 2 | Desarrollo del código A | Programación de la lectura del LM35, configuración del ADC, conversión a grados Celsius, implementación del filtro de media móvil y simulación de esta etapa en Wokwi. |
| Integrante 3 | Desarrollo del código B | Investigación y verificación de la comunicación I2C, programación del escáner de direcciones y simulación de la conexión de la pantalla LCD. |
| Integrante 4 | Desarrollo del código C | Integración del sensor, pantalla LCD y LED; programación de la alarma mediante histéresis y simulación del sistema completo en Wokwi. |
| Integrante 5 | Análisis experimental y documentación técnica | Investigación del fundamento teórico, análisis de los resultados, cálculos experimentales, desarrollo de las preguntas de control y apoyo en la documentación de las simulaciones. |

### Datos de los integrantes

1. **Integrante 1:** [Nombre completo]
2. **Integrante 2:** [Nombre completo]
3. **Integrante 3:** [Nombre completo]
4. **Integrante 4:** [Nombre completo]
5. **Integrante 5:** [Nombre completo]

---

## 8. Conclusiones

El desarrollo del proyecto permitió implementar un sistema de monitoreo de temperatura mediante el uso de una placa ESP32 y un sensor LM35, integrando adquisición de datos, procesamiento digital, visualización y señalización de alarmas.

La selección previa de los componentes y la consulta de sus hojas de datos facilitaron la identificación de sus características y la realización de conexiones compatibles.

El desarrollo progresivo mediante pruebas individuales permitió identificar y corregir inconvenientes relacionados con la comunicación de la pantalla LCD y la configuración del pin de control del LED.

La implementación del filtro de media móvil permitió trabajar con mediciones procesadas, mientras que el uso de histéresis permitió establecer condiciones diferenciadas para activar y desactivar la alarma.

Finalmente, las simulaciones en Wokwi complementaron el desarrollo físico al permitir verificar las conexiones y el comportamiento de los diferentes programas antes de su integración.

---

## 9. Declaración de uso de herramientas de inteligencia artificial

Durante el desarrollo del proyecto se utilizaron herramientas de inteligencia artificial como apoyo para la consulta de información, comprensión de conceptos técnicos, revisión de código, identificación de posibles errores y organización de la documentación.

Las herramientas se emplearon como apoyo al proceso de aprendizaje y desarrollo. La selección de componentes, montaje físico, pruebas, comprobaciones y validación de resultados fueron actividades realizadas por los integrantes del equipo.

---

## 10. Información adicional

**Asignatura:** Sistemas Digitales  
**Carrera:** Computación  
**Institución:** Universidad Nacional de Loja  
**Ciudad:** Loja, Ecuador  
**Año:** 2026

**Repositorio del proyecto:** [Agregar enlace del repositorio de GitHub]

**Plataforma de simulación:** [Wokwi](https://wokwi.com/)

