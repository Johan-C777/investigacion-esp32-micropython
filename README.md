# ESP-WROOM-32: Arquitectura, Periféricos y Programación

## Introducción

El ESP-WROOM-32 es un módulo basado en el microcontrolador ESP32 desarrollado por Espressif Systems.

Está orientado al desarrollo de sistemas embebidos, automatización, Internet de las Cosas (IoT), control de sensores, comunicaciones inalámbricas y aplicaciones que requieren procesamiento de datos con bajo consumo energético.

Una de sus principales ventajas es que integra conectividad **Wi-Fi y Bluetooth** directamente en el módulo, evitando la necesidad de utilizar componentes externos para comunicación inalámbrica.

---

## Definición del ESP-WROOM-32

El ESP-WROOM-32 es un módulo que integra principalmente:

* Microcontrolador ESP32.
* Memoria Flash.
* Antena para Wi-Fi y Bluetooth.
* Oscilador.
* Pines de conexión para periféricos externos.

Es importante diferenciar el módulo **ESP-WROOM-32** de la placa de desarrollo que normalmente se utiliza en laboratorio.

El módulo ESP-WROOM-32 contiene el microcontrolador y sus elementos principales, mientras que una placa de desarrollo ESP32 DevKit añade otros componentes como:

* Regulador de voltaje.
* Conversor USB-UART.
* Puerto USB.
* Botón de reinicio.
* Botón de programación.
* Pines para facilitar conexiones en protoboard.

De esta manera, la placa de desarrollo permite programar y utilizar el módulo ESP-WROOM-32 de una forma más sencilla.

---

# Arquitectura del ESP32

El ESP32 utilizado en el módulo ESP-WROOM-32 posee una arquitectura de **32 bits**.

Dependiendo de la versión del chip, puede disponer de uno o dos núcleos de procesamiento.

El ESP32 clásico utiliza procesadores **Xtensa LX6**, que pueden trabajar a frecuencias de hasta aproximadamente **240 MHz**.

Entre los elementos principales de su arquitectura se encuentran:

* Procesador de 32 bits.
* Memoria SRAM interna.
* Memoria Flash externa integrada en el módulo.
* Controlador Wi-Fi.
* Controlador Bluetooth.
* GPIO configurables.
* Conversores ADC.
* Conversores DAC.
* Temporizadores.
* PWM.
* Interfaces UART.
* I2C.
* SPI.
* Sensores táctiles capacitivos.
* Sistemas de administración de energía.

Esta arquitectura permite ejecutar diferentes tareas de forma rápida y controlar múltiples periféricos al mismo tiempo.

---

# Características principales

Algunas características importantes del ESP-WROOM-32 son:

| Característica | Descripción                                |
| -------------- | ------------------------------------------ |
| Arquitectura   | 32 bits                                    |
| Procesador     | Xtensa LX6                                 |
| Frecuencia     | Hasta aproximadamente 240 MHz              |
| Wi-Fi          | 802.11 b/g/n                               |
| Bluetooth      | Bluetooth clásico y BLE                    |
| Voltaje lógico | 3.3 V                                      |
| GPIO           | Múltiples entradas y salidas configurables |
| ADC            | Conversión analógica-digital               |
| DAC            | Conversión digital-analógica               |
| PWM            | Generación de señales moduladas            |
| UART           | Comunicación serial                        |
| SPI            | Comunicación síncrona de alta velocidad    |
| I2C            | Comunicación con sensores y periféricos    |
| Timers         | Temporizadores internos                    |

---

# Conexiones y pines principales

El ESP32 dispone de múltiples GPIO que pueden utilizarse como entradas o salidas digitales.

Los pines pueden tener diferentes funciones dependiendo de la configuración realizada por software.

Entre las conexiones principales se encuentran:

| Tipo de conexión | Pines comunes                        |
| ---------------- | ------------------------------------ |
| Alimentación     | 3.3 V, VIN y GND                     |
| UART             | GPIO1 TX y GPIO3 RX                  |
| I2C              | GPIO21 SDA y GPIO22 SCL              |
| SPI              | GPIO18, GPIO19, GPIO23 y GPIO5       |
| DAC              | GPIO25 y GPIO26                      |
| ADC              | GPIO32 a GPIO39 y otros canales ADC2 |
| GPIO digitales   | Diferentes pines configurables       |

No todos los GPIO tienen exactamente las mismas capacidades.

Algunos pines pueden estar reservados para funciones especiales o pueden presentar limitaciones según el modo de funcionamiento del ESP32.

