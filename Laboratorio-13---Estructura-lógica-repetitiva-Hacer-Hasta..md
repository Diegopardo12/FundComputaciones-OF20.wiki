## UNIVERSIDAD TÉCNICA PARTICULAR DE LOJA.
**NOMBRE:** Diego Alejandro Pardo Alberca.
**PARALELO:** A<br/>
**FECHA:** Loja, 25 de noviembre de 2019.<br/>
**Tema:** Estructura Lógica repetitiva Mientras que.<br/>


### Desarrollar la miniespecificación y prueba de escritorio de los siguientes ejercicios utilice la estructuras Hacer-Hasta: 
### * Diseñe una miniespecificación que dé como salida todos los números pares del 2 al 100. Presentar cada número.
Inicio

numer, lim i(o-n)

numer<-0, lim<-0

<<"Ingrese el limite"

lim

<<"Ingrese un numero"

numer

hacer

numer<- numer+2

<<"El numero es", +numer 
hasta(numer<lim)
Fin
### * Diseñe una miniespecificación  que dé como salida número en orden invertido del 25 al 0. Presentar cada número.
Inicio

num, i (0-n)

num <-25

hacer

num <-num-1

"Los numeros invertidos son", + num 
hasta (num <= num) && (num> = 0) 

Fin
### * Diseñe una miniespecificación para Encontrar el número mayor de N números que ingrese el usuario.
Inicio 
num, c, mult_5, i(0-n) v_alt, v_menor; i(0-n)

<<"Ingrese el numero de valores que desea calcular: "

>>n

hacer
<<"Ingrese el valor del numero: " 
>>valores

Para(valores%5==0)hacer

    mult_5= mult_5+1;

Fin_para    
Si(valores > v_alt)entonces        
    v_alt = valores;
Fin_Si
si(valores < v_menor)entonces
            
    v_menor = valores
Fin_si
suma = suma + valores 
hasta(c = 1;c <= n; c++)
Fin.
### * Diseñe una miniespecificación para resolver lo siguiente: Un vendedor ha realizado N ventas y desea saber cuántas fueron por 10,000 o menos, cuántas fueron por más de 10,000 pero por menos de 20,000, y cuánto fue el monto de las ventas de cada una y el monto global. Realice un algoritmo para determinar los totales.
Inicio  
ventas, lim, cont, vent, ve, mont i(o-n)

ventas<-0, lim<-0, cont<-1, vent<-0, ven<-0, mont<-0

<<"Ingrese el limite"

>>lim

hasta
<<"Ingrese el monto de venta 
>>ventas

Si (ventas<= 10000) entonces

vent <- vent + vent

mont <- ventas + mont

<<"El numero de ventas menor a 10000 es: ",+vent

Sino Si (ventas > 10000)&&(ventas < 20000) entonces

 ven <- ven + ven 

 mont <- ventas + mont

<<"El numero de ventas por más de 10,000 pero por menos de 20,000 ",+ve
Fin_Si

Fin_Si
cont<-cont + 1

<<"El numero es", +num 
hasta(cont<lim) 

mont <- ventas + mont "El monto total de las ventas es: ",+mont

Fin
### * Realice una miniespecificación para leer las calificaciones de N alumnos y de- termine el número de aprobados y reprobados.
Inicio
alumnos,alum_repro,alum_apro,c i(0-n)
califica d(0-n)
alumnos <-0, alum_repro <- 0 , alum_apro <- 0 , califica <- 0
<<"Ingrese la cantidad de alumnos a categorisar:"

alumnos

hacer
<<"Ingrese la calificacion"

califica

si(califica < 7)entonces
alum_repro <- alum_repro + 1
<<"La cantidad de alumnos reprobados es: ", alum_repro
Sino
Si(califica >= 7)entonces
alum_apro <- alum_apro + 1
<<"La cantidad de alumnos aprobados es: ", alum_apro
Fin_si
Fin_si
cont <- cont + 1
hasta(c < alumnos)
Fin.
 