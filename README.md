# Investigación sobre ESP32 y MicroPython

## Objetivo

Realizar una breve investigación sobre la tarjeta ESP32 y su programación mediante MicroPython, revisando su arquitectura, periféricos principales y características de funcionamiento.

## ESP32

El ESP32 es un sistema en chip (SoC) desarrollado por Espressif orientado a aplicaciones de sistemas embebidos e IoT.

Integra conectividad Wi-Fi y Bluetooth y dispone de diferentes periféricos para interactuar con sensores, actuadores y otros dispositivos electrónicos.

## Arquitectura

El ESP32 clásico utiliza un procesador **Xtensa LX6 de 32 bits**, disponible en configuraciones de uno o dos núcleos y con frecuencias de operación de hasta 240 MHz.

Entre sus principales características se encuentran:

* Procesamiento de 32 bits.
* Wi-Fi integrado.
* Bluetooth y Bluetooth Low Energy.
* Memoria SRAM interna.
* Entradas y salidas digitales.
* Conversores ADC y DAC.
* Temporizadores.
* PWM.
* Interfaces de comunicación como UART, SPI e I2C.

## MicroPython

MicroPython es una implementación ligera del lenguaje Python diseñada para funcionar en microcontroladores.

Permite controlar directamente los recursos de hardware del ESP32 utilizando instrucciones de Python, facilitando el desarrollo y prueba de sistemas embebidos.

Por ejemplo, una salida digital puede configurarse mediante:

```python
from machine import Pin

led = Pin(2, Pin.OUT)
led.on()
```

## GPIO

Los GPIO (**General Purpose Input/Output**) son pines que pueden configurarse como entradas o salidas digitales.

Permiten conectar elementos como:

* LEDs.
* Pulsadores.
* Relés.
* Sensores digitales.
* Actuadores.

Ejemplo:

```python
from machine import Pin

led = Pin(2, Pin.OUT)
boton = Pin(13, Pin.IN, Pin.PULL_UP)
```

## PWM

PWM significa **Pulse Width Modulation**.

Consiste en conmutar rápidamente una salida digital y modificar su ciclo de trabajo. Se utiliza, por ejemplo, para:

* Regular el brillo de un LED.
* Controlar la velocidad de motores.
* Generar señales periódicas.

Ejemplo en MicroPython:

```python
from machine import Pin, PWM

pwm = PWM(Pin(25))
pwm.freq(1000)
pwm.duty_u16(32768)
```

## ADC

El ADC (**Analog to Digital Converter**) convierte una señal analógica en un valor digital que puede ser procesado por el ESP32.

Puede utilizarse para leer:

* Potenciómetros.
* Sensores de luz.
* Sensores analógicos.
* Señales de voltaje.

Ejemplo:

```python
from machine import Pin, ADC

adc = ADC(Pin(34))
valor = adc.read_u16()

print(valor)
```

## DAC

El DAC (**Digital to Analog Converter**) realiza el proceso contrario al ADC, generando una señal analógica a partir de un valor digital.

En el ESP32 clásico existen salidas DAC asociadas a los GPIO 25 y GPIO 26.

Puede utilizarse para generar niveles de voltaje o señales analógicas sencillas.

## Timers

Los temporizadores permiten ejecutar acciones en determinados intervalos sin depender únicamente de retardos dentro del programa.

Ejemplo:

```python
from machine import Timer

def evento(timer):
    print("Evento del timer")

timer = Timer(0)

timer.init(
    period=1000,
    mode=Timer.PERIODIC,
    callback=evento
)
```

En este ejemplo la función se ejecuta periódicamente cada segundo.

## Manejo de núcleos

El ESP32 clásico puede disponer de dos núcleos de procesamiento.

Esta característica permite distribuir diferentes tareas y ejecutar procesos de manera concurrente.

En aplicaciones más avanzadas, el sistema operativo FreeRTOS permite asignar tareas a los diferentes núcleos.

En MicroPython gran parte de esta administración se realiza internamente, aunque también existe soporte para ejecución mediante hilos.

## Manejo de energía

El ESP32 dispone de mecanismos para reducir el consumo energético cuando no necesita trabajar continuamente.

Entre los principales modos se encuentran:

* Funcionamiento normal.
* Modem sleep.
* Light sleep.
* Deep sleep.

El modo **Deep Sleep** permite reducir considerablemente el consumo y posteriormente despertar el microcontrolador mediante un temporizador o determinados eventos externos.

Ejemplo:

```python
from machine import deepsleep

deepsleep(10000)
```

El ESP32 entra en modo de bajo consumo y despierta después del tiempo configurado.

## Conclusión

El ESP32 es una plataforma apropiada para sistemas embebidos debido a su capacidad de procesamiento, conectividad inalámbrica y variedad de periféricos.

MicroPython permite utilizar estos recursos mediante una sintaxis sencilla de Python, facilitando el desarrollo de aplicaciones con GPIO, PWM, ADC, DAC, temporizadores y funciones de administración de energía.

## Fuentes consultadas

* Documentación oficial de Espressif para ESP32.
* Documentación oficial de MicroPython para ESP32.
* Material de clase de Microcontroladores.
