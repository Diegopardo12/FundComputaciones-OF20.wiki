
## Universidad Tecnica Particular de Loja.
NOMBRE: Diego Alejandro Pardo Alberca.<br/>
FECHA: Loja,05 de octubre de 2019.<br/>
PARALELO: A.<br/>
ASIGNATURA: Fundamentos Computacionales.<br/>
TEMA: Estructuras Lógicas Condicionales.<br/>

## 3.10 Ejercicios propuestos
### 3.10.1 Condicionales

**a) Si un ángulo es igual a 90 grados, imprima el mensaje “El ´angulo es un
´angulo recto”; de lo contrario imprima el mensaje “El ´angulo no es un
´angulo recto”**

//Declaración de Variables <br/>
val_rec,i(0-n)

//Inicialización de Variables<br/>
val_ang<-0

//Entrada de datos<br/>
    Inicio

<<"Ingrese el valor del angulo"

>>val_ang

Si (val_rec==90)entonces

<<"El ángulo es un ángulo recto"

SiNo

<<"El ángulo no es un ángulo recto"

Fin_si

Fin

**b) Si la temperatura está por encima de 100 grados, despliegue el mensaje
“arriba del punto de ebullición del agua”; de lo contrario despliegue el
mensaje “abajo del punto de ebullición del agua”.**

//eclaración de Variables<br/>
temp, d(o-n)

//Inicialización de Variables<br/>
temp<-0

//Entrada de datos<br/>
Inicio

<<"Ingrese la temperatura"

>>temp

Si (temp>100)entonces

<<"Arriba del punto de ebullición del agua"

SiNo

<<"Abajo del punto de ebullición del agua"

Fin_si

Fin

**c) Si el número es positivo, sume al número sumpos, sino sume el número
a sumneg.**

//Declaración de Variables<br/>
num, sumpos, sumneg, i(0-n)

//Inicialización de Variables<br/>
num<-0, sumpos<-0, sumneg<-0

//Entrada de datos<br/>
Inicio

<<"Ingrese el 1er numero"

>>num

<<"Ingrese el 2do numero"

>>sumpos

<<"Ingrese el 3er numero"

>>sumneg

Si(num>0)entonces

num<-num + sumpos

SiNo

num<-num + sumneg

Fin_si

Fin

**d) Si la pendiente es menor que 0.5, fije la variable flag en 0; de lo contrario
fijar flag en 1.**

//Declaración de Variables<br/>
pendient, d(0-n), flag, i(0-1)

//Inicialización de Variables<br/>
pendient<-0, flag<-0

//Entrada de datos<br/>
Inicio

<<"Ingrese el valor de la pendiente"

pendient

Si(pendient<0.5)entonces

flag<-0

SiNo

flag<-1

Fin_si

Fin

**e) Si la edad es mayor que 18, muestre el mensaje “La persona es mayor de
edad”; en caso contrario, muestre “La persona es menor de edad”.**

//Declaración de Variables<br/>
edad, i(0-120)

//Inicialización de Variables<br/>
edad<-0

//Entrada de datos<br/>
Inicio

<<"Ingrese la edad de la persona"

>>edad

Si(edad>=18)entonces

<<"La persona es mayor de edad"

SiNo

<<"La persona es menor de edad"

Fin_si

Fin

**f ) Si el ingreso es ‘F’, muestre el mensaje “Es una mujer”; en caso contrario,
“Es un hombre”.**
//Declaración de Variables<br/>
sex, x(1)

//Inicialización de Variables<br/>
sex<-0

//Entrada de datos<br/>
Inicio

<<"Ingrese su sexo (F) si es Mujer y (M) si es Hombre"

>>sex

Si(sex==F)

<<"Es una mujer"

SiNo

<<"Es un hombre"

Fin_si

Fin

**g) Si la diferencia entre voltios1 y voltios2 es menor que 0.001, fije la variable
aprox en 0, de lo contrario calcule aprox como la cantidad (voltios1 −
voltios2)/2.0.**