---

# GPIO

GPIO significa:

**General Purpose Input/Output**

Son pines de propósito general que pueden configurarse como entradas o salidas digitales.

Permiten conectar dispositivos como:

* LEDs.
* Pulsadores.
* Relés.
* Sensores.
* Motores mediante controladores.
* Displays.
* Módulos externos.

Por ejemplo, en MicroPython se puede configurar un LED como salida:

```python
from machine import Pin

led = Pin(25, Pin.OUT)

led.on()
```

También puede configurarse un pulsador como entrada:

```python
from machine import Pin

boton = Pin(13, Pin.IN, Pin.PULL_UP)
```

---

# ADC

ADC significa:

**Analog to Digital Converter**

Su función es convertir una señal analógica de voltaje en un valor digital que pueda ser procesado por el microcontrolador.

El ESP32 dispone de dos unidades ADC:

* ADC1.
* ADC2.

En el ESP32 clásico, la resolución puede llegar hasta **12 bits**.

Una resolución de 12 bits permite representar la señal mediante valores digitales entre:

```text
0 y 4095
```

El ADC puede utilizarse para leer sensores como:

* Potenciómetros.
* Sensores de temperatura.
* Sensores de luz.
* Sensores de presión.
* Sensores de humedad.
* Señales de voltaje.

Ejemplo en MicroPython:

```python
from machine import Pin, ADC

adc = ADC(Pin(34))

valor = adc.read_u16()

print(valor)
```

Un aspecto importante es que el ADC2 puede presentar limitaciones cuando el Wi-Fi está activo debido a que comparte recursos internos con el sistema inalámbrico.

Por esta razón, en aplicaciones que utilizan Wi-Fi se recomienda utilizar ADC1 cuando sea posible.

---

# PWM

PWM significa:

**Pulse Width Modulation**

La modulación por ancho de pulso consiste en generar una señal digital que cambia rápidamente entre nivel alto y nivel bajo.

Modificando el ciclo de trabajo o **duty cycle**, se puede controlar la potencia promedio entregada a una carga.

PWM puede utilizarse para:

* Regular el brillo de un LED.
* Controlar velocidad de motores.
* Controlar servomotores.
* Generar señales periódicas.
* Controlar potencia.

Ejemplo en MicroPython:

```python
from machine import Pin, PWM

pwm = PWM(Pin(25))

pwm.freq(1000)

pwm.duty_u16(32768)
```

En este caso se genera una señal PWM de aproximadamente 1 kHz.

---

# DAC

DAC significa:

**Digital to Analog Converter**

Su función es realizar el proceso contrario al ADC.

Convierte un valor digital en una señal analógica de voltaje.

En el ESP32 clásico existen dos canales DAC asociados normalmente a:

```text
GPIO25
GPIO26
```

El DAC puede utilizarse para:

* Generar señales analógicas.
* Crear formas de onda sencillas.
* Controlar dispositivos que requieran diferentes niveles de voltaje.
* Generar señales de audio básicas.

Esta característica no está disponible en todos los microcontroladores, por lo que representa una ventaja del ESP32 clásico.

---

# Timers

Los temporizadores permiten ejecutar acciones después de determinado tiempo o de forma periódica.

Esto es útil para evitar depender únicamente de retardos como `sleep()`.

Ejemplo en MicroPython:

```python
from machine import Timer

def evento(timer):
    print("Evento ejecutado")

timer = Timer(0)

timer.init(
    period=1000,
    mode=Timer.PERIODIC,
    callback=evento
)
```

En este ejemplo se ejecuta una función aproximadamente cada segundo.

---

# Manejo de núcleos

Algunas versiones del ESP32 clásico disponen de dos núcleos de procesamiento.

Esto permite distribuir diferentes tareas y ejecutar procesos de manera concurrente.

En programación C utilizando ESP-IDF, FreeRTOS permite trabajar directamente con diferentes tareas y asignarlas a determinados núcleos.

En MicroPython, gran parte de esta administración está abstraída, aunque es posible trabajar con:

* Programación asíncrona.
* Hilos.
* Interrupciones.
* Tareas concurrentes.

---

# Manejo de energía

El ESP32 fue diseñado para aplicaciones que pueden funcionar mediante baterías.

Por esta razón incluye diferentes modos de ahorro energético.

Entre ellos se encuentran:

* Modo normal.
* Modem Sleep.
* Light Sleep.
* Deep Sleep.

