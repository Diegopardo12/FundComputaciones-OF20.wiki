Ejemplo 3.7 <br/> <p>Diseñar un algoritmo para calcular el área de un triángulo</p>
INICIO   
   //Declaración de Variables<br/>
<p>valor_bas , valor_alt , Area_tri i,(1-n) </p>

   //Inicialización de Variables.<br/>
valor_bas<-0,valor_alt<-0,Area_tri<-0

   //Entrada de datos<br/>


<<"Ingresar el valor de la base del triangulo:"
>>valor_bas
<<"Ingresar el valor de la altura del triangulo:"<br/>
>>valor_alt<br/>
 Area_tri<-(valor_bas*valor_alt)/2<br/>
<<"El area del triangulo es:" + Area_tri.<br/>
FIN


Ejemplo 3.8:Cálculo de la longitud de una circunferencia de radio r.
 INICIO
//Declaración de Variables
 valor_rad, d[1-n], pi, d[1-n], long_cir, d[1-n]

  //Inicialización de Variables
valor_rad<-0, pi<-3.1416, long_cir<-0

  //Entrada de datos

<<"Ingrese el radio de la circunferencia:"
>>valor_rad.
long_cir<-2*pi*valor_rad
<<"La longitud de la circunferencia es:" + long_cir.
FIN





Ejemplo 3.9 Cálculo del volumen de un cono
INICIO
 //Declaración de Variables
val_gene, d[1-n], valor_rad, d[1-n], pi, d[1-n], alt_cono, d[1-n], valor_vol, d[1-n]

//Inicialización de Variables
val_gen<-0, valor_rad<-0, pi<-3.1416, alt_cono<-0, valor_vol<-0

 //Entrada de datos
 <<"Ingresar el valor de la generatriz:"
 >>valor_gen
 <<"Ingresar el valor del radio:"
 >>valor_rad
 alt_cono<- Raiz cuadrada(valor_gen*valor_gen-valor_rad*valor_gen)
valor_vol<-(pi*valor_rad*valor_rad*alt_cono)/3
<<"El volumen del cono es:" + valor_vol.
FIN






Ejemplo 3.10 Número total de conexiones entre los servidores de una red
INICIO
  //Declaración de variables
   conj_ser, d[0-n];num_conex, d[0-n]

//Inicialización de variables

conj_ser<-0, num_conex<-0

<<"Ingresar el valor del Numero de servidores"

>>conj_ser

<<"Ingresar el valor de Numero total de conexión"

>>num_conex

num_conex<-conj_ser*(nconj_ser-1)/2

<<"Existe un número total de conexión:", + num_conex

FIN



3.11: CÁLCULO DE LA RESISTENCIA TOTAL DE UN CIRCUITO EN PARALELO.
INICIO

//Declaración de variables

Resis_1, d[0-n]

Resis_2, d[0-n]

Resis_Totl, d[0-n]

//Inicialización de variables

Resis_1<-0, Resis_2<-0, Resis_Totl<-0

<<"Ingresar el valor de la resistencia 1"
>>Resis_1

<<"Ingresar el valor de la resistencia 2"

>>Resis_2

//Proceso

Resis_Totl<-1/((1/Resis_1)+(1/Resis_2)

//Salida

<<"Para un circuito con dos resistores:",

+ Resis_1, + Resis_2,

<<"conectando en paralelo, la resistencia total es igual a:",

+ Resis_Totl

FIN

3.13: ÁREA DEL TRAPECIO CIRCULAR
INICIO

//Declaración de variables

Radio_may, d[0-n]

radio_men, d[0-n]

valor_area<- d,[0-n]

pi, d[0-n]

amplit, d[0-n] 
//Inicialización de variables

Radio_may<-0, radio_men<-0, pi<-3,1416, valor_area<-0, amplit<-0

<<"Ingresar el valor del radio mayor"

>>Radio_may

<<"Ingresar el valor del radio menor"

>>radio_men

<<"Ingresa el valor de la amplitud"

>>amplit

valor_area<-(pi*(Radio_may-radio_men)*amplit)/360

//Salida

<<"Para un trapecio de radio mayor y de radio menor iguales a:", + Radio_may, + radio_men

<<"Si el trapecio tiene una amplitud en grados de:", + amplit

<<"El área del trapecio circulr es igual a:", + valor_area

3.14: CÁLCULO DEL VALOR PRESENTE
INICIO

//Declaración de variables

capit, d[0-n]

t, d[0-n]

n, d[0-n]

invert, d[0-n]

Valor_Pres, d[0-n]

//Inicialización de variables

capit<-0, t<-7/100, n<-0, invert<-0, Valor_Pres<-0

<<"Ingresar el valor del capital"

>>capit

<<"Ingresar el valor de los números de años

>>invert

//Proceso

Valor_Pres<- capit/(1+t)^invert

//Salida

<<"El valor presente de la inversión es:", + Valor_Pres

FIN

3.15: MÉTODO DE CIFRAMIENTO DEL CESAR.
INICIO

//Declaración de variables

d, d[0-n]

n, d[0-n]

c, d[0-n]

//Inicialización de variables

d<-0, n<-0, c<-3,1416

<<"Ingresar el valor del dígitos a descifrar"

>>d

<<"Ingresar el valor del desplazamiento"

>>d

c<-(d + n) mod10

<<"El dígito de entrada:", + d

<<Cifrado con el método del César con un desplazamiento:", + d

<<<"El dígito cifrado es igual a:", + c.
FIN