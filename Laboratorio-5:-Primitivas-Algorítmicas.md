**NOMBRE:** Diego Alejandro Pardo Alberca<br/>                                                                                **FECHA:** Loja,25 de octubre de 2019.<br/>
**PARALELO:** A<br/>
**ASIGNATURA:** Fundamentos Computacionales.<br/>
**TEMA:** Primitivas Algorítmicas.<br/><h4>-Desarrollar el algoritmo en lenguaje natural, el algoritmo en lenguaje natural, el algoritmo orientado a datos y  Miniespecificacion.</h4>
        <h4>-Obtencion de promedios</h4>
<html>
<head></head>
<body>


<table>
<tr>
  <td>1.Inicio</td>
</tr>

<tr>
  <td>2.Ingresar el nombre del estudiante.</td>
</tr>

<tr>
  <td>3.Ingresar la primer nota</td>
</tr>

<tr>
  <td>4.Ingresar la segunda nota.</td>
</tr>

<tr>
  <td>5.Ingresar la tercera nota.</td>
</tr>

<tr>
  <td>6.Sumar las tres notas.</td>
</tr>

<tr>
  <td>7.Dividir el resultado de la adicion por el numero de notas.</td>
</tr>

<tr>
  <td>8.Presentar el nombre del estudiante y la nota final.</td>
</tr>

<tr>
  <td>9.Fin.</td>
</tr>
</table>

<h4>Algoritmo Orientado a Datos</h4>
<table>
<tr>
  <td><strong>Nombre</strong></td>
  <td><strong>Descripcion</strong></td>
  <td><strong>Tipo y Dominio</strong></td>
  <td><strong>Tipo de variable</strong></td>
  <td><strong>Expresion a calcular</strong></td>
</tr>

<tr>
  <td>Nombre_est.</td>
  <td>Primera nota.</td>
  <td>d(0-10).</td>
  <td>Entrada.</td>
  <td></td>
</tr>

<tr>
  <td>Nota_1</td>
  <td> Primera Nota</td>
  <td>d(0-10)</td>
  <td>Entrada</td>
  <td></td>
</tr>

<tr>
  <td>Nota_2</td>
  <td>Segunda Nota</td>
  <td>d(0-10)</td>
  <td>Entrada</td>
  <td></td>
</tr>

<tr>
  <td>Nota_3</td>
  <td>Tercera Nota</td>
  <td>d(0-10)</td>
  <td>Entrada</td>
  <td></td>
</tr>

<tr>
  <td>Total_not</td>
  <td>El total de notas ingresadas.</td>
  <td>i(0-n)</td>
  <td>Entrada</td>
  <td></td>
</tr>

<tr>
  <td>Sum_notas</td>
  <td>Suma de las tres notas.</td>
  <td>d(0-10)</td>
  <td>Proceso</td>
  <td>Sum_Notas=nota_1 + nota_2 + nota_3</td>
</tr>

<tr>
  <td>Prome_final</td>
  <td>Division del resultado de suma por el numero de notas</td>
  <td>d(0-10)</td>
  <td>Proceso y de Salida</td>
  <td>Prom_final=Sum_notas/Total_not</td>
</tr>
</table>
</body>
</html>

<h3>Inicio</h3>

   //Declaración de variables

nota_1, nota_2, nota_3, Sum_Notas,Prom_final, d[0-10]

nombre_est, x(25)

Total_not, i[0-n]

//Inicializacion de variables

nota_1=0, nota_2=0, nota_3=0,Total_not=3, Sum_notas=0, Prome_final=0

//Entrada y Salida de datos.
<< "Ingresar el nombre del estudiante:"

>>Nombre_est.

<< "Ingresar la primera  nota: ".

>> nota_1

<<"Ingresar la segunda nota"

>> nota_2

<<"Ingresar la tercera nota:"

>> nota_3

Sum_notas ← (Nota_1+Nota_2+Nota_3)

Prom_final ← (Sum_notas/Total_not)

<<"El promedio final de ", + Nombre_est , "es" + Prom_final.

Fin.
 <h2>Conversion de Litros a Galones.</h2>
 <h3>Lenjuaje Natural</h3>
<html>
<head></head>
<body>


<table>
<tr>
  <td>1.Inicio</td>
</tr>

<tr>
  <td>2.Ingresar valor a convertir.</td>
</tr>

<tr>
  <td>3.Multiplicar el valor a convertir por 0.2642 </td>
</tr>

<tr>
  <td>4.Dividir el resultado de la multiplicacion para 1 y presentar el valor final de la conversion.</td>
</tr>

<tr>
  <td></td>
</tr>

<tr>
  <td>6.Fin.</td>
</tr>
</table>

<h3>Algoritmo Orientado a Datos</h3>
<table>
<tr>
  <td><strong>Nombre</strong></td>
  <td><strong>Descripcion</strong></td>
  <td><strong>Tipo y Dominio</strong></td>
  <td><strong>Tipo de variable</strong></td>
  <td><strong>Expresion a calcular</strong></td>
</tr>

<tr>
  <td>valor_lt</td>
  <td>valor en litros</td>
  <td>d(1-n).</td>
  <td>Entrada.</td>
  <td></td>
</tr>

<tr>
  <td>Mul_lt</td>
  <td>multiplicar el valor a convertir por 0.2642</td>
  <td>d(0-n)</td>
  <td>Proceso</td>
  <td>Mul_lt =valor_lt * 0.2642</td>
</tr>

<tr>
  <td> Resul_gal</td>
  <td>division del resultado de la multiplicacion para 1</td>
  <td>d(0-n)</td>
  <td>proceso y salida</td>
  <td> Resul_gal= Mul_lt/1</td>
</tr>


</table>
</body>
</html>

<h3>Miniespecificacion</h3>

Inicio

//Declaración de variables

valor_lt d(1-n)
Mul_lt, Resul_gal d(0-n)

//Inicialización de variables

valor_lt<-0, gal<-0.2642 mul_lt<-0 , Resul_gal<-0 ,

//Entrada y Salidad de datos

<<"Ingresar cantidad de litros: " 

>>valor_lt

Mul_lt = (valor_lt * 0.264172)

Resul_gal= (Mul_lt/ 1)

<<"El resultado de la conversión es: ", +  Resul_gal. 

Fin