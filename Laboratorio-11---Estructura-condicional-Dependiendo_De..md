### UNIVERSIDAD TÉCNICA PARTICULAR DE LOJA.
**NOMBRE:** Diego Alejandro Pardo Alberca.<br/>
**FECHA:** Loja,14 de octubre de 2019<br/>
**PARALELO:** A<br/>
**MATERIA:** Fundamentos Computacionales.<br/>
**TEMA:**  Estructura condicional Dependiendo_De.<br/>
**Ejercicio 1:**

**Se desea realizar una miniespecificación que escriba los nombres de los días de la semana en función del valor de una variable DIA introducida por teclado.** 

 
INICIO

dia i(0-n)

dia<-0

<<"Ingrese un numero del 1 al 7 para indicar que dia de la semana quiere que se presente en pantalla"

>>dia

DependiendoDe(dia)

Opcion 1:

<<"Lunes"

Fin_O1

Opcion 2:

<<"Martes"

Fin_O2

Opcion 3:

<<"Miercoles"

Fin_O3

Opcion 4:

<<"Jueves"

Fin_O4

Opcion 5:

<<"Viernes"

Fin_O5

Opcion 6:

<<"Sabado"

Fin_O6

Opcion 7:

<<"Domingo"

Fin_O7

Default:

<<"El numero ingresado esta fuera del rango establecido"

Fin_DependiendoDe

FIN

**Ejercicio 2:**

**Realice una miniespecificación que permitan determinar qué paquete se puede comprar una persona con el dinero que recibirá en diciembre, considerando lo siguiente:**

**Paquete A. Si recibe $50,000 o más se comprará una televisión, un modular, tres pares de zapatos, cinco camisas y cinco pantalones.**

**Paquete B. Si recibe menos de $50,000 pero más (o igual) de $20,000, se comprará una grabadora, tres pares de zapatos, cinco camisas y cinco pantalones.**

**Paquete C. Si recibe menos de $20,000 pero más (o igual) de $10,000, se comprará dos pares de zapatos, tres camisas y tres pantalones.**

**Paquete D. Si recibe menos de $10,000, se tendrá que conformar con un par de zapatos, dos camisas y dos pantalones.**

Inicio

dinero d(0-n)

dinero<-0

<<"Ingrese la cantidad de dinero para las compras"

>>dinero

Si(dinero>=50000)

<<"Con ",+dinero " podra comprar el paquete A que consiste en: una televisión, un modular, tres pares de zapatos, cinco camisas y cinco pantalones"

SiNo

Si(dinero>=20000 && dinero<50000)

<<"Con ",+dinero " podra comprar el paquete B que consiste en: una grabadora, tres pares de zapatos, cinco camisas y cinco pantalones"

SiNo

Si(dinero>=10000 && dinero<20000)

<<"Con ",+dinero " podra comprar el paquete C que consiste en: dos pares de zapatos, tres camisas y tres pantalones"

SiNo

Si(dinero<10000)

<<"Con ",+dinero "podra comprar el paquete D que consiste en: un par de zapatos, dos camisas y dos pantalones."

Fin_si

Fin_si

Fin_si

Fin_si

FIN