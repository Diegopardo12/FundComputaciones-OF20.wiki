# Universidad Tecnica Particular de Loja<br/> 
NOMBRE: Diego Alejandro Pardo Alberca<br/>                                                                                          
FECHA: Loja,21 de octubre de 2019 <br/> 
PARALELO: A<br/> 
ASIGNATURA: Fundamentos Computacionales.<br/> 
TEMA:  Operadores y reglas de precedencia.<br/> 

•	Desarrollar los ejercicios del libro Felipe Ramirez. Capitulo 5, pág. 83 - Ejercicios 05.01 - 05.02 (1, 2 y 3)
EJERCICIO 05.01

1.  48 + 25 * 1O / 4 + 5

    48 + 250 / 4 + 5
  
    48 + 62.5 + 5

     110.5 + 5

      115


2. 5O / 5 > 3O v 2 = 2 
10 > 30 v 2 = 2
 F         v     2 = 2
 F         v      V
           V

3. (2O + 3O) / (1O * (4 / 2) )
    (2O+ 3O) / (1O * (2) )
    (2O + 3O) / (20)
    (50) / (20)
      2.5 


EJERCICIO  05.02

•MontoCompra  es igual a  PrecioProducto  multiplicado por el PrecioUnitario , menos el MontoDescuento  que  se  haya  autorizado.
  MontoCompra <-(PrecioProducto*PrecioUnitario) - MontoDescuento       

•AutorizacionCredito  sólo  es  posible si  MontoCompra  es menor que CreditoDisponible.

AutorizacionCredito <-  MontoCompra < CreditoDisponible

•RechazoCredito es lo contrario a AutorizacionCredito.

RechazoCredito <- AutorizacionCredito
- Desarrollar los ejercicios del libro Farrell, Capitulo 2, pág. 79 - Ejercicios 1, 2 y 3.


•	Explique por qué cada uno de los siguientes puede ser o no un nombre de variable adecuado para usted.

a)	D -> si puede ser una variable pero no especifica sobre que es la variable
b)	Dsctamt->si puede ser una variable.
c)	discountAmount-> si puede ser una variable
d)	discount Amount->las varibles tienen que estar siempre unidas.
e)	Discount-> si puede ser una variable.
f)	discountAmountForEachNewCustomer-> no es una variable 
g)	discountYear2013->no puede ser variable
h)	2013Discountyear-> las variables siempre comienzan con una letra.

•	Si productCost  y productPrice  son variables numéricas y productName    es una varia- ble de cadena, ¿cuáles de las siguientes declaraciones son asignaciones válidas? Si una declaración no lo es, explique por qué no.

a)	productCost = 100 ->valida
b)	productPrice = productCost-> valida
c)	productPrice = productName-> no valida
d)	productPrice = “24.95”->valida
e)	15.67 = productCost -> valida
f)	 productCost = $1,345.52 -> valida
g)	productCost = productPrice – 10 -> valida
h)	productName = “tapete para ratón” -> no valida
i)	productCost + 20 = productPrice -> valida
j)	productName = 3-inch nails  -> valida
k)	productName = 43-> no valida
l)	productName = “44”->no valida
m)	“99” = productName -> no valida
n)	productName = brush -> valida
o)	battery = productName -> valida
p)	productPrice = productPrice -> valida
q)	productName = productCost ->  no valida


•	Suponga  que income = 8 y expense = 6. ¿Cuál es el valor de cada una de las siguientes expresiones?


a)	Income + expense * 2 = 28
b)	Income + 4 – expense / 2 = 3 
c)	(income + expense)  * 2  = 28
d)	Income – 3 * 2 + expense = 16
e)	4 * ((income - expense) + 2 ) + 10 = 26.

<h2>LABORATORIO 4 PARTE 2</h2>
 <h3>•Se requiere crear una cuenta de correo electrónico.</h3><br/>


<html>
<head></head>
<body>

<table>
<tr>
  <td><strong>Nombre de la Variable</strong></td>
  <td><strong>descripcion</strong></td>
  <td><strong>Tipo de dato</strong></td>
  <td><strong>Dominio</strong></td>
</tr>

<tr>
  <td>Correo</td>
  <td>Ingresar el correo</td>
  <td>Cadena</td>
  <td>x(50)[{A-Z},{a-z},{0-9},{@}]</td>
</tr>

<tr>
  <td>contraseña</td>
  <td>Ingresar nueva contraseña</td>
  <td>Cadena</td>
  <td>x(20)[{A-Z},{a-z},{0-9}]</td>
</tr>

<tr>
  <td>fechanacimiento</td>
  <td>Ingresar fecha de nacimiento</td>
  <td>Fecha</td>
  <td>f(20)[D/M/Y]</td>
</tr>

<tr>
  <td>numercel</td>
  <td>Ingresar numero celular</td>
  <td>entero</td>
  <td>i(16)[1{593},(0-9}]</td>
</tr>

</table>

</body>
</html>
<h2>•	Se requiere resolver una regla de tres simple</h2>
<html>
<head></head>
<body>



<table>
<tr>
  <td><strong>Nombre de la variable</strong></td>
  <td><strong>Descripcion</strong></td>
  <td><strong>Tipo de dato</strong></td>
  <td><strong>Dominio</strong></td>
</tr>

<tr>
  <td>num_1</td>
  <td>Ingresar el primer numero</td>
  <td>Entero</td>
 <td>i[0-n]</td>
</tr>

<tr>
  <td>num_2</td>
  <td>Ingresar el segundo numero</td>
  <td>Entero</td>
  <td>i[0-n]</td>
</tr>

<tr>
  <td>num_3</td>
  <td>Ingresar en tercer numero</td>
  <td>Entero</td>
  <td>i[0-n]</td>
</tr>

<tr>
  <td>mul2y3</td>
  <td>Multiplicar el segundo con el tercer numero</td>
  <td>Entero</td>
  <td>i[0-n]</td>
</tr>

<tr>
  <td>divi_1</td>
  <td>Dividir el resultado de la multiplicacion con el primer numero</td>
  <td>Entero</td>
  <td>i[0-n]</td>
</tr>

<tr>
  <td>Total</td>
  <td>Resultado final</td>
  <td>decimal</td>
  <td>d[0-n]</td>
</tr>
</table>

</body>
</html>