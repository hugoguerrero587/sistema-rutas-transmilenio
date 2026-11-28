# Sistema inteligente de rutas de TransMilenio

## 1. Descripción del proyecto

Este proyecto se enfoca en desarrollar un sistema inteligente basado en conocimiento, se utiliza Python, para encontrar rutas entre estaciones de TransMilenio en Bogotá mediante el algoritmo de búsqueda A* (A estrella).

El sistema utiliza una base de conocimiento con las estaciones, conexiones y reglas lógicas que permiten validar los recorridos.

## 2. Objetivo

el Objetivo es implementar un sistema que permita encontrar una ruta entre dos estaciones, verifica las conexiones disponibles y calcula el costo del recorrido.

## 3. Tecnologías utilizadas

- Python.
- Google Colab.
- Biblioteca `heapq` para gestionar la prioridad.
- Algoritmo de búsqueda A*.

## 4. Base de conocimiento

Se utiliza solo un segmento de ejemplo compuesto por diez estaciones:

- Calle 72
- Flores
- Calle 63
- Marly
- Avenida 39
- Calle 26
- San Diego
- Avenida Jiménez
- Museo del Oro
- Aguas

Las conexiones funcionan en ambos sentidos y tienen un costo de 4 unidades cada una.

## 5. Reglas lógicas

El sistema implementa tres reglas:

1. **Regla 1:** verifica que la estación exista en la base de conocimiento.
2. **Regla 2:** comprueba que exista una conexión directa entre dos estaciones.
3. **Regla 3:** identifica si el desplazamiento requiere realizar un transbordo.

## 6. Algoritmo de búsqueda

Se implementa el algoritmo A*, que utiliza el costo acumulado del recorrido y una estimación del costo restante para orientar la búsqueda de la ruta.

La función de evaluación utiliza la fórmula:

**f(n) = g(n) + h(n)**

Donde:
- g(n): costo acumulado desde el origen.
- h(n): estimación del costo restante hasta el destino.

## 7. Ejecución del proyecto

El proyecto se encuentra en el archivo `Sistema_Inteligente_Trasmilenio.ipynb`.

Para ejecutarlo:

1. Ingresar a Google Colab.
2. Seleccionar la opción para abrir o cargar un notebook.
3. Cargar el archivo `Sistema_Inteligente_Trasmilenio.ipynb`.
4. Ejecutar las celdas en orden, desde el inicio hasta el final.
5. Consultar los resultados de las pruebas.

## 8. Pruebas realizadas

Se realizaron cinco pruebas para verificar el funcionamiento del sistema:

1. Validación de las reglas lógicas.
2. Búsqueda de ruta desde Calle 72 hasta Aguas.
3. Búsqueda de ruta en sentido contrario, desde Aguas hasta Calle 72.
4. Búsqueda cuando el origen y el destino son la misma estación.
5. Validación de estaciones inexistentes.

## 9. Archivo del proyecto

- `Sistema_Inteligente_Trasmilenio.ipynb`: contiene la base de conocimiento, las reglas lógicas, la implementación del algoritmo A* y las pruebas realizadas.
