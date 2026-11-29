---
layout: default
title: reporte 1.
nav_order: 4
---
# Reporte 1

En este reporte se documentan distintas prácticas realizadas con un Arduino UNO. A través de ejercicios sencillos se trabajó con entradas y salidas digitales, señales analógicas y componentes mecánicos, con el propósito de comprender de manera práctica cómo responde el microcontrolador ante diferentes circuitos y programas.

#  Arduino, ¿Qué es?

Arduino es una plataforma de desarrollo de hardware y software de código abierto utilizada para crear proyectos electrónicos y prototipos interactivos. Sus placas integran un microcontrolador que puede recibir información de sensores o botones y, a partir del programa cargado, controlar elementos como LEDs, displays y servomotores.

La programación se realiza normalmente desde el Arduino IDE utilizando una sintaxis basada en C/C++. Existen distintos modelos de placas, pero el Arduino UNO es uno de los más utilizados para aprender electrónica y programación por su facilidad de uso y la cantidad de recursos disponibles.
# Lista de materiales:

## Arduino UNO:
![Arduino UNO](assets/img/02-estructura/images.jpeg)
## Cable USB-A a USB-B:
![Cable](assets/img/02-estructura/descarga.jpeg)
## Protoboard:
![Protoboard](assets/img/02-estructura/proto.jpg)
## Jumpers:
## Jumper MACHO HEMBRA
![Jumpers](assets/img/02-estructura/mh.jpg)


## JUMPER MACHO MACHO
![Jumpers](assets/img/02-estructura/MM.jpg)


## Jumper HEMBRA HEMBRA
![Jumpers](assets/img/02-estructura/hh.jpg)
## LED:
![LED](assets/img/02-estructura/led.jpg)
## Resistencias:
## Resistencia 1k Ohm
![Resistencia 1k Ohm](assets/img/02-estructura/resietncia.jpg) 


## Resistencia 20k Ohm
![Resistencia 220 ohms](assets/img/02-estructura/res.jpg) 
## Display de segmentos:
![Display](assets/img/02-estructura/8.png)
## Servomotor:
![Servo](assets/img/02-estructura/serrvo.jpg)
## Potenciómetro:
![Potenciómetro](assets/img/02-estructura/poten.jpg)
## Boton:
![Push button](assets/img/02-estructura/boton.jpg)

# reporte

## 00 Prueba parpadeo PIN

En esta primera prueba se verificó el funcionamiento básico de la tarjeta Arduino mediante el LED integrado. El programa enciende y apaga el LED cada segundo, por lo que sirve para comprobar que la placa está ejecutando correctamente el código cargado.

Código de la práctica:

```cpp
// C++ code
//
void setup()
{
  pinMode(LED_BUILTIN, OUTPUT);
}

void loop()
{
  digitalWrite(LED_BUILTIN, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(LED_BUILTIN, LOW);
  delay(1000); // Wait for 1000 millisecond(s)
}
```

## 01 PIN_13_HIGH

En esta práctica se configuró el pin 13 como una salida digital y se mantuvo en estado `HIGH`. Como resultado, el LED conectado a ese pin permanece encendido de forma continua mientras el programa está en ejecución.

Código de la práctica:

```cpp
// C++ code
//
void setup()
{
  pinMode(13, OUTPUT);
}

void loop()
{
  digitalWrite(13, HIGH);
}
```

## 02 PIN_13

En este ejercicio se trabajó nuevamente con el pin 13, pero ahora se estableció permanentemente en estado `LOW`. De esta forma se comprobó cómo apagar una salida digital desde el programa.

Código de la práctica:

```cpp
// C++ code
//
void setup()
{
  pinMode(13, OUTPUT);
}

void loop()
{
  digitalWrite(13, LOW);
}
```

## 03 Delay

Aquí se utilizó la función `delay()` para controlar el tiempo entre el encendido y el apagado del LED. Se estableció una espera de 1000 milisegundos en cada estado, generando un parpadeo regular de un segundo.

Código de la práctica:

```cpp
// C++ code
//
void setup()
{
  pinMode(13, OUTPUT);
}

void loop()
{
  digitalWrite(13, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(13, LOW);
  delay(1000); // Wait for 1000 millisecond(s)
}
```

## 04 Led parpadeando

En esta prueba se conectó un LED y se programó una secuencia de encendido y apagado. El objetivo fue observar directamente cómo una salida digital del Arduino puede controlar un componente externo siguiendo un intervalo de tiempo definido.

Código de la práctica:

```cpp
// C++ code
//
void setup()
{
  pinMode(13, OUTPUT);
}

void loop()
{
  digitalWrite(13, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(13, LOW);
  delay(1000); // Wait for 1000 millisecond(s)
}
```

## 05 Circuito con resistor para Led

Para esta práctica se agregó una resistencia en serie con el LED con el fin de limitar la corriente y proteger el componente. El programa conserva la secuencia de parpadeo, mientras que el circuito incorpora una conexión más adecuada para trabajar con el LED.

Código de la práctica:

```cpp
// C++ code
//
void setup()
{
  pinMode(13, OUTPUT);
}

void loop()
{
  digitalWrite(13, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(13, LOW);
  delay(1000); // Wait for 1000 millisecond(s)
}
```

## 06 Circuito con dos LEDs alternando

En este circuito se emplearon dos LEDs controlados desde los pines 13 y 12. El programa enciende primero un LED, lo apaga y posteriormente realiza la misma secuencia con el segundo, creando un efecto de alternancia entre ambos.

