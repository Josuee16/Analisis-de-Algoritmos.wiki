# Divide y Vencerás & Búsqueda Binaria
## 🎯Introducción
El enfoque Divide y Vencerás consiste en dividir un problema complicado en partes pequeñas, resolver esas partes y luego unir las soluciones. Muchos algoritmos rápidos usan este paradigma, como la búsqueda binaria o la multiplicación rápida.

## ⚙️ Divide y Vencerás (Aplicación Matemática)
Por ejemplo, para multiplicar números grandes de forma eficiente:

```markdown
981 × 1234 = (10²w + x)(10²y + z)
           = 10⁴wy + 10²(wz + xy) + xz
```
Esto se puede simplificar a:

```ini
r = (w + x)(y + z) = wy + (wz + xy) + xz
```

Este método es base del algoritmo de Karatsuba, que reduce el número de multiplicaciones necesarias.

## 🔍 Búsqueda Secuencial
```java
public static int Secuencial(int[] T, int x) {
    int Encontrado = -1;
    int i = 0;
    while (Encontrado == -1 && i < T.length) {
        if (T[i] == x)
            Encontrado = i;
        i++;
    }
    return Encontrado;
}
```
Complejidad:

Peor caso: Θ(n)

Mejor caso: Θ(1)

## 🔎 Búsqueda Binaria (Divide y Vencerás)
Requiere que el arreglo esté ordenado.

## 📄 Versión Recursiva:
```java
Copiar
Editar
public static int BinRec(int[] T, int i, int j, int x) {
    if (i == j) return i;
    int k = (i + j) / 2;
    if (x <= T[k])
        return BinRec(T, i, k, x);
    else
        return BinRec(T, k + 1, j, x);
}

public static int BusquedaBin(int[] T, int x) {
    int n = T.length;
    if (n == 0 || x > T[n - 1]) return n + 1;
    return BinRec(T, 0, n, x);
}
```
## 🔁 Versión Iterativa:
```java
public static int BinIter(int[] T, int x) {
    int n = T.length;
    if (x > T[n - 1]) return n + 1;
    int i = 0, j = n;
    while (i < j) {
        int k = (i + j) / 2;
        if (x <= T[k])
            j = k;
        else
            i = k + 1;
    }
    return i;
}
```
Complejidad:

Mejor caso: Θ(1)

Peor caso: Θ(log n)

Promedio: Θ(log n)

## 🧪 Prueba de Escritorio
Ejemplo con arreglo:

8, 10, 14, 24, 28, 35, 49, 56, 98

Se usa para comprobar cómo el algoritmo busca paso a paso y verifica su exactitud.

## ✅ Conclusión
La búsqueda binaria es un claro ejemplo de Divide y Vencerás: al dividir el arreglo en mitades cada vez, logra pasar de Θ(n) (búsqueda secuencial) a Θ(log n), optimizando la búsqueda en arreglos ordenados.

# Taller en Clases
```java
public class OrdenamientoMerge {

    public static void ordenar(int[] arreglo) {
        dividir(arreglo, 0, arreglo.length - 1);
    }

    private static void dividir(int[] arreglo, int inicio, int fin) {
        if (inicio < fin) {
            int mitad = (inicio + fin) / 2;

            dividir(arreglo, inicio, mitad);
            dividir(arreglo, mitad + 1, fin);

            combinar(arreglo, inicio, mitad, fin);
        }
    }

    private static void combinar(int[] arreglo, int inicio, int mitad, int fin) {
        int tamañoIzq = mitad - inicio + 1;
        int tamañoDer = fin - mitad;

        int[] izquierda = new int[tamañoIzq];
        int[] derecha = new int[tamañoDer];

        // Copiar datos a arreglos temporales
        for (int i = 0; i < tamañoIzq; i++) {
            izquierda[i] = arreglo[inicio + i];
        }

        for (int j = 0; j < tamañoDer; j++) {
            derecha[j] = arreglo[mitad + 1 + j];
        }

        int i = 0, j = 0, k = inicio;

        // Mezclar las partes
        while (i < tamañoIzq && j < tamañoDer) {
            if (izquierda[i] <= derecha[j]) {
                arreglo[k++] = izquierda[i++];
            } else {
                arreglo[k++] = derecha[j++];
            }
        }

        // Copiar elementos restantes
        while (i < tamañoIzq) {
            arreglo[k++] = izquierda[i++];
        }

        while (j < tamañoDer) {
            arreglo[k++] = derecha[j++];
        }
    }

    public static void main(String[] args) {
        int[] datos = {25, 17, 31, 13, 2, 8, 24, 5};

        System.out.println("Antes de ordenar:");
        mostrar(datos);

        ordenar(datos);

        System.out.println("Después de ordenar:");
        mostrar(datos);
    }

    private static void mostrar(int[] arreglo) {
        for (int num : arreglo) {
            System.out.print(num + " ");
        }
        System.out.println();
    }
}

```
## Resultado esperado en Consola:
<img width="709" height="360" alt="image" src="https://github.com/user-attachments/assets/ec63f251-d58e-4557-b079-f59c4cd83c67" />