//Declaración de Variables<br/>
volt_1, volt_2, a, b, aprox, d(0-n)

//Inicialización de Variables<br/>
volt_1<-0, volt_2<-0, a<-0.001, b<-0, aprox<-0

//Entrada de datos<br/>
Inicio

<<"Ingrese el voltio 1"

>>volt_1

<<"Ingrese el voltio 2"

>>volt_2

b<-volt_1-volt_2

Si(b<a)entonces

aprox<-0

SiNo

aprox<-((volt_1-volt_2)/2)

Fin_si

Fin

**h) Si la frecuencia es superior a 60, despliegue el mensaje “La frecuencia es
demasiado alta”.**

//Declaración de Variables<br/>
frec, i(0-n)

//Inicialización de Variables<br/>
frec<-0

//Entrada de datos<br/>
Inicio

<<"Ingrese la frecuencia"

>>frec

Si(frec>60)entonces

"La frecuncia es demasiado alta"

Fin_si

Fin

**i ) Si la diferencia entre temp1 y temp2 excede 2.4, calcule error como
(temp1 − temp2) ∗ 0.01.**
//Declaración de Variables<br/>
temp_1, temp_2, error, a, d(0-n)

//Inicialización de Variables<br/>
temp_1<-0, temp_2<-0, error<-0, a<-0

//Entrada de datos<br/>
Inicio

<<"Ingrese la temperatura 1"

>>temp_1

<<"Ingrese la temperatura 2"

>>temp_2

a<-(temp_1-temp_2)

Si(a>2.4)entonces

error<-((temp_1-temp_2)*0.01)

Fin_si

Fin

**j ) Si la diferencia entre teorico y experimental excede en 5, calcule error como (teorico − experimental) ∗ 100/teorico.**
//Declaración de Variables<br/>
teoric, experiment, error, a, d(0-n)

//Inicialización de Variables<br/>
teoric<-0, experiment<-0, error<-0, a<-0

//Entrada de datos<br/>
Inicio

<<"Ingrese teorico"

>>teoric

<<"Ingrese experimental"

>>experiment

a<-(teoric-experiment)

Si(a>5)entonces

error<-((teoric-experiemnt)*100)

Fin_si

Fin

**k) Si x es mayor que y y z es menor que 20, lea un valor para p.**

//Declaración de Variables<br/>
x, y, z, p, i(0-n)

//Inicialización de Variables<br/>
x<-0, y<-0, z<-0, p<-0

//Entrada de datos<br/>
Inicio

<<"Ingrese el valor de x"

>>x

<<"Ingrese el valor de y"

>>y

<<"Ingrese valor de z"

>>z

Si(x<y)entonces

Si(z<20)entonces

<<"Ingrese el valor de p"

>>p

Fin_si

Fin_si

Fin

**l ) Si la distancia es mayor que 20 y es menor que 35, lea un valor para tiempo.**

//Declaración de Variables<br/>
distan, tiem, i(0-n)

//Inicialización de Variables<br/>
distan<-0, tiem<-0

//Entrada de datos<br/>
Inicio

<<"Ingrese el valor de la distancia"

>>distan

Si(distan>20)&&(distan<35)entonces

<<"Ingrese el valor de tiempo"

>>tiem

Fin_si

**2. Haga un algoritmo que dada una fecha entre 01/01/1990 al 31/12/2010, determine si es correcta o incorrecta. Tenga en cuenta los a˜nos bisiestos.**
**Entrada:** El día, mes y año de una fecha.
**Salida:** Deberá decir si la fecha ingresada es válida o no.

//Declaración de Variables<br/>
dia, i(1-31), mes, i(1-12), año, i(1990-2010)

//Inicialización de Variables<br/>
dia<-0, mes<-0, año<-0

//Entrada de datos<br/>
Inicio

<<"Ingrese el dia"

dia

<<"Ingrese el mes"

mes

<<"Ingrese el año"

año

Si(dia<=31)entonces

Si(mes<=12)entonces

Si(año>=1990)&&(año>=2010)

