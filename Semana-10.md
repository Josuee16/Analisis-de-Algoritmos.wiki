# Algoritmo de Prim
Sirve para encontrar el árbol de recubrimiento mínimo (MST) en un grafo no dirigido y conectado. Empieza desde cualquier nodo y, en cada paso, elige la arista más barata que conecta el árbol actual con un nodo nuevo.

Características principales:

Funciona en grafos no dirigidos con pesos.

Usa una cola de prioridad o un arreglo para ir eligiendo las aristas más pequeñas.

Las aristas deben tener pesos positivos o cero (no admite negativos).
```yaml
Prim(G, inicio):
    Para cada nodo v:
        distancia[v] = infinito
        padre[v] = nulo
        visitado[v] = falso

    distancia[inicio] = 0

    Mientras haya nodos no visitados:
        u = nodo no visitado con menor distancia
        visitado[u] = verdadero

        Para cada vecino v de u:
            si peso(u, v) < distancia[v] y v no visitado:
                distancia[v] = peso(u, v)
                padre[v] = u

```

## ¿Qué es un Grafo Dirigido?
Es un grafo donde las aristas tienen dirección.

Una arista (v, w) va de v hacia w.

Representa una conexión en un solo sentido.

Cómo se puede guardar un grafo dirigido:

Lista de adyacencia: cada nodo guarda una lista de a dónde apunta.

Matriz de adyacencia: tabla donde [i][j] es el peso de ir de i a j (o ∞ si no hay conexión).
## Algoritmo de Dijkstra
Sirve para encontrar el camino más corto desde un nodo origen a todos los demás en un grafo (puede ser dirigido o no).

## ¿Cómo trabaja?

Todas las distancias se ponen en ∞, menos el nodo de inicio (0).

Usa una cola de prioridad para elegir el nodo más cercano no visitado.

Va actualizando (relajando) las distancias según los pesos.

Sigue hasta haber visitado todos los nodos.

## Importante:

Solo funciona con pesos positivos.

Sirve tanto en grafos dirigidos como no dirigidos.

Complejidad:

Usando un heap binario: O((V + E) log V)

