# Generación procedural de mapas en 2D

[![Unity Version](https://img.shields.io/badge/Unity-6.0.0.18f1-blue)](https://unity.com/)
[![C#](https://img.shields.io/badge/C%23-9.0-purple)](https://learn.microsoft.com/es-es/dotnet/csharp/)
[![Status](https://img.shields.io/badge/status-completed-brightgreen)](https://github.com/Thector4/TFG-Generacion-procedural-de-mapas)

Trabajo de Fin de Grado del **Grado en Diseño y Desarrollo de Videojuegos** de la **Universidad San Jorge (USJ)**.

[Español](#español) | [English](#english)

---

# Español

## Descripción

Este proyecto estudia e implementa dos técnicas de **generación procedural de mapas 2D** mediante Unity y C#.

El objetivo es generar mazmorras compuestas por diferentes habitaciones conectadas entre sí, explorando dos enfoques distintos:

- **Generación basada en grafos:** utiliza algoritmos de teoría de grafos para organizar y conectar las habitaciones.
- **Generación mediante BSP (Binary Space Partitioning):** divide recursivamente el espacio para distribuir las habitaciones y establecer sus conexiones.

Ambos sistemas permiten generar distribuciones de mazmorras diferentes mediante procedimientos automatizados.

## Resultados

### Sistema basado en grafos

Resultado de una mazmorra generada mediante el sistema basado en grafos:

![Resultado de generación mediante grafos](docs/images/FinalDungeon_Graph.png)

El sistema contempla diferentes tipos de habitaciones:

| Inicial | Fácil | Normal |
|:---:|:---:|:---:|
| ![Habitación inicial](docs/images/InitRoom_Graph.png) | ![Habitación fácil](docs/images/EasyRoom_Graph.png) | ![Habitación normal](docs/images/MediumRoom_Graph.png) |

| Difícil | Boss |
|:---:|:---:|
| ![Habitación difícil](docs/images/HardRoom_Graph.png) | ![Habitación Boss](docs/images/BossRoom_Graph.png) |

### Sistema BSP

Resultado de una mazmorra generada mediante Binary Space Partitioning:

![Resultado de generación mediante BSP](docs/images/FinalDungeon_BSP.png)

A diferencia del sistema basado en grafos, este generador incorpora un tipo adicional de habitación: la sala del tesoro. Las habitaciones se crean a partir de la partición del espacio y posteriormente se les asigna un tipo.

El sistema contempla seis tipos de habitaciones: inicial, fácil, normal, difícil, Boss y tesoro. Su asignación sigue diferentes criterios: por ejemplo, la habitación inicial se sitúa en la zona más cercana al centro del mapa, mientras que la habitación Boss se coloca en la más alejada de esta. Las habitaciones fáciles y las de tesoro se seleccionan aleatoriamente, mientras que las difíciles se distribuyen cerca de la habitación Boss.

Cada tipo de habitación cuenta además con una decoración característica. Por ejemplo, las habitaciones del tesoro contienen una mayor cantidad de cofres, mientras que otras pueden incluir antorchas, monedas o llaves.

## Técnicas implementadas

### Generación basada en grafos

Se han implementado tres algoritmos para determinar las conexiones entre habitaciones:

- **Prim:** construcción de un árbol de expansión mínima.
- **Prim optimizado:** variante de Prim que utiliza una estructura de prioridades para mejorar la selección de conexiones.
- **Kruskal:** construcción de un árbol de expansión mínima mediante la selección ordenada de aristas.

También se han explorado diferentes distribuciones espaciales para organizar las habitaciones.

### Binary Space Partitioning (BSP)

Este sistema utiliza la partición binaria del espacio para generar la estructura de la mazmorra.

Sus principales etapas son:

- Subdivisión recursiva del espacio.
- Generación de habitaciones dentro de las regiones resultantes.
- Conexión de habitaciones mediante pasillos.
- Construcción de paredes y esquinas utilizando bitmasking.

## Tecnologías utilizadas

- **Unity 6.0.0.18f1**
- **C# 9.0**
- **Visual Studio 2022**
- **Unity Tilemaps** para la representación de los mapas 2D.

## Estructura del proyecto

```text
TFG-Generacion-procedural-de-mapas/
├── Proyecto/
│   └── Assets/
│       └── TFG/
│           ├── BSP/
│           │   ├── Editor/
│           │   ├── Scripts/
│           │   ├── Tiles/
│           │   └── _Sprites/
│           ├── Graph-Based/
│           │   ├── Prefabs/
│           │   ├── Scripts/
│           │   └── Sprites/
│           └── Scene/
├── docs/
│   └── images/
├── README.md
└── TFG_GeneraciónProceduralDeMapas.pdf
```

## Documentación

La memoria completa del Trabajo de Fin de Grado está disponible en el repositorio:

[**Consultar memoria del TFG (PDF)**](TFG_GeneraciónProceduralDeMapas.pdf)

En ella se recoge el estudio de las técnicas de generación procedural, el diseño e implementación de los sistemas y el análisis de los resultados obtenidos.

## Referencias

- [Sunny Valley Studio - Unity Procedural Dungeon Generation 2D](https://www.youtube.com/watch?v=-QOCX6SVFsk). Referencia utilizada para el desarrollo de partes del sistema BSP.
- [Ondrej Nepozitek - Procedural Generation](https://ondra.nepozitek.cz/). Referencia sobre generación procedural de mazmorras basada en grafos.

## Autor

**Héctor Anguita Domingo**

Grado en Diseño y Desarrollo de Videojuegos  
Universidad San Jorge (USJ)

---

# English

## Description

This project explores and implements two **2D procedural map generation techniques** using Unity and C#.

The main objective is to generate dungeons consisting of interconnected rooms, exploring two different approaches:

- **Graph-based generation:** uses graph theory algorithms to organise and connect rooms.
- **Binary Space Partitioning (BSP):** recursively divides the available space to distribute rooms and establish connections between them.

Both systems allow different dungeon layouts to be generated automatically.

## Results

### Graph-based system

Example of a dungeon generated using the graph-based system:

![Graph-based dungeon generation result](docs/images/FinalDungeon_Graph.png)

The system includes different room types:

| Start | Easy | Normal |
|:---:|:---:|:---:|
| ![Start room](docs/images/InitRoom_Graph.png) | ![Easy room](docs/images/EasyRoom_Graph.png) | ![Normal room](docs/images/MediumRoom_Graph.png) |

| Hard | Boss |
|:---:|:---:|
| ![Hard room](docs/images/HardRoom_Graph.png) | ![Boss room](docs/images/BossRoom_Graph.png) |

### BSP system

Example of a dungeon generated using Binary Space Partitioning:

![BSP dungeon generation result](docs/images/FinalDungeon_BSP.png)

Unlike the graph-based system, this generator introduces an additional room type: the treasure room. Rooms are created by partitioning the available space and are subsequently assigned a specific type.

The system includes six room types: start, easy, normal, hard, boss and treasure. Room assignment follows different criteria. For example, the starting room is placed in the region closest to the centre of the map, whereas the boss room is placed in the region furthest from it. Easy and treasure rooms are selected randomly, while hard rooms are distributed near the boss room.

Each room type also has its own distinctive decoration. For instance, treasure rooms contain a greater number of chests, while other rooms may include torches, coins or keys.

## Implemented techniques

### Graph-based generation

Three algorithms have been implemented to determine the connections between rooms:

- **Prim:** constructs a minimum spanning tree.
- **Optimised Prim:** a variation of Prim that uses a priority structure to improve connection selection.
- **Kruskal:** constructs a minimum spanning tree by selecting edges in sorted order.

Different spatial distributions have also been explored to organise the rooms.

### Binary Space Partitioning (BSP)

This system uses binary space partitioning to generate the dungeon layout.

Its main stages are:

- Recursive space subdivision.
- Room generation within the resulting regions.
- Room connections through corridors.
- Wall and corner construction using bitmasking.

## Technologies

- **Unity 6.0.0.18f1**
- **C# 9.0**
- **Visual Studio 2022**
- **Unity Tilemaps** for 2D map representation.

## Project structure

```text
TFG-Generacion-procedural-de-mapas/
├── Proyecto/
│   └── Assets/
│       └── TFG/
│           ├── BSP/
│           │   ├── Editor/
│           │   ├── Scripts/
│           │   ├── Tiles/
│           │   └── _Sprites/
│           ├── Graph-Based/
│           │   ├── Prefabs/
│           │   ├── Scripts/
│           │   └── Sprites/
│           └── Scene/
├── docs/
│   └── images/
├── README.md
└── TFG_GeneraciónProceduralDeMapas.pdf
```

## Documentation

The complete Bachelor's Degree Final Project report is available in the repository:

[**View the Final Project Report (PDF)**](TFG_GeneraciónProceduralDeMapas.pdf)

The report covers the study of procedural generation techniques, the design and implementation of both systems, and the analysis of the results obtained.

## References

- [Sunny Valley Studio - Unity Procedural Dungeon Generation 2D](https://www.youtube.com/watch?v=-QOCX6SVFsk). Reference used for the development of parts of the BSP system.
- [Ondrej Nepozitek - Procedural Generation](https://ondra.nepozitek.cz/). Reference on graph-based procedural dungeon generation.

## Author

**Héctor Anguita Domingo**

Bachelor's Degree in Video Game Design and Development  
Universidad San Jorge (USJ)