**3. Haga un algoritmo que dado dos n´umeros determine si uno es divisor del otro.**
**Entrada:** Dos números enteros.
**Salida:** Si el número menor es o no divisor del otro.

//Declaración de Variables<br/>
a, b, i(0-n)

//Inicialización de Variables<br/>
a<-0, b<-0

//Entrada de datos<br/>
Inicio

<<"Ingrese el 1er numero"

>>a

<<"Ingrese el 2do numero"

>>b

Si(a MOD b =0)entonces

<<"El numero "+a, "si es divisible para: " +b

SiNo

<<"El numero "+a, "no es divisible para: " +b

Fin_si

Fin

**4. Escriba un algoritmo para calcular el valor de la presión en libras por pulgada cuadrada (psi) de una onda descrita como sigue:**<br/>
* Para tiempo, t, igual a o menor que 35 segundos, la presión es 0.46t psi, y para tiempo mayor que 35 segundos la presión es 0.19t + 9.45 psi.
* El programa deberá pedir el tiempo como entrada y deberá desplegar la
presión como salida.
Entrada: El tiempo
Salida: Presión en psi.
//Declaración de variables<br/>
t, i(1-60)

p, d(0-n)
//Inicialización de variables<br/>
t<-0, p<-0

//Proceso<br/>

<<"Ingrese el tiempo"

>>t

Si(t<=35)entonces

p<- 0.46*t

<<"La presion es: "+p

SiNo

p<- (0.19*t)+(9.45)

<<"La presion es: "+p

Fin_si

Fin

5.Inicio

a, b, c, d, d(0-n)

a<-0, b<-0, c<-0, d<-0

//Proceso

<<"INgrese el valor de a"

a

<<"INgrese el valor de b"

b

<<"Ingrese el valor de c"

c

d<- raiz((a^2)+(b^2))

Si(c=d)entonces

<<"Si pueden ser las medidas de los lados de un triangulo rectangulo"

SiNo

<<"No pueden ser las medidas de los lados de un triangulo rectangulo"

Fin_si

Fin

7.Inicio

a, b, i(0-n)

a<-0, b<-0

//Proceso

<<"Ingrese el numero a"

a

<<"Ingrese el numero b"

b

Si(a>b)entonces

<<"El primer numero es mayor"

SiNo

<<"El primer numero es menor"

Fin_si

Fin

8.Inicio

Fin

10.Inicio

a, b, c, i(0-n)

a<-0, b<-0, c<-0

//Proceso

<<"Ingrese el valor de a"

a

<<"Ingrese el valor de b"

b

<<"Ingrese el valor de c"

Si(b>a)entonces

Si(c>b)etonces

<<"Los numeros estan en orden"

SiNo

<<"Los numeros estan en desorden"

Fin_si

SiNo

<<"Los numeros estan en desorden"

Fin_si

Fin

11.Inicio

x, i(0-n)

x<-0

//Proceso

<<"Ingrese el numero"

x

Si(x<0)entonces

<<"El numero "+x, "es menor que cero"

SiNo

<<"El numero "+x, "es mayor que cero"

Fin_si

Fin

14.Inicio

n, i(0-n)

n<-0

//Proceso

<<"Ingrese el numero"

n

Si(n>=30)o(n<0)

<<"El numero "+n, "es mayor a 30 o negativo"

SiNo

Si() Fin

17.Inicio

alum, precio i(1-n)

alum<-0, precio<-0

//Proceso

<<"Ingrese la cantidad de alumnos"

alum

Si(alum>250)

precio<-alum*5000

<<"El precio seria de: "+precio

SiNo

precio<-(10000+(alum*5000))

<<"El precio seria de: "+precio

Fin_si

Fin

18.Inicio

a, b, c, i(0-n)

a<-0, b<-0, c<-0

//Proceso

<<"Ingrese el valor del 1er numero"

a

<<"Ingrese el valor del 2do numero"

b

<<"Ingrese el valor del 3er numero"

c

Fin

