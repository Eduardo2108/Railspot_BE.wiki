## Dijkstra o algoritmo de caminos múltiples:
El algoritmo de Dijkstra es utilizado para calcular la ruta más corta entre un nodo del grafo y todos los demás, este algoritmo tiene una eficiencia de O(n^2), además que este algoritmo se caracteriza por elegir el mejor camino posible en cada iteración y de esta manera encontrar la ruta “más barata”, la implementación del algoritmo fue creada sobre listas enlazadas, y se implementó un objeto el cual alberga los elementos requeridos internamente por el algoritmo (un nodo, su predecesor y el peso). Dicho objeto tenía la facilidad de poder almacenar todos los elementos requeridos para el funcionamiento del algoritmo, lo cual permitió simplificar la implementación del mismo. El código del objeto es el siguiente:

![dijkstrahelper](https://user-images.githubusercontent.com/42503164/90294924-dcb1be80-de44-11ea-8c89-0e91aacc85d9.png)

La implementación del algoritmo fue la siguiente:

![dijkstraAlgo](https://user-images.githubusercontent.com/42503164/90294926-dde2eb80-de44-11ea-8b2e-f743d5cf642f.png)
