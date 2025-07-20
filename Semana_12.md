# 📊 ¿Qué es la Mediana y cómo calcularla?
La mediana es un valor que nos indica el centro de un conjunto de datos cuando están ordenados. Divide el grupo en dos partes iguales.

Si el total de datos es impar, la mediana es simplemente el número que queda justo en el medio.

Si el total es par, lo común es promediar los dos números del centro (aunque según el caso, también se puede tomar uno de ellos directamente).

## 🔍 ¿Cómo se encuentra la mediana?
Ordena los datos de menor a mayor.

Revisa el total de datos:

Si son impares: mediana = dato en la posición (n + 1) / 2.

Si son pares: mediana = promedio entre los dos valores del centro (o elige uno según la situación).

Aunque es un proceso sencillo, ordenar una gran cantidad de datos puede requerir bastante tiempo.

## ⚙️ ¿Para qué sirve la mediana en algoritmos?
Se usa para dividir datos en partes equilibradas.

Ayuda a elegir puntos clave (como pivotes) en algoritmos de búsqueda y ordenamiento.

Mejora la eficiencia en algoritmos como Quickselect o Quicksort, donde la mediana puede actuar como una referencia ideal para dividir los datos.

## 🧠 Algoritmos más rápidos
En problemas grandes, no siempre es necesario ordenar todo. Algunos algoritmos usan el enfoque de divide y vencerás para encontrar la mediana sin ordenamiento completo:

Separan los datos en partes pequeñas.

Realizan comparaciones estratégicas.

Van reduciendo el tamaño del problema poco a poco.

Esto permite encontrar la mediana más rápido cuando hay muchos datos.

## ✖️ Multiplicación de Matrices: Conceptos Básicos
La multiplicación de matrices es una operación esencial en programación, matemáticas y gráficos por computadora. Se trata de combinar dos matrices para formar una nueva siguiendo ciertas reglas.

## 📐 ¿Cuándo se pueden multiplicar?
La matriz A debe tener dimensiones m x n.

La matriz B debe ser de n x p.

El resultado será una nueva matriz C de tamaño m x p.

Cada número en la matriz C se calcula multiplicando una fila de A por una columna de B y sumando los resultados. La fórmula general es:

```mathematica
C[i][j] = A[i][1] * B[1][j] + A[i][2] * B[2][j] + ... + A[i][n] * B[n][j]
Es decir, producto fila × columna.
```

## 🧾 Ejemplo sencillo:
Si tenemos:

A = [ [a11, a12],
[a21, a22] ]

B = [ [b11, b12],
[b21, b22] ]

El resultado sería:

C[1][1] = a11 * b11 + a12 * b21

C[1][2] = a11 * b12 + a12 * b22

C[2][1] = a21 * b11 + a22 * b21

C[2][2] = a21 * b12 + a22 * b22

Este procedimiento es el mismo incluso para matrices más grandes.

## 📌 Conclusión:
Tanto la mediana como la multiplicación de matrices son operaciones básicas pero fundamentales en algoritmos más avanzados. Saber cómo funcionan permite aplicarlas en problemas de datos, gráficos, inteligencia artificial y mucho más.