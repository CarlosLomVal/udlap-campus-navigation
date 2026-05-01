# Sistema de Navegación del Campus UDLAP

Aplicación con interfaz gráfica que calcula la ruta más corta entre 
edificios del campus de la Universidad de las Américas Puebla mediante 
el algoritmo de Dijkstra, integrando una base de datos relacional para 
la gestión de edificios, caminos y rutas.

> Proyecto integrador para los cursos de Matemáticas Discretas y 
> Bases de Datos — Primavera 2025.

## Características principales

- **Algoritmo de Dijkstra** implementado sobre una matriz de adyacencia 
  ponderada para calcular la ruta más corta entre cualquier par de 
  edificios del campus.
- **Interfaz gráfica en Java Swing** con dos ventanas: bienvenida y 
  selector de origen/destino con visualización del mapa del campus.
- **Base de datos relacional en SQL** con cuatro tablas (Edificio, 
  Camino, Mejor_Ruta, Peor_Ruta) cumpliendo con la Tercera Forma Normal.
- **10 consultas SQL implementadas** incluyendo búsquedas por nombre, 
  filtros por distancia, INNER JOINs comparativos, ordenamientos, 
  inserciones y actualizaciones.

## Stack tecnológico

- **Lenguaje:** Java (interfaz y algoritmo)
- **Base de datos:** SQL
- **GUI:** Java Swing
- **IDE:** NetBeans

## Estructura del grafo

El sistema modela el campus como un grafo conexo no dirigido con 
7 nodos (edificios) y aristas ponderadas por distancia en metros:

| Nodo | Edificio                          |
|------|-----------------------------------|
| A    | Edificio de Humanidades           |
| B    | Edificio de Ingenierías           |
| C    | Auditorio Guillermo y Sofía Jenkins |
| D    | Edificio de Negocios              |
| E    | Biblioteca                        |
| F    | Cafetería                         |
| G    | Edificio de Medicina              |

## Modelo de datos

La base de datos sigue un esquema relacional normalizado:

- **Edificio** — Id_Edificio (PK), Nombre_Edificio
- **Camino** — Id_Caminos (PK), Nombre_Caminos (UNIQUE), Distancia
- **Mejor_Ruta** — Id_Mejor_Ruta (PK), Nombre_Mejor_Ruta, Distancia
- **Peor_Ruta** — Id_Peor_Ruta (PK), Nombre_Peor_Ruta, Distancia

## Validación

El sistema fue validado con tres casos de prueba:

1. Cafetería → Edificio de Negocios (300m vía Biblioteca)
2. Edificio de Ingeniería → Biblioteca (1000m vía Humanidades, 
   Auditorio y Cafetería)
3. Edificio de Medicina → Auditorio (900m vía Negocios, Biblioteca 
   y Cafetería)

En los tres casos, el algoritmo retornó la ruta más corta esperada.

## Consideraciones

Las imágenes de la institución no se incluyen por derechos de autor; reemplazar con imágenes propias en la carpeta src/main/resources/images/
