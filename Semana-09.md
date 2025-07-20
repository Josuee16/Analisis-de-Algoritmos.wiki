# Algoritmo de Kruskal
El algoritmo de Kruskal es un método de tipo greedy utilizado para encontrar el árbol de recubrimiento mínimo (MST, por sus siglas en inglés) de un grafo no dirigido y conectado. Su objetivo es conectar todos los vértices del grafo con el menor peso total posible, sin formar ciclos.

Funcionamiento
Ordenar las aristas del grafo según su peso en orden ascendente.

Inicializar un conjunto disjunto (union-find) donde cada vértice está en su propio conjunto.

Recorrer las aristas ordenadas:

Si los extremos de la arista pertenecen a conjuntos diferentes (no forman ciclo), se agrega la arista al MST y se unen los conjuntos.

Si los extremos están en el mismo conjunto, se descarta la arista para evitar ciclos.

Repetir hasta que el MST contenga exactamente (n - 1) aristas, donde n es el número de vértices.

Complejidad
Ordenar las aristas: O(E log E)

Operaciones union-find optimizadas: casi lineal (O(E α(V)), donde α es la función inversa de Ackermann)

Aplicaciones
Diseño de redes (eléctricas, de comunicación)

Optimización de caminos y conexiones

Análisis de estructuras conectadas
## Representación del Algoritmo de Kruskal en código en java


```java 
import java.util.*;

public class KruskalAlgorithm {

    static class Edge implements Comparable<Edge> {
        int origen, destino, peso;

        public Edge(int origen, int destino, int peso) {
            this.origen = origen;
            this.destino = destino;
            this.peso = peso;
        }

        @Override
        public int compareTo(Edge otra) {
            return this.peso - otra.peso;
        }
    }

    static class Subconjunto {
        int padre, rango;
    }

    int vertices;
    List<Edge> aristas;

    public KruskalAlgorithm(int vertices) {
        this.vertices = vertices;
        aristas = new ArrayList<>();
    }

    public void agregarArista(int origen, int destino, int peso) {
        aristas.add(new Edge(origen, destino, peso));
    }

    int encontrar(Subconjunto subconjuntos[], int i) {
        if (subconjuntos[i].padre != i) {
            subconjuntos[i].padre = encontrar(subconjuntos, subconjuntos[i].padre);
        }
        return subconjuntos[i].padre;
    }

    void unir(Subconjunto subconjuntos[], int x, int y) {
        int raizX = encontrar(subconjuntos, x);
        int raizY = encontrar(subconjuntos, y);

        if (subconjuntos[raizX].rango < subconjuntos[raizY].rango) {
            subconjuntos[raizX].padre = raizY;
        } else if (subconjuntos[raizX].rango > subconjuntos[raizY].rango) {
            subconjuntos[raizY].padre = raizX;
        } else {
            subconjuntos[raizY].padre = raizX;
            subconjuntos[raizX].rango++;
        }
    }

    public void kruskal() {
        List<Edge> resultado = new ArrayList<>();

        Collections.sort(aristas);

        Subconjunto[] subconjuntos = new Subconjunto[vertices];
        for (int v = 0; v < vertices; ++v) {
            subconjuntos[v] = new Subconjunto();
            subconjuntos[v].padre = v;
            subconjuntos[v].rango = 0;
        }

        int i = 0;
        while (resultado.size() < vertices - 1 && i < aristas.size()) {
            Edge siguienteArista = aristas.get(i++);

            int x = encontrar(subconjuntos, siguienteArista.origen);
            int y = encontrar(subconjuntos, siguienteArista.destino);

            if (x != y) {
                resultado.add(siguienteArista);
                unir(subconjuntos, x, y);
            }
        }

        System.out.println("Aristas en el Árbol de Recubrimiento Mínimo:");
        int pesoTotal = 0;
        for (Edge arista : resultado) {
            System.out.println(arista.origen + " -- " + arista.destino + " == " + arista.peso);
            pesoTotal += arista.peso;
        }
        System.out.println("Peso total del Árbol de Recubrimiento Mínimo: " + pesoTotal);
    }

    public static void main(String[] args) {
        KruskalAlgorithm grafo = new KruskalAlgorithm(6);

        // Definir las aristas (origen, destino, peso)
        grafo.agregarArista(0, 1, 4);
        grafo.agregarArista(0, 2, 4);
        grafo.agregarArista(1, 2, 2);
        grafo.agregarArista(1, 3, 5);
        grafo.agregarArista(2, 3, 5);
        grafo.agregarArista(2, 4, 11);
        grafo.agregarArista(3, 4, 2);
        grafo.agregarArista(3, 5, 1);
        grafo.agregarArista(4, 5, 7);

        grafo.kruskal();
    }
}

```
## Resultado esperado en base al código
<img width="558" height="201" alt="image" src="https://github.com/user-attachments/assets/84e6c67a-098e-4ac6-838b-58686b3de7df" />


