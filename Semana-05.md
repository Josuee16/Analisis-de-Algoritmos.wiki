# Lectura y Resumen del tema: 3. Notación Asintótica (Brassard & Bratley, 2006)
Notación Asintótica (Brassard & Bratley, 2006)
La notación asintótica es una herramienta matemática para describir el comportamiento del tiempo de ejecución de un algoritmo cuando el tamaño de entrada crece. En lugar de contar operaciones exactas, se estudia cómo escala el algoritmo con entradas grandes.
Principales notaciones:
O(f(n)) – Notación "Big O":
Cota superior. Representa el peor caso posible.

## Ejemplo: O(n²) → el tiempo de ejecución crece, como mucho, al cuadrado del tamaño de entrada.

Ω(f(n)) – Omega:
Cota inferior. Representa el mejor caso garantizado.

## Ejemplo: Ω(n) → el algoritmo tarda al menos proporcional a n.

Θ(f(n)) – Theta:
Cota ajustada. Indica que el algoritmo siempre tarda en el orden de f(n), sin importar el caso.

## Ejemplo: Θ(n log n) → el tiempo está acotado arriba y abajo por n log n.

o(f(n)) – Pequeña o:
El algoritmo crece estrictamente más lento que f(n).

## Ejemplo: o(n²) significa que el tiempo de ejecución crece más lento que n² para entradas grandes.

Objetivo:
Estas notaciones permiten comparar algoritmos de forma independiente del hardware, ayudando a identificar cuál será más eficiente a largo plazo.