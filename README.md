# Práctica 2: Interrupciones en ESP32

## Descripción

Esta práctica tiene como objetivo comprender y aplicar el funcionamiento de las **interrupciones hardware** y **temporizadores (timers)** en el microcontrolador ESP32 utilizando el entorno de Arduino. A diferencia del *polling* (verificación periódica), las interrupciones permiten al procesador reaccionar de forma inmediata ante eventos externos o internos sin detener el flujo principal del programa con esperas innecesarias.

---

## Introducción Teórica

Una interrupción es una señal que suspende temporalmente la ejecución normal del microprocesador para atender una función especial denominada **ISR** (*Interrupt Service Routine*).

### Tipos de eventos que disparan interrupciones:

* 
**Evento hardware:** Cambio de estado en un pin físico.


* 
**Evento programado (Timer):** Basado en contadores internos del sistema.


* 
**Llamada por software:** No soportadas actualmente en el entorno Arduino para ESP32.



### Conceptos clave en ESP32:

* 
**`IRAM_ATTR`:** Identificador utilizado para ejecutar la ISR desde la memoria RAM interna, aumentando la velocidad de respuesta.


* 
**Modos de interrupción:** `LOW`, `HIGH`, `CHANGE`, `FALLING` y `RISING`.


* 
**Timers:** El ESP32 cuenta con 4 temporizadores de 64 bits con preescaladores de 16 bits.



---

## Contenido de la Práctica

### Parte A: Interrupción por GPIO

Se implementa un contador de pulsaciones mediante un botón conectado a un pin GPIO (configurado como `INPUT_PULLUP`).

* 
**Configuración:** Se utiliza `attachInterrupt()` para disparar la función `isr()` en el flanco de bajada (`FALLING`).


* 
**Funcionalidad:** Cada vez que se presiona el botón, se incrementa un contador y se muestra por el monitor serie.


* 
**Finalización:** El programa desconecta la interrupción automáticamente después de 60 segundos de funcionamiento usando `detachInterrupt()`.



### Parte B: Interrupción por Timer

Uso de un temporizador de hardware para generar eventos periódicos precisos.

* 
**Configuración:** Se inicializa un timer a 80 MHz con un divisor de 80, generando una base de tiempo de 1 microsegundo.


* 
**Alarma:** Se configura una alarma para dispararse cada 1,000,000 de microsegundos (1 segundo).


* 
**Sincronización:** Se emplean secciones críticas (`portENTER_CRITICAL`) para garantizar que el acceso a las variables compartidas entre el loop y la ISR sea seguro.



---

## Requisitos de Hardware

* Placa de desarrollo ESP32.


* Pulsador (Botón).


* Cables de conexión y protoboard.


* 2 LEDs (para el control de oscilaciones periódicas según el objetivo general).



---

## Instrucciones para el Informe

Para completar la práctica, se debe entregar un informe que incluya:

1. 
**Explicación del funcionamiento:** Descripción detallada de cómo el código gestiona los eventos.


2. 
**Resultados del Monitor Serie:** Capturas o transcripciones de las salidas obtenidas durante la ejecución de ambas partes.
"# Practica2" 
