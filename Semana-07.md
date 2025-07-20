# Lectura y Resumen del tema 3. Notación Asintótica (Brassard & Bratley, 2006)
La notación asintótica permite describir cómo crece el tiempo de ejecución o el uso de recursos de un algoritmo cuando el tamaño de la entrada (n) se hace muy grande. Su objetivo es comparar algoritmos de forma general, sin depender del hardware ni de detalles de implementación.

## Principales notaciones:
O(f(n)) – Cota superior (Big O):
El algoritmo no tardará más que una función proporcional a f(n) en el peor caso.

### Ejemplo: O(n²) → como mucho, el tiempo crece cuadráticamente.

Ω(f(n)) – Cota inferior (Omega):
El algoritmo siempre tardará al menos lo que indica f(n) en el mejor caso.

### Ejemplo: Ω(n) → no puede ser más rápido que lineal.

Θ(f(n)) – Cota ajustada (Theta):
El algoritmo tarda exactamente en el orden de f(n) (tanto superior como inferior).

### Ejemplo: Θ(n log n) → el tiempo está entre c·n log n y C·n log n.

o(f(n)) – Cota superior estricta:
El crecimiento es más lento que f(n) (no se iguala).

### Ejemplo: o(n²) → crece más despacio que cuadrático.

ω(f(n)) – Cota inferior estricta:
El crecimiento es más rápido que f(n) (no se iguala).

### Ejemplo: ω(n) → más rápido que lineal.

Importancia:
Estas notaciones permiten:

Comparar la eficiencia de algoritmos.

Evaluar su escalabilidad.

Diseñar soluciones más eficientes para grandes volúmenes de datos.