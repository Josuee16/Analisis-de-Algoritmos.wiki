# 🎲 Algoritmos Aleatorios y su Tiempo de Ejecución
## ⏱️ ¿Qué es el Tiempo Esperado?
En los algoritmos aleatorios, el tiempo que tardan en ejecutarse no siempre es el mismo, aunque uses los mismos datos de entrada. Esto es porque el algoritmo toma decisiones al azar internamente.

Por eso, en lugar de medir un solo tiempo o hacer un promedio entre diferentes casos, se usa el concepto de tiempo esperado, que es el promedio del tiempo de ejecución después de varias corridas con los mismos datos.
## 🆚 Diferencias: Promedio vs. Tiempo Esperado
<table>
  <thead>
    <tr>
      <th>Aspecto</th>
      <th>Algoritmos Deterministas (Promedio)</th>
      <th>Algoritmos Aleatorios (Tiempo Esperado)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>¿Cómo funciona?</strong></td>
      <td>Siempre igual (pasos fijos)</td>
      <td>Usa decisiones aleatorias</td>
    </tr>
    <tr>
      <td><strong>¿Qué varía?</strong></td>
      <td>Solo los datos de entrada</td>
      <td>El propio algoritmo varía internamente</td>
    </tr>
    <tr>
      <td><strong>¿Cómo se mide el tiempo?</strong></td>
      <td>Promedio sobre diferentes entradas</td>
      <td>Promedio sobre varias ejecuciones con la misma entrada</td>
    </tr>
    <tr>
      <td><strong>Tipo de entrada</strong></td>
      <td>Cambia en cada ejecución</td>
      <td>La misma entrada siempre</td>
    </tr>
    <tr>
      <td><strong>¿Para qué sirve?</strong></td>
      <td>Ver rendimiento general</td>
      <td>Ver cómo el azar afecta el tiempo de ejecución</td>
    </tr>
  </tbody>
</table>

## 🧪 Ejemplo Práctico
Imagina un algoritmo que, al resolver un problema, lanza una moneda virtual:

Si sale cara, elige una solución rápida pero cara.

Si sale cruz, prefiere esperar más tiempo pero gasta menos.

Según las decisiones tomadas al azar, el resultado será diferente en cada ejecución. El tiempo esperado analiza cuál sería el tiempo promedio después de repetir muchas veces este escenario.

## 🎲 ¿Cómo se usan los números aleatorios en algoritmos?
En los algoritmos aleatorios o probabilísticos, se usan números aleatorios o pseudoaleatorios para:

Simular comportamientos imprevisibles.

Tomar decisiones aleatorias dentro del código.

Modelar procesos inciertos.

## ❓ ¿Qué son los Números Pseudoaleatorios?
Son números generados por una fórmula matemática que parecen aleatorios, aunque en realidad siguen un patrón. Se usan porque son rápidos de generar y suficientes para simular el azar.

⚙️ Generador Lineal Congruencial
Es uno de los métodos clásicos para crear secuencias pseudoaleatorias. Su fórmula es:

```lua
Xn+1 = (a * Xn + c) mod m
Xn es el número actual (la semilla al principio).
```
a, c y m son constantes que definen la calidad de la secuencia.

Cada vez que se ejecuta la fórmula, se obtiene un nuevo número pseudoaleatorio.

## 🛠️ ¿Para qué se usan estos generadores?
Simulación de procesos reales.

Juegos y motores gráficos.

Algoritmos tipo Monte Carlo.

Pruebas estadísticas y científicas.

Algoritmos que toman decisiones probabilísticas (como los algoritmos genéticos o aleatorizados).

## 📌 Conclusión
Los algoritmos aleatorios no siempre tardan lo mismo en ejecutarse. Por eso, el tiempo esperado es clave para analizarlos. Además, los números pseudoaleatorios son la base para que estos algoritmos puedan simular el azar y resolver problemas que serían difíciles usando solo métodos deterministas.
# Taller:

<img width="559" height="557" alt="image" src="https://github.com/user-attachments/assets/6ffe7101-b4f7-491e-9021-80095bd66c31" />

```java
import java.util.Scanner;

public class GeneradorCongruencialLineal {
    private long a = 1664525;
    private long c = 1013904223;
    private long m = (long) Math.pow(2, 32); // 2^32
    private long semilla;
    private long estado;

    public GeneradorCongruencialLineal(long semilla) {
        this.semilla = semilla;
        this.estado = semilla;
    }

    // Genera el siguiente número pseudoaleatorio en el rango [0, m-1]
    private long siguiente() {
        estado = (a * estado + c) % m;
        return estado;
    }

    // Genera un número pseudoaleatorio normalizado en [0, 1)
    public double siguienteNormalizado() {
        return (double) siguiente() / m;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Ingrese la semilla (valor inicial): ");
        long semilla = sc.nextLong();

        GeneradorCongruencialLineal gen = new GeneradorCongruencialLineal(semilla);

        double[] numeros = new double[100];
        for (int i = 0; i < 100; i++) {
            numeros[i] = gen.siguienteNormalizado();
        }

        System.out.println("\nPrimeros 10 números generados (normalizados en [0,1)):");
        for (int i = 0; i < 10; i++) {
            System.out.printf("%.10f\n", numeros[i]);
        }

        sc.close();
    }
}
```
## Resultado en Consola con la Semilla 100:


<img width="463" height="294" alt="image" src="https://github.com/user-attachments/assets/8af1daaa-4bc1-4989-863b-429cde33b517" />



# Taller: 

<img width="828" height="836" alt="image" src="https://github.com/user-attachments/assets/a4e5ef1c-356e-461e-a035-f6ddd9a766b0" />

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Scanner;

public class GeneradorCongruencialLineal {

    private long a = 1664525;
    private long c = 1013904223;
    private long m = (long) Math.pow(2, 32); // 2^32
    private long semilla;
    private long estado;

    public GeneradorCongruencialLineal(long semilla) {
        this.semilla = semilla;
        this.estado = semilla;
    }

    private long siguiente() {
        estado = (a * estado + c) % m;
        return estado;
    }


    public double siguienteNormalizado() {
        return (double) siguiente() / m;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Ingrese la semilla (valor inicial): ");
        long semilla = sc.nextLong();

        GeneradorCongruencialLineal gen = new GeneradorCongruencialLineal(semilla);

        double[] numeros = new double[100];
        for (int i = 0; i < 100; i++) {
            numeros[i] = gen.siguienteNormalizado();
        }

        System.out.println("\nPrimeros 10 números generados (normalizados en [0,1)):");
        for (int i = 0; i < 10; i++) {
            System.out.printf("%.10f\n", numeros[i]);
        }

        System.out.println("\n--- ANALISIS DE LA DISTRIBUCION ---");

        // Definir los intervalos y contadores
        double[] intervalos = {0.0, 0.2, 0.4, 0.6, 0.8, 1.0};
        int[] conteos = new int[intervalos.length - 1]; 

   
        for (double num : numeros) { 
            for (int i = 0; i < intervalos.length - 1; i++) {
                if (num >= intervalos[i] && (num < intervalos[i + 1] || (i == intervalos.length - 2 && num == 1.0))) {
                    conteos[i]++;
                    break;
                }
            }
        }

 
        for (int i = 0; i < conteos.length; i++) {
            System.out.printf("Intervalo [%.1f, %.1f): %d numeros%n", intervalos[i], intervalos[i + 1], conteos[i]);
        }


        System.out.println("\n--- RESPONDER ---");
        System.out.print("La distribucion es aproximadamente uniforme? ");

        
        boolean esUniforme = true;
        int totalNumerosAnalizados = numeros.length;
        double promedioEsperado = (double) totalNumerosAnalizados / conteos.length;
        double tolerancia = 0.20 * promedioEsperado; 

        for (int count : conteos) {
            if (Math.abs(count - promedioEsperado) > tolerancia) {
                esUniforme = false;
                break;
            }
        }

        if (esUniforme) {
            System.out.println("Si, la distribucion de los 100 numeros es **aproximadamente uniforme**.");
            System.out.println("Los conteos en cada intervalo están relativamente cerca del promedio esperado de " + String.format("%.2f", promedioEsperado) + ".");
        } else {
            System.out.println("No, la distribucion de los 100 numeros **no es aproximadamente uniforme**.");
            System.out.println("Hay una desviacion significativa de los conteos esperados en algunos intervalos.");
        }

        System.out.println("\nQue efecto tiene cambiar la semilla?");
        System.out.println("Cambiar la **semilla (seed)** de un generador de numeros pseudoaleatorios produce una **secuencia completamente diferente de números**.");
        System.out.println("Si se usa la **misma semilla**, se obtiene la misma secuencia cada vez (util para reproducibilidad).");
        System.out.println("Si se **cambia la semilla**, la secuencia generada sera distinta, lo cual es importante para obtener diferentes conjuntos de numeros aleatorios y evitar sesgos en simulaciones o pruebas.");

        sc.close();
    }
}
```
## Resultados:
<img width="1147" height="218" alt="image" src="https://github.com/user-attachments/assets/f8319f56-a6e0-4ea4-904b-2e3c8611e204" />