Código de la práctica:

```cpp
// C++ code
//
void setup()
{
  pinMode(13, OUTPUT);
  pinMode(12, OUTPUT);
}

void loop()
{
  digitalWrite(13, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(13, LOW);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(12, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(12, LOW);
  delay(1000); // Wait for 1000 millisecond(s)
}
```

## 07 Circuito con dos LEDs emparejados

En esta práctica se buscó que los LEDs trabajaran con el mismo ritmo de encendido y apagado. La señal generada en el pin 13 cambia entre `HIGH` y `LOW` cada segundo, permitiendo que los LEDs conectados al mismo control sigan la misma frecuencia.

Código de la práctica:

```cpp
// C++ code
//
void setup()
{
  pinMode(13, OUTPUT);
}

void loop()
{
  digitalWrite(13, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(13, LOW);
  delay(1000); // Wait for 1000 millisecond(s)
}
```

## 08 Display de 7 segmentos

En este ejercicio se realizaron las conexiones de un display de 7 segmentos y se configuraron sus segmentos como salidas digitales. El código activa los segmentos `a` a `g` y también el punto decimal, permitiendo comprobar individualmente el funcionamiento completo del display.

Código de la práctica:

```cpp
// C++ code
//
void setup()
{
  pinMode(13, OUTPUT);	//Segmento e
  pinMode(12, OUTPUT);	//Segmento d
  pinMode(10, OUTPUT);	//Segmento c
  pinMode(9, OUTPUT);	//Segmento punto
  pinMode(7, OUTPUT);	//Segmento b
  pinMode(6, OUTPUT);	//Segmento a
  pinMode(5, OUTPUT);	//Segmento f
  pinMode(4, OUTPUT);	//Segmento g
}

void loop()
{
  digitalWrite(6, HIGH);//Segmento a
  digitalWrite(7, HIGH); //Segmento b
  digitalWrite(10, HIGH); //Segmento c
  digitalWrite(12, HIGH); //Segmento d
  digitalWrite(13, HIGH); //Segmento e
  digitalWrite(5, HIGH); //Segmento f
  digitalWrite(4, HIGH); //Segmento g
  digitalWrite(9, HIGH); //Segmento punto
  delay(1000);
}
```

## 09 Contador

En esta práctica se programó una secuencia numérica en el display de 7 segmentos. El código modifica el estado de cada segmento para mostrar consecutivamente los números 0, 1 y 2, manteniendo cada número visible durante un segundo.

Código de la práctica:

```cpp
// C++ code
//
void setup()
{
  pinMode(13, OUTPUT);	//Segmento e
  pinMode(12, OUTPUT);	//Segmento d
  pinMode(10, OUTPUT);	//Segmento c
  pinMode(9, OUTPUT);	//Segmento punto
  pinMode(7, OUTPUT);	//Segmento b
  pinMode(6, OUTPUT);	//Segmento a
  pinMode(5, OUTPUT);	//Segmento f
  pinMode(4, OUTPUT);	//Segmento g
}

void loop()
{
    // Mostramos el numero 0
  digitalWrite(6, HIGH);//Segmento a
  digitalWrite(7, HIGH); //Segmento b
  digitalWrite(10, HIGH); //Segmento c
  digitalWrite(12, HIGH); //Segmento d
  digitalWrite(13, HIGH); //Segmento e
  digitalWrite(5, HIGH); //Segmento f
  digitalWrite(4, LOW); //Segmento g
  digitalWrite(9, LOW); //Segmento punto
  delay(1000);
  
    // Mostramos el numero 1
  digitalWrite(6, LOW);//Segmento a
  digitalWrite(7, HIGH); //Segmento b
  digitalWrite(10, HIGH); //Segmento c
  digitalWrite(12, LOW); //Segmento d
  digitalWrite(13, LOW); //Segmento e
  digitalWrite(5, LOW); //Segmento f
  digitalWrite(4, LOW); //Segmento g
  digitalWrite(9, LOW); //Segmento punto
  delay(1000);
  
    // Mostramos el numero 2
  digitalWrite(6, HIGH);//Segmento a
  digitalWrite(7, HIGH); //Segmento b
  digitalWrite(10, LOW); //Segmento c
  digitalWrite(12, HIGH); //Segmento d
  digitalWrite(13, HIGH); //Segmento e
  digitalWrite(5, LOW); //Segmento f
  digitalWrite(4, HIGH); //Segmento g
  digitalWrite(9, LOW); //Segmento punto
  delay(1000);
  
}
```

## 10 Entrada digital con botón

Aquí se utilizó un botón como entrada digital y un LED como salida. El Arduino lee directamente el estado del botón en el pin 8 y copia ese valor al LED del pin 13, por lo que el LED responde al estado lógico de la entrada.

Código de la práctica:

```cpp
// C++ code
//

void setup()
{
  pinMode(13, OUTPUT);	//LED
  
  pinMode(8, INPUT);	//BOTON
}

void loop()
{
  digitalWrite(13, digitalRead(8)); //Escribimpos en el LED el valor del BOTON
}
```

## 11 Entrada digital con dos botónes

En esta práctica se amplió el ejercicio anterior utilizando dos botones y dos LEDs. Cada botón controla de manera independiente un LED, permitiendo comprobar cómo el Arduino puede leer varias entradas digitales y actuar sobre distintas salidas al mismo tiempo.

Código de la práctica:

