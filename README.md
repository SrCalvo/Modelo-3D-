# Modelo-3D-
Sistema de Visualización e Interacción de Modelo 3D (GLB) de M4 con Gestión Dinámica de Piezas mediante PHP y MySQL
Descripción:

Este proyecto implementa un sistema web para la importación, visualización e interacción con un modelo 3D en formato GLB generado en Blender, correspondiente a una réplica de un rifle M4.
El sistema permite la conexión dinámica entre las piezas del modelo 3D y una base de datos MySQL, gestionada mediante PHP, con el objetivo de consultar, actualizar y administrar información técnica de cada componente del modelo.

Incluye:

Importación del modelo 3D optimizado en formato GLB.

Lectura e identificación de piezas individuales (nodos/meshes) generadas en Blender.

API interna en PHP para la comunicación entre el frontend 3D y MySQL.

Consultas en tiempo real para obtener datos de cada pieza (materiales, número de serie, estado, información técnica, etc.).

Arquitectura modular para integrar futuras funciones como animaciones, explosión de partes, inspecciones o mantenimiento digital.

Este repositorio contiene el código fuente, la estructura del proyecto y la documentación técnica necesaria para su implementación y escalabilidad.
