# SENSOR DE TEMPERATURA 

Los sensores de temperatura se utilizan para medir la temperatura del entorno. Los parámetros son: 
* Sensibilidad:  cantidad mínima que el sensor será capaz de medir y por lo tanto, modificará la salida.
* Rango de valores: son los valores máximo y mínimo que es capaz de medir el sensor. En nuestro caso tendremos una temperatura mínima y una temperatura máxima. 
* Precisión: es el error que se produce entre el valor real y el valor obtenido. 
* Resolución: Será el cambio mínimo detectable en la señal de salida. En nuestro caso, dependerá de la resolución de la entrada  
* Tiempo de respuesta: Tiempo necesario para que cuando se produzca un cambio en la entrada este produzca un cambio en la salida. Se mide %. 
* Offset: Es un factor de corrección que debemos de tener en cuenta a la hora de hacer nuestros cálculos. Se podría definir como error de cero.

_En nuestro caso utilizaremos sensores de temperatura del tipo: Sensor temperatura Arduino LM35. Este modelo esta calibrado en grados Celsius, por lo que no hace falta hacer conversiones. Solo se pueden medir temperaturas entre 2ºC y 150ºC, pero para nuestro proyecto es suficiente. Cabe decir que para este sensor necesitaríamos suministrarle un voltaje negativo._ 

### Leer el sensor en arduino
![](https://programarfacil.com/wp-content/uploads/2015/09/temperatura-lm35.png)

`// Declaracion de variables globales 

float tempC; // Variable para almacenar el valor obtenido del sensor (0 a 1023) 

int pinLM35 = 0; // Variable del pin de entrada del sensor (A0) 

 

void setup() { 

  // Cambiamos referencia de las entradas analógicas 

  analogReference(INTERNAL); 

   

  // Configuramos el puerto serial a 9600 bps 

  Serial.begin(9600); 

} 

  

void loop() { 

  // Con analogRead leemos el sensor, recuerda que es un valor de 0 a 1023 

  tempC = analogRead(pinLM35);  

    

  // Calculamos la temperatura con la fórmula 

  tempC = (1.1 * tempC * 100.0)/1024.0;  

  

  // Envia el dato al puerto serial 

  Serial.print(tempC); 

  // Salto de línea 

  Serial.print("\n"); 

   

  // Esperamos un tiempo para repetir el loop 

  delay(1000); 

}`




# MOTOTORES

 En nuestro caso utilizaremos dos servomotores genéricos, ya que un solo servomotor
tiene un rango de movimiento de entre 0º a 180º y no podría dar una vuelta entera. Los
servomotores constituyen un mejor desempeño y precisión frente a accionamientos
mediante convertidores de frecuencia, ya que éstos no nos proporcionan control de
posición y resultan poco efectivos en bajas velocidades. Los servos se admiten una
tensión de alimentación entre 4,8V a 7,2V, siendo el valor más adecuado es 6V. Con
tensiones inferiores el motor tiene menos fuerza y velocidad. Con tensiones superiores a
6,5V los servos empiezan a oscilar demasiado, lo cual los hace poco útiles.


### Leer el motor en Arduino

#include&lt;Servo.h&gt;



//Creamos los objetos servo

Servo servo;

Servo servo2;


int enviado; //Aqui enviamos el numero completo

int num; //Numero del servo

int posicion; //Posicion del servo


void setup()

{

//Inicializamos los Servos

servo.attach(9);

servo2.attach(10);


//Inicializamos la comunicacion por Serial

Serial.begin(9600);

}


void loop()

}

if(Serial.available() &gt;= 1)

{

/*

1- Leer un numero entero por serial

2- Calculamos su modulo por 10 (sera el numero del motor)

3- Dividir el entero inicial por 10

4- Lo que quede, sera la posicion del motor

*/

enviado = Serial.parseInt();

num = enviado%10;

enviado = enviado/10;

posicion = enviado;


//Hora de mover los servos!

if(num == 1)

{

servo.write(posicion);

}

else if(num == 2)

{

servo2.write(posicion);

}

}

}