```cpp
// C++ code
//

void setup()
{
  pinMode(13, OUTPUT);	//LED1
  pinMode(8, INPUT);	//BOTON1
  
  pinMode(11, OUTPUT);	//LED2
  pinMode(2, INPUT);	//BOTON2
}

void loop()
{
  
  digitalWrite(13, digitalRead(8)); //Escribimpos en el LED1 el valor del BOTON1
  digitalWrite(11, digitalRead(2)); //Escribimpos en el LED2 el valor del BOTON2
}
```

## 12 Entrada digital con condición

En este ejercicio se agregó una estructura condicional para decidir qué hacer con el LED según el estado del botón. Si la lectura del pin 8 es `HIGH`, el LED se enciende; si la lectura es `LOW`, el programa lo apaga.

Código de la práctica:

```cpp
// C++ code
//

void setup()
{
  pinMode(13, OUTPUT);	//LED
  
  pinMode(8, INPUT);	//BOTON
}

void loop()
{
  
  if (digitalRead(8) == HIGH)		//Pregunta si el boton1 esta activado
  {
    digitalWrite(13, HIGH);			//SI: encendemos el led1
  }
  else if(digitalRead(8) == LOW)	//Pregunta si el boton1 esta desactivado
  {
    digitalWrite(13, LOW);			//SI: apagamos el led1
  }
}
```

## 13 Entrada digital con condición (dos botones)

Esta práctica aplica la misma lógica condicional a dos pares de entrada y salida. Cada botón es evaluado por separado y el programa enciende o apaga el LED correspondiente dependiendo de su estado.

Código de la práctica:

```cpp
// C++ code
//

void setup()
{
  pinMode(13, OUTPUT);	//LED1
  pinMode(8, INPUT);	//BOTON1
  
  pinMode(11, OUTPUT);	//LED2
  pinMode(2, INPUT);	//BOTON2
}

void loop()
{
  
  if (digitalRead(8) == HIGH)		//Pregunta si el boton1 esta activado
  {
    digitalWrite(13, HIGH);			//SI: encendemos el led1
  }
  else if(digitalRead(8) == LOW)	//Pregunta si el boton1 esta desactivado
  {
    digitalWrite(13, LOW);			//SI: apagamos el led1
  }
  
  if (digitalRead(2) == HIGH)		//Pregunta si el boton2 esta activado
  {
    digitalWrite(11, HIGH);			//SI: encendemos el led2
  }
  else if(digitalRead(2) == LOW)	//Pregunta si el boton2 esta desactivado
  {
    digitalWrite(11, LOW);			//SI: apagamos el led2
  }
}
```

## 14 Condición OR con botones

En esta prueba se implementó una condición lógica OR utilizando dos botones. El LED se enciende cuando al menos uno de los dos botones está activado y solamente permanece apagado cuando ambos se encuentran desactivados.

Código de la práctica:

```cpp
// C++ code
//

void setup()
{
  //Inicializamos puertos
  pinMode(13, OUTPUT);	//LED1
  
  pinMode(8, INPUT);	//BOTON1
  pinMode(2, INPUT);	//BOTON2
}

void loop()
  
{
  if (digitalRead(8) == HIGH || digitalRead(2) == HIGH)		//Pregunta si se cumple la condición
  {
    digitalWrite(13, HIGH);			//SI: encendemos el led1
  }
  else	//En caso contrario
  {
    digitalWrite(13, LOW);			//NO: apagamos el led1
  }

}
```

## 15 Condición AND con botones

En este ejercicio se utilizó una condición lógica AND. Para que el LED se encienda es necesario que los dos botones estén activados simultáneamente; si cualquiera de ellos no está presionado, la salida permanece apagada.

Código de la práctica:

```cpp
// C++ code
//

void setup()
{
  //Inicializamos puertos
  pinMode(13, OUTPUT);	//LED1
  
  pinMode(8, INPUT);	//BOTON1
  pinMode(2, INPUT);	//BOTON2
}

void loop()
{
  
  if (digitalRead(8) == HIGH && digitalRead(2) == HIGH)		//Pregunta si se cumple la condición
  {
    digitalWrite(13, HIGH);			//SI: encendemos el led1
  }
  else	//En caso contrario
  {
    digitalWrite(13, LOW);			//NO: apagamos el led1
  }

}
```

## 16 Contador

En esta práctica se creó un contador controlado por un botón y representado mediante cuatro LEDs. Cada pulsación incrementa la variable `cuenta` y enciende un LED adicional. Cuando el valor llega a cinco, el contador regresa a cero y todos los LEDs se apagan para comenzar nuevamente.

Código de la práctica:

```cpp
// C++ code
// CONTADOR

int cuenta = 0;		//Variable que guarda el numero de veces que se ha contado

void setup()
{
  //Inicializamos puertos
  pinMode(13, OUTPUT);	//LED1
  pinMode(12, OUTPUT);	//LED2
  pinMode(11, OUTPUT);	//LED3
  pinMode(10, OUTPUT);	//LED4
  pinMode(2, INPUT);	//BOTON
}

void loop()
{
  if (digitalRead(2) == HIGH)		//Pregunta si el boton esta activado
  {
    cuenta++;
    delay(500);
  }
  if(cuenta >= 5)
  {
    cuenta = 0;
  }
  
  if(cuenta == 0)
  {
  	digitalWrite(13, LOW);
    digitalWrite(12, LOW);
    digitalWrite(11, LOW);
    digitalWrite(10, LOW);
  } 
  else if(cuenta == 1)
  {
  	digitalWrite(13, HIGH);
    digitalWrite(12, LOW);
    digitalWrite(11, LOW);
    digitalWrite(10, LOW);
  } 
  else if(cuenta == 2)
  {
  	digitalWrite(13, HIGH);
    digitalWrite(12, HIGH);
    digitalWrite(11, LOW);
    digitalWrite(10, LOW);
  }
  else if(cuenta == 3)
  {
  	digitalWrite(13, HIGH);
    digitalWrite(12, HIGH);
    digitalWrite(11, HIGH);
    digitalWrite(10, LOW);
  }
  else if(cuenta == 4)
  {
  	digitalWrite(13, HIGH);
    digitalWrite(12, HIGH);
    digitalWrite(11, HIGH);
    digitalWrite(10, HIGH);
  }
}
```