El modo Deep Sleep reduce considerablemente el consumo energético y permite despertar posteriormente mediante diferentes eventos.

Ejemplo en MicroPython:

```python
from machine import deepsleep

deepsleep(10000)
```

El ESP32 entra en reposo y puede despertar después del tiempo configurado.

---

# Programación del ESP32 en C

El ESP32 puede programarse utilizando C o C++ mediante herramientas como:

* ESP-IDF.
* Arduino IDE.
* PlatformIO.

C permite trabajar de una manera más cercana al hardware.

## Ventajas de utilizar C/C++

* Mayor velocidad de ejecución.
* Menor consumo de memoria.
* Mayor control sobre el hardware.
* Mejor rendimiento.
* Mayor control de interrupciones.
* Buen manejo de tareas en tiempo real.
* Acceso completo a periféricos avanzados.
* Muy utilizado en aplicaciones industriales.

## Desventajas de utilizar C/C++

* Sintaxis más compleja.
* Requiere mayor conocimiento técnico.
* Puede requerir manejo de punteros.
* El desarrollo puede tomar más tiempo.
* Los errores pueden ser más difíciles de detectar.
* Generalmente requiere más líneas de código.

---

# Programación del ESP32 en MicroPython

MicroPython es una implementación ligera del lenguaje Python diseñada para funcionar en microcontroladores.

Permite programar el ESP32 con una sintaxis sencilla.

Ejemplo:

```python
from machine import Pin

led = Pin(25, Pin.OUT)

led.on()
```

## Ventajas de MicroPython

* Sintaxis sencilla.
* Fácil de aprender.
* Menor cantidad de código.
* Desarrollo rápido.
* Ideal para prototipos.
* Facilita pruebas mediante REPL.
* Adecuado para proyectos académicos.
* Muy útil para IoT y automatización sencilla.

## Desventajas de MicroPython

* Menor velocidad que C.
* Mayor consumo de memoria.
* Menor control directo del hardware.
* Algunas funciones avanzadas pueden no estar disponibles.
* Puede presentar limitaciones en aplicaciones de tiempo real.
* No siempre es apropiado para sistemas con alta exigencia de rendimiento.

---

# Comparación entre C y MicroPython

| Característica            | C/C++        | MicroPython              |
| ------------------------- | ------------ | ------------------------ |
| Velocidad                 | Alta         | Menor                    |
| Uso de memoria            | Bajo         | Mayor                    |
| Facilidad de programación | Media/Baja   | Alta                     |
| Cantidad de código        | Mayor        | Menor                    |
| Control del hardware      | Alto         | Medio                    |
| Desarrollo de prototipos  | Más lento    | Rápido                   |
| Tiempo real               | Muy adecuado | Limitado                 |
| Depuración                | Más compleja | Sencilla                 |
| Aprendizaje               | Más complejo | Más sencillo             |
| Aplicaciones industriales | Muy adecuado | Depende de la aplicación |

---

# ¿Cuál lenguaje utilizar?

La elección depende de las necesidades del proyecto.

C/C++ es recomendable cuando se necesita:

* Alto rendimiento.
* Control preciso de tiempos.
* Uso eficiente de memoria.
* Aplicaciones industriales.
* Sistemas de tiempo real.
* Control avanzado de periféricos.

MicroPython es recomendable cuando se necesita:

* Desarrollo rápido.
* Prototipado.
* Proyectos educativos.
* Aplicaciones IoT.
* Pruebas de sensores.
* Automatización sencilla.

Por lo tanto, no existe un lenguaje que sea mejor en todos los casos.

Cada uno tiene ventajas dependiendo de los requisitos del sistema.

---

# Conclusión

El ESP-WROOM-32 es un módulo ampliamente utilizado en sistemas embebidos debido a su capacidad de procesamiento, conectividad Wi-Fi y Bluetooth y gran cantidad de periféricos.

Sus GPIO permiten conectar sensores y actuadores, mientras que recursos como ADC, DAC y PWM permiten trabajar con señales digitales y analógicas.

La posibilidad de programarlo tanto en C/C++ como en MicroPython ofrece diferentes alternativas para el desarrollo.

C permite obtener mayor rendimiento y control del hardware, mientras que MicroPython facilita el aprendizaje y permite desarrollar prototipos de una manera más rápida.

La selección del lenguaje depende de las necesidades específicas de cada aplicación.

---

# Referencias

* Espressif Systems. Documentación oficial del ESP32.
* MicroPython. Documentación oficial para ESP32.
* Material de clase de Microcontroladores.
