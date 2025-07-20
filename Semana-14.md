# 🎰 Introducción a los Algoritmos de Monte Carlo
Los algoritmos de Monte Carlo son métodos que incorporan el azar como parte fundamental para resolver problemas. No buscan exactitud total, sino soluciones aproximadas con un margen de error pequeño y controlado, ideales cuando una solución exacta sería demasiado compleja o lenta de conseguir.

## 🚀 Características principales
⚡ Alta eficiencia: Resuelven problemas difíciles más rápido que los métodos clásicos.

🎲 Resultados cambiantes: El mismo dato de entrada puede producir distintas respuestas debido a las decisiones aleatorias.

🛡️ Aceptan errores controlados: Permiten cierto margen de error, pero este se reduce al repetir el proceso varias veces.

📈 Fiabilidad estadística: Aunque no son exactos, sus respuestas son confiables la mayoría de las veces.

## 🏛️ ¿Por qué se llaman “Monte Carlo”?
Su nombre hace referencia al casino de Monte Carlo (Mónaco), ya que funcionan como un “juego de azar” usando números aleatorios o pseudoaleatorios.

En lugar de calcular directamente, simulan escenarios y se basan en las probabilidades para estimar un resultado.

## 🎯 Ejemplo clásico: Estimación de π
Un ejemplo típico es calcular una aproximación de π:

Se lanzan puntos aleatorios dentro de un cuadrado.

Se cuenta cuántos caen dentro de un círculo inscrito en ese cuadrado.

La relación entre puntos dentro del círculo y el total permite calcular una aproximación de π.

## ✅ Ventajas del método Monte Carlo
💨 Funcionan mejor cuando los algoritmos clásicos fallan o son demasiado lentos.

🔍 Sirven para simulaciones, integrales difíciles o problemas de optimización.

📊 Mejoran su precisión cuantas más muestras o repeticiones se hagan.

## ⚠️ Cosas a considerar
No ofrecen una solución exacta, solo una estimación confiable.

Hay que validar estadísticamente su nivel de precisión.

Dependen mucho de la calidad del generador de números aleatorios.

## 🛠️ Aplicaciones típicas
💰 Finanzas: para modelar inversiones o riesgos.

🔬 Física: simulaciones de partículas o procesos físicos.

🤖 Inteligencia Artificial: donde hay decisiones bajo incertidumbre.

🎮 Videojuegos: para resultados o eventos aleatorios.

```java 
package recubrimientominimoarbol;

import java.util.List;
import java.util.ArrayList;
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.util.*;

public class GrafoKruskalApp extends JFrame {

    private JTextArea outputArea;
    private JTextField verticesField, aristasField;
    private java.util.List<Kruskal.Arista> aristas = new ArrayList<>();
    private int vertices;

    public GrafoKruskalApp() {
        setTitle("Arbol de Recubrimiento Minimo - Kruskal");
        setSize(550, 500);
        setDefaultCloseOperation(EXIT_ON_CLOSE);
        setLayout(new BorderLayout());

        JPanel inputPanel = new JPanel(new GridLayout(3, 2));
        inputPanel.add(new JLabel("Numero de vertices:"));
        verticesField = new JTextField();
        inputPanel.add(verticesField);

        inputPanel.add(new JLabel("Numero de aristas:"));
        aristasField = new JTextField();
        inputPanel.add(aristasField);

        JButton iniciarBtn = new JButton("Ingresar Aristas");
        inputPanel.add(iniciarBtn);

        add(inputPanel, BorderLayout.NORTH);

        outputArea = new JTextArea();
        outputArea.setEditable(false);
        add(new JScrollPane(outputArea), BorderLayout.CENTER);

        iniciarBtn.addActionListener(e -> ingresarAristas());
    }

    private void ingresarAristas() {
        try {
            vertices = Integer.parseInt(verticesField.getText());
            int cantidadAristas = Integer.parseInt(aristasField.getText());
            aristas.clear();

            for (int i = 0; i < cantidadAristas; i++) {
                String entrada = JOptionPane.showInputDialog(this,
                        "Arista " + (i + 1) + " (formato: origen destino peso):");
                String[] partes = entrada.trim().split("\\s+");
                int u = Integer.parseInt(partes[0]);
                int v = Integer.parseInt(partes[1]);
                int peso = Integer.parseInt(partes[2]);

                if (u < 0 || u >= vertices || v < 0 || v >= vertices) {
                    JOptionPane.showMessageDialog(this, "Error: vertices fuera de rango (0 a " + (vertices - 1) + ")");
                    i--;
                    continue;
                }

                aristas.add(new Kruskal.Arista(u, v, peso));
            }

            ejecutarKruskal();

        } catch (NumberFormatException ex) {
            JOptionPane.showMessageDialog(this, "Por favor, ingrese solo numeros validos.");
        }
    }

    private void ejecutarKruskal() {
        outputArea.setText("");
        Collections.sort(aristas);
        Kruskal.UnionFind uf = new Kruskal.UnionFind(vertices);
        List<Kruskal.Arista> mst = new ArrayList<>();
        int costoTotal = 0;

        outputArea.append("--- Ejecucion paso a paso del algoritmo Kruskal ---\n");
        for (Kruskal.Arista a : aristas) {
            outputArea.append("Evaluando arista " + a + "\n");
            if (uf.unir(a.origen, a.destino)) {
                mst.add(a);
                costoTotal += a.peso;
                outputArea.append("  --> Agregada al arbol\n");
            } else {
                outputArea.append("  --> Descartada (formaria ciclo)\n");
            }
        }

        outputArea.append("\nResultado final del Arbol de Recubrimiento Minimo:\n");
        for (Kruskal.Arista a : mst) {
            outputArea.append("  " + a + "\n");
        }
        outputArea.append("Costo total: " + costoTotal + "\n");
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> new GrafoKruskalApp().setVisible(true));
    }
}

class Kruskal {

    static class Arista implements Comparable<Arista> {

        int origen, destino, peso;

        public Arista(int origen, int destino, int peso) {
            this.origen = origen;
            this.destino = destino;
            this.peso = peso;
        }

        @Override
        public int compareTo(Arista otra) {
            return Integer.compare(this.peso, otra.peso);
        }

        @Override
        public String toString() {
            return "(" + origen + " - " + destino + " : " + peso + ")";
        }
    }

    static class UnionFind {

        int[] padre, rango;

        public UnionFind(int n) {
            padre = new int[n];
            rango = new int[n];
            for (int i = 0; i < n; i++) {
                padre[i] = i;
            }
        }

        public int encontrar(int u) {
            if (padre[u] != u) {
                padre[u] = encontrar(padre[u]);
            }
            return padre[u];
        }

        public boolean unir(int u, int v) {
            int raizU = encontrar(u);
            int raizV = encontrar(v);
            if (raizU == raizV) {
                return false;
            }

            if (rango[raizU] < rango[raizV]) {
                padre[raizU] = raizV;
            } else if (rango[raizU] > rango[raizV]) {
                padre[raizV] = raizU;
            } else {
                padre[raizV] = raizU;
                rango[raizU]++;
            }
            return true;
        }
    }
}
```
## Resultado
<img width="662" height="520" alt="image" src="https://github.com/user-attachments/assets/6159b9f8-39c0-46d3-a729-787f307aabb7" />


<img width="669" height="200" alt="image" src="https://github.com/user-attachments/assets/b8f49a05-a158-438d-9b7b-9e4fd2d7cbea" />