## 17 Inicio Servo

En esta primera prueba con servomotor se utilizó la biblioteca `Servo.h` y se conectó el servo al pin 9. El programa ordena al motor colocarse en una posición de 90°, permitiendo verificar la comunicación entre el Arduino y el servomotor.

Código de la práctica:

```cpp
// C++ code
// Incluímos la librería para poder controlar el servo
#include <Servo.h>

// Declaramos la variable para controlar el servo
Servo servoMotor;

void setup()
{ 
  // Iniciamos el servo para que empiece a trabajar con el pin 9
  servoMotor.attach(9);
}

void loop()
{
  // Desplazamos a la posición 90º
  servoMotor.write(90);
}
```

## 18 Posiciones Servo

En este ejercicio se programó una secuencia automática para el servomotor. El motor se mueve a 0°, después a 90° y finalmente a 180°, esperando un segundo entre cada posición. Al terminar, la secuencia vuelve a comenzar.

Código de la práctica:

```cpp
// C++ code
// Incluímos la librería para poder controlar el servo
#include <Servo.h>

// Declaramos la variable para controlar el servo
Servo servoMotor;

void setup()
{
  // Iniciamos el servo para que empiece a trabajar con el pin 9
  servoMotor.attach(9);
}

void loop()
{
  // Desplazamos a la posición 0º
  servoMotor.write(0);
  // Esperamos 1 segundo
  delay(1000);
  
  // Desplazamos a la posición 90º
  servoMotor.write(90);
  // Esperamos 1 segundo
  delay(1000);
  
  // Desplazamos a la posición 180º
  servoMotor.write(180);
  // Esperamos 1 segundo
  delay(1000);
}
```

## 19 Un servomotor con potenciómetro

En esta práctica el movimiento del servomotor se controló mediante un potenciómetro conectado a la entrada analógica A0. El Arduino lee valores entre 0 y 1023 y utiliza `map()` para convertirlos en un rango de 0° a 180°, de modo que la posición del potenciómetro determina el ángulo del servo.

Código de la práctica:

```cpp
// C++ code
// Incluímos la librería para poder controlar el servo
#include <Servo.h>

// Declaramos la variable para controlar el servo
Servo servoMotor;
int valor;		//variable que almacena la lectura analógica raw
int pos;        //Variable que almacena la posicion del servo

void setup()
{
  // Iniciamos el servo para que empiece a trabajar con el pin 9
  servoMotor.attach(9);
}

void loop()
{
  // leemos del pin A0 valor
  valor = analogRead(A0);
  //Convertimos el valor del potenciometro a una 
  //que entienda el servo
  pos = map(valor, 0, 1023, 0, 180);
  //Mandamos la posicion al servo 
  servoMotor.write(pos);
  // Esperamos 1 segundo
  delay(1000);
}
```

## 20 Dos servomotores con un potenciómetro

En este ejercicio un solo potenciómetro controla dos servomotores al mismo tiempo. La lectura de A0 se transforma a un ángulo de 0° a 180° y esa misma posición se envía a ambos motores, haciendo que se desplacen de forma sincronizada.

Código de la práctica:

```cpp
// C++ code
#include <Servo.h>
int valor;		//variable que almacena la lectura analógica raw
int pos;        //Variable que almacena la posicion del servo


//Le decimos al codigo que va a existir un servo
//llamado my servo
Servo myservo1;
Servo myservo2;

void setup()
{
  //Le decimos al codigo donde esta conectado el servo 1
  myservo1.attach(9);
  //Le decimos al codigo donde esta conectado el servo 2
  myservo2.attach(2);
}

void loop()
{
  // leemos el valor de potenciometro
  valor = analogRead(A0);
  //Convertimos el valor del potenciometro a una 
  //que entienda el servo
  pos = map(valor, 0, 1023, 0, 180);
  //Mandamos la posicion al servo 1
  myservo1.write(pos);
  //Mandamos la posicion al servo 2
  myservo2.write(pos);
  //esperamos un poco para que se mueva
  delay(10);
}
```

## 21 Dos servomotores con dos potenciómetros

En esta práctica se utilizaron dos potenciómetros para controlar dos servomotores de manera independiente. Las entradas A0 y A1 se leen por separado y cada valor se convierte en un ángulo distinto, permitiendo ajustar individualmente la posición de cada motor.

Código de la práctica:

```cpp
// C++ code
#include <Servo.h>
int valor1;		//variable que almacena la 
				//lectura analógica1
int valor2;		//variable que almacena la 
				//lectura analógica2
int pos1;        //Variable que almacena la posicion del servo1
int pos2;        //Variable que almacena la posicion del servo2


//Le decimos al codigo que va a existir un servo
//llamado my servo
Servo myservo1;
Servo myservo2;

void setup()
{
  //Le decimos al codigo donde esta conectado el servo 1
  myservo1.attach(9);
  //Le decimos al codigo donde esta conectado el servo 2
  myservo2.attach(2);
}

void loop()
{
  // leemos el valor de potenciometro1
  valor1 = analogRead(A0);
  // leemos el valor de potenciometro2
  valor2 = analogRead(A1);
  //Convertimos el valor del potenciometro a una 
  //que entienda el servo
  pos1 = map(valor1, 0, 1023, 0, 180);
  pos2 = map(valor2, 0, 1023, 0, 180);
  //Mandamos la posicion al servo 1
  myservo1.write(pos1);
  //Mandamos la posicion al servo 2
  myservo2.write(pos2);
  //esperamos un poco para que se mueva
  delay(10);
}
```

## 22 Servomotor con fuente externa

En esta última práctica se trabajó con servomotores alimentados mediante una fuente externa. El Arduino continúa enviando las señales de control a los motores, mientras que la alimentación externa proporciona la energía necesaria para su movimiento. Para que el sistema funcione correctamente, la tierra de la fuente y la del Arduino deben compartir una referencia común.

Código de la práctica:

```cpp
// C++ code
#include <Servo.h>
int valor;		//variable que almacena la lectura analógica raw
int pos;        //Variable que almacena la posicion del servo


//Le decimos al codigo que va a existir un servo
//llamado my servo
Servo myservo1;
Servo myservo2;

void setup()
{
  //Le decimos al codigo donde esta conectado el servo 1
  myservo1.attach(9);
  //Le decimos al codigo donde esta conectado el servo 2
  myservo2.attach(2);
}

void loop()
{
  // leemos el valor de potenciometro
  valor = analogRead(A0);
  //Convertimos el valor del potenciometro a una 
  //que entienda el servo
  pos = map(valor, 0, 1023, 0, 180);
  //Mandamos la posicion al servo 1
  myservo1.write(pos);
  //Mandamos la posicion al servo 2
  myservo2.write(pos);
  //esperamos un poco para que se mueva
  delay(10);
}
```


# Videos de las prácticas de Arduino

<div id="arduino-videos-fullhd">
<p>La selección contiene <strong>21 videos MP4: 19 grabaciones distintas y únicamente 2 reutilizadas</strong>, para los ejercicios 14 y 15. Se organiza en 10 videos del bloque inicial (00–09), 6 videos disponibles del bloque de entradas y condiciones (10–16) y 5 videos de servomotores (17–21). <strong>El ejercicio 16 es el contador de LEDs y su video 16 es un archivo diferente, no una tercera repetición</strong>. Queda pendiente comprobar la asociación exacta de una grabación del bloque 10–16; el ejercicio 22 de fuente externa no se grabó.</p>
<p>Los reproductores se activan cuando estén subidos los archivos MP4 correspondientes. Los videos se cargan solo al reproducirlos para reducir el tiempo de apertura de la página.</p>
<style>
#arduino-videos-fullhd .av-group{border:1px solid #d8e1e7;border-radius:12px;margin:18px 0;overflow:hidden;background:#fff}
#arduino-videos-fullhd .av-group summary{padding:16px;font-weight:700;background:#f1f6f8;cursor:pointer}
#arduino-videos-fullhd .av-group>p{margin:15px 18px;color:#52636b}
#arduino-videos-fullhd .av-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,280px),1fr));gap:16px;padding:12px 16px 18px}
#arduino-videos-fullhd .av-card{border:1px solid #dae1e7;border-radius:11px;overflow:hidden;background:white}
#arduino-videos-fullhd .av-head{display:flex;justify-content:space-between;align-items:center;gap:8px;padding:12px;color:#233d4b}
#arduino-videos-fullhd .av-head small{font-size:.75rem;color:#6b7680}
#arduino-videos-fullhd .av-stage{display:flex;align-items:center;justify-content:center;min-height:180px;background:#101820}
#arduino-videos-fullhd .av-stage video{width:100%;height:auto;aspect-ratio:16/9;max-height:390px;object-fit:contain;background:#101820}
#arduino-videos-fullhd .av-stage video.portrait{aspect-ratio:9/16;max-width:240px}
#arduino-videos-fullhd .av-stage video[hidden],#arduino-videos-fullhd .av-stage .av-pending[hidden]{display:none}
#arduino-videos-fullhd .av-pending{padding:24px 16px;text-align:center;font-size:.85rem;color:#d0dce5}
#arduino-videos-fullhd .av-pending code{color:#e6f0f5;background:transparent}
#arduino-videos-fullhd .av-card>a{display:block;padding:10px 12px;font-size:.82rem;color:#17648d}
@media(max-width:650px){#arduino-videos-fullhd .av-grid{grid-template-columns:1fr}}
</style>

<details class="av-group" open><summary>Bloque 1 · Ejercicios 00–09 · 10 videos</summary><p>Diez posiciones para las prácticas iniciales de Arduino, LED, display y contador.</p><div class="av-grid">
<article class="av-card" data-arduino-video>
<div class="av-head"><strong>Video 01</strong><small>1080p · H.264</small></div>
<div class="av-stage"><p class="av-pending">Archivo pendiente de subir: <code>arduino-01.mp4</code></p>
<video controls playsinline preload="none" class="" aria-label="Video 01 de Arduino" hidden><source src="{{ '/assets/videos/arduino/arduino-01.mp4' | relative_url }}" type="video/mp4"></video></div>
<a href="{{ '/assets/videos/arduino/arduino-01.mp4' | relative_url }}" target="_blank" rel="noopener">Abrir video 01</a>
</article>
<article class="av-card" data-arduino-video>
<div class="av-head"><strong>Video 02</strong><small>1080p · H.264</small></div>
<div class="av-stage"><p class="av-pending">Archivo pendiente de subir: <code>arduino-02.mp4</code></p>
<video controls playsinline preload="none" class="" aria-label="Video 02 de Arduino" hidden><source src="{{ '/assets/videos/arduino/arduino-02.mp4' | relative_url }}" type="video/mp4"></video></div>
<a href="{{ '/assets/videos/arduino/arduino-02.mp4' | relative_url }}" target="_blank" rel="noopener">Abrir video 02</a>
</article>
<article class="av-card" data-arduino-video>
<div class="av-head"><strong>Video 03</strong><small>1080p · H.264</small></div>
<div class="av-stage"><p class="av-pending">Archivo pendiente de subir: <code>arduino-03.mp4</code></p>
<video controls playsinline preload="none" class="" aria-label="Video 03 de Arduino" hidden><source src="{{ '/assets/videos/arduino/arduino-03.mp4' | relative_url }}" type="video/mp4"></video></div>
<a href="{{ '/assets/videos/arduino/arduino-03.mp4' | relative_url }}" target="_blank" rel="noopener">Abrir video 03</a>
</article>
<article class="av-card" data-arduino-video>
<div class="av-head"><strong>Video 04</strong><small>1080p · H.264</small></div>
<div class="av-stage"><p class="av-pending">Archivo pendiente de subir: <code>arduino-04(1).mp4</code></p>
<video controls playsinline preload="none" class="" aria-label="Video 04 de Arduino" hidden><source src="{{ '/assets/videos/arduino/arduino-04(1).mp4' | relative_url }}" type="video/mp4"></video></div>
<a href="{{ '/assets/videos/arduino/arduino-04(1).mp4' | relative_url }}" target="_blank" rel="noopener">Abrir video 04</a>
</article>
<article class="av-card" data-arduino-video>
<div class="av-head"><strong>Ejercicio 08 · Display de 7 segmentos</strong><small>1080p · H.264</small></div>
<div class="av-stage"><p class="av-pending">Archivo pendiente de subir: <code>arduino-05(1).mp4</code></p>
<video controls playsinline preload="none" class="portrait" aria-label="Video 05 de Arduino" hidden><source src="{{ '/assets/videos/arduino/arduino-05(1).mp4' | relative_url }}" type="video/mp4"></video></div>
<a href="{{ '/assets/videos/arduino/arduino-05(1).mp4' | relative_url }}" target="_blank" rel="noopener">Abrir video 05</a>
</article>
<article class="av-card" data-arduino-video>
<div class="av-head"><strong>Video 06</strong><small>1080p · H.264</small></div>
<div class="av-stage"><p class="av-pending">Archivo pendiente de subir: <code>arduino-06(1).mp4</code></p>
<video controls playsinline preload="none" class="portrait" aria-label="Video 06 de Arduino" hidden><source src="{{ '/assets/videos/arduino/arduino-06(1).mp4' | relative_url }}" type="video/mp4"></video></div>
<a href="{{ '/assets/videos/arduino/arduino-06(1).mp4' | relative_url }}" target="_blank" rel="noopener">Abrir video 06</a>
</article>
<article class="av-card" data-arduino-video>
<div class="av-head"><strong>Video 07</strong><small>1080p · H.264</small></div>
<div class="av-stage"><p class="av-pending">Archivo pendiente de subir: <code>arduino-07(1).mp4</code></p>
<video controls playsinline preload="none" class="portrait" aria-label="Video 07 de Arduino" hidden><source src="{{ '/assets/videos/arduino/arduino-07(1).mp4' | relative_url }}" type="video/mp4"></video></div>
<a href="{{ '/assets/videos/arduino/arduino-07(1).mp4' | relative_url }}" target="_blank" rel="noopener">Abrir video 07</a>
</article>
<article class="av-card" data-arduino-video>
<div class="av-head"><strong>Video 08</strong><small>1080p · H.264</small></div>
<div class="av-stage"><p class="av-pending">Archivo pendiente de subir: <code>arduino-08(1).mp4</code></p>
<video controls playsinline preload="none" class="portrait" aria-label="Video 08 de Arduino" hidden><source src="{{ '/assets/videos/arduino/arduino-08(1).mp4' | relative_url }}" type="video/mp4"></video></div>
<a href="{{ '/assets/videos/arduino/arduino-08(1).mp4' | relative_url }}" target="_blank" rel="noopener">Abrir video 08</a>
</article>
<article class="av-card" data-arduino-video>
<div class="av-head"><strong>Video 09</strong><small>1080p · H.264</small></div>
<div class="av-stage"><p class="av-pending">Archivo pendiente de subir: <code>arduino-09(1).mp4</code></p>
<video controls playsinline preload="none" class="" aria-label="Video 09 de Arduino" hidden><source src="{{ '/assets/videos/arduino/arduino-09(1).mp4' | relative_url }}" type="video/mp4"></video></div>
<a href="{{ '/assets/videos/arduino/arduino-09(1).mp4' | relative_url }}" target="_blank" rel="noopener">Abrir video 09</a>
</article>
<article class="av-card" data-arduino-video>
<div class="av-head"><strong>Video 10</strong><small>1080p · H.264</small></div>
<div class="av-stage"><p class="av-pending">Archivo pendiente de subir: <code>arduino-10(1).mp4</code></p>
<video controls playsinline preload="none" class="" aria-label="Video 10 de Arduino" hidden><source src="{{ '/assets/videos/arduino/arduino-10(1).mp4' | relative_url }}" type="video/mp4"></video></div>
<a href="{{ '/assets/videos/arduino/arduino-10(1).mp4' | relative_url }}" target="_blank" rel="noopener">Abrir video 10</a>
</article>
</div></details>

<details class="av-group"><summary>Bloque 2 · Entradas digitales y condiciones (ejercicios 10–16) · 6 videos</summary><p>Ejercicios 10, 11, 12 y 13: entradas digitales; 14 y 15: condiciones con videos reutilizados; 16: contador de LEDs. Se reservó un espacio para vincular correctamente el video del contador sin añadir una tercera copia de las condiciones.</p><div class="av-grid">
<article class="av-card" data-arduino-video>
<div class="av-head"><strong>Video 11</strong><small>1080p · H.264</small></div>
<div class="av-stage"><p class="av-pending">Archivo pendiente de subir: <code>arduino-11(1).mp4</code></p>
<video controls playsinline preload="none" class="" aria-label="Video 11 de Arduino" hidden><source src="{{ '/assets/videos/arduino/arduino-11(1).mp4' | relative_url }}" type="video/mp4"></video></div>
<a href="{{ '/assets/videos/arduino/arduino-11(1).mp4' | relative_url }}" target="_blank" rel="noopener">Abrir video 11</a>
</article>
<article class="av-card" data-arduino-video>
<div class="av-head"><strong>Video 12</strong><small>1080p · H.264</small></div>
<div class="av-stage"><p class="av-pending">Archivo pendiente de subir: <code>arduino-12(1).mp4</code></p>
<video controls playsinline preload="none" class="" aria-label="Video 12 de Arduino" hidden><source src="{{ '/assets/videos/arduino/arduino-12(1).mp4' | relative_url }}" type="video/mp4"></video></div>
<a href="{{ '/assets/videos/arduino/arduino-12(1).mp4' | relative_url }}" target="_blank" rel="noopener">Abrir video 12</a>
</article>
<article class="av-card" data-arduino-video>
<div class="av-head"><strong>Video 13</strong><small>1080p · H.264</small></div>
<div class="av-stage"><p class="av-pending">Archivo pendiente de subir: <code>arduino-13(1).mp4</code></p>
<video controls playsinline preload="none" class="" aria-label="Video 13 de Arduino" hidden><source src="{{ '/assets/videos/arduino/arduino-13(1).mp4' | relative_url }}" type="video/mp4"></video></div>
<a href="{{ '/assets/videos/arduino/arduino-13(1).mp4' | relative_url }}" target="_blank" rel="noopener">Abrir video 13</a>
</article>
<article class="av-card" data-arduino-video>
<div class="av-head"><strong>Ejercicio 14 · condición (video reutilizado)</strong><small>Repetición · 1080p</small></div>
<div class="av-stage"><p class="av-pending">Archivo pendiente de subir: <code>arduino-14(1).mp4</code></p>
<video controls playsinline preload="none" class="" aria-label="Video 14 de Arduino" hidden><source src="{{ '/assets/videos/arduino/arduino-14(1).mp4' | relative_url }}" type="video/mp4"></video></div>
<a href="{{ '/assets/videos/arduino/arduino-14(1).mp4' | relative_url }}" target="_blank" rel="noopener">Abrir video 14</a>
</article>
<article class="av-card" data-arduino-video>
<div class="av-head"><strong>Ejercicio 15 · condición (video reutilizado)</strong><small>Repetición · 1080p</small></div>
<div class="av-stage"><p class="av-pending">Archivo pendiente de subir: <code>arduino-15(1).mp4</code></p>
<video controls playsinline preload="none" class="" aria-label="Video 15 de Arduino" hidden><source src="{{ '/assets/videos/arduino/arduino-15(1).mp4' | relative_url }}" type="video/mp4"></video></div>
<a href="{{ '/assets/videos/arduino/arduino-15(1).mp4' | relative_url }}" target="_blank" rel="noopener">Abrir video 15</a>
</article>
<article class="av-card" data-arduino-video>
<div class="av-head"><strong>Ejercicio 16 · contador de LEDs (verificar grabación)</strong><small>Video original · 1080p</small></div>
<div class="av-stage"><p class="av-pending">Archivo pendiente de subir: <code>arduino-16(1).mp4</code></p>
<video controls playsinline preload="none" class="" aria-label="Video 16 de Arduino" hidden><source src="{{ '/assets/videos/arduino/arduino-16(1).mp4' | relative_url }}" type="video/mp4"></video></div>
<a href="{{ '/assets/videos/arduino/arduino-16(1).mp4' | relative_url }}" target="_blank" rel="noopener">Abrir video 16</a>
</article>
</div></details>

<details class="av-group"><summary>Bloque 3 · Ejercicios 17–21 · 5 videos grabados</summary><p>Cinco grabaciones de servomotores y potenciómetros. La práctica con fuente externa no fue grabada y se agregará posteriormente.</p><div class="av-grid">
<article class="av-card" data-arduino-video>
<div class="av-head"><strong>Ejercicio 17 · Inicio Servo</strong><small>1080p · H.264</small></div>
<div class="av-stage"><p class="av-pending">Archivo pendiente de subir: <code>arduino-17(1).mp4</code></p>
<video controls playsinline preload="none" class="" aria-label="Video 17 de Arduino" hidden><source src="{{ '/assets/videos/arduino/arduino-17(1).mp4' | relative_url }}" type="video/mp4"></video></div>
<a href="{{ '/assets/videos/arduino/arduino-17(1).mp4' | relative_url }}" target="_blank" rel="noopener">Abrir video 18</a>
</article>
<article class="av-card" data-arduino-video>
<div class="av-head"><strong>Ejercicio 18 · Posiciones Servo</strong><small>1080p · H.264</small></div>
<div class="av-stage"><p class="av-pending">Archivo pendiente de subir: <code>arduino-18(1).mp4</code></p>
<video controls playsinline preload="none" class="" aria-label="Video 18 de Arduino" hidden><source src="{{ '/assets/videos/arduino/arduino-18(1).mp4' | relative_url }}" type="video/mp4"></video></div>
<a href="{{ '/assets/videos/arduino/arduino-18(1).mp4' | relative_url }}" target="_blank" rel="noopener">Abrir video 19</a>
</article>
<article class="av-card" data-arduino-video>
<div class="av-head"><strong>Ejercicio 19 · Un servo con potenciómetro</strong><small>1080p · H.264</small></div>
<div class="av-stage"><p class="av-pending">Archivo pendiente de subir: <code>arduino-19(1).mp4</code></p>
<video controls playsinline preload="none" class="" aria-label="Video 19 de Arduino" hidden><source src="{{ '/assets/videos/arduino/arduino-19(1).mp4' | relative_url }}" type="video/mp4"></video></div>
<a href="{{ '/assets/videos/arduino/arduino-19(1).mp4' | relative_url }}" target="_blank" rel="noopener">Abrir video 20</a>
</article>
<article class="av-card" data-arduino-video>
<div class="av-head"><strong>Ejercicio 20 · Dos servos y un potenciómetro</strong><small>1080p · H.264</small></div>
<div class="av-stage"><p class="av-pending">Archivo pendiente de subir: <code>arduino-20(1).mp4</code></p>
<video controls playsinline preload="none" class="" aria-label="Video 20 de Arduino" hidden><source src="{{ '/assets/videos/arduino/arduino-20(1).mp4' | relative_url }}" type="video/mp4"></video></div>
<a href="{{ '/assets/videos/arduino/arduino-20(1).mp4' | relative_url }}" target="_blank" rel="noopener">Abrir video 21</a>
</article>
<article class="av-card" data-arduino-video>
<div class="av-head"><strong>Ejercicio 21 · Dos servos y dos potenciómetros</strong><small>1080p · H.264</small></div>
<div class="av-stage"><p class="av-pending">Archivo pendiente de subir: <code>arduino-21(1).mp4</code></p>
<video controls playsinline preload="none" class="" aria-label="Video 21 de Arduino" hidden><source src="{{ '/assets/videos/arduino/arduino-21(1).mp4' | relative_url }}" type="video/mp4"></video></div>
<a href="{{ '/assets/videos/arduino/arduino-21(1).mp4' | relative_url }}" target="_blank" rel="noopener">Abrir video 22</a>
</article>
</div></details>

<p><em>Importante:</em> los números de video son identificadores de archivo y no prueban por sí solos una correspondencia uno a uno con las prácticas. Se conservaron las grabaciones originales; las repeticiones se indican expresamente.</p>
</div>
<script>
(function(){
  var rawBase='https://raw.githubusercontent.com/leogarciacont/portafolio-leo/main/assets/videos/arduino/';
  document.querySelectorAll('#arduino-videos-fullhd [data-arduino-video]').forEach(function(card){
    var video=card.querySelector('video');
    var note=card.querySelector('.av-pending');
    var source=video&&video.querySelector('source');
    var link=card.querySelector('a[href]');
    if(!source)return;
    var publishedUrl=source.src;
    var match=publishedUrl.match(/arduino-\d{2}(?:\(1\))?\.mp4/);
    if(!match)return;
    var filename=match[0];
    function reveal(){
      note.hidden=true;
      video.hidden=false;
    }
    function fallback(){
      var originalUrl=rawBase+filename;
      source.src=originalUrl;
      if(link)link.href=originalUrl;
      video.preload='metadata';
      video.addEventListener('loadedmetadata',reveal,{once:true});
      video.addEventListener('error',function(){
        video.hidden=true;
        note.hidden=false;
        note.textContent='No se puede cargar '+filename+'. Comprueba si ya está en GitHub.';
      },{once:true});
      video.load();
    }
    fetch(publishedUrl,{method:'HEAD',cache:'no-store'}).then(function(response){
      if(response.ok)reveal();
      else fallback();
    }).catch(fallback);
  });
})();
</script>

## Concluisón

A lo largo de estas prácticas se trabajó de forma progresiva con las funciones principales del Arduino UNO. Primero se utilizaron salidas digitales para controlar LEDs y un display de 7 segmentos; después se incorporaron botones como entradas y condiciones lógicas para tomar decisiones dentro del programa. Finalmente se trabajó con servomotores, potenciómetros y alimentación externa.

El conjunto de ejercicios permitió relacionar la programación con el comportamiento físico de los circuitos. También ayudó a comprender mejor la distribución de pines, la lectura de señales digitales y analógicas, el uso de estructuras condicionales y el control de actuadores. Estas bases son útiles para desarrollar proyectos posteriores de electrónica, automatización y mecatrónica.

