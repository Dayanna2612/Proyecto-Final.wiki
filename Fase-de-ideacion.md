# Simulador de Procesos Aeroportuarios

## Enunciado del problema: 

En un aeropuerto se gestionan múltiples operaciones como aterrizajes, despegues y asignación de puertas. La coordinación de estos procesos requiere una administración eficiente para evitar retrasos o conflictos.
El proyecto busca desarrollar un simulador de procesos aeroportuarios, donde los vuelos se manejen mediante estructuras de datos dinámicas, simulando el funcionamiento de un sistema operativo.

## Objetivo general:
Crear un simulador que gestione vuelos en diferentes estados (en espera, en ejecución y finalizados), aplicando algoritmos de búsqueda y ordenamiento, y analizando su eficiencia.

## Requerimientos funcionales: 

1. Registrar vuelos con código, destino, hora y prioridad.
2. Mostrar todos los vuelos con su estado actual.
3. Agregar vuelos en espera a una cola dinámica.
4. Asignar un vuelo en ejecución desde la cola.
5. Mover vuelos finalizados a una pila.
6. Mostrar los vuelos finalizados.
7. Buscar vuelos por código o destino.
8. Ordenar vuelos por prioridad u hora.
9. Mostrar la eficiencia de los algoritmos usados.
10. Eliminar vuelos del registro global.
11. Reiniciar la simulación vaciando las estructuras.
12. Incluir un menú interactivo con todas las funciones.

## Requerimientos no funcionales
1. El menú debe ser claro y fácil de usar.
2. El tiempo de respuesta no debe superar los tres segundos.
3. El código debe ser modular y estar comentado.
4. Debe permitir manejar hasta 500 vuelos sin pérdida de rendimiento.
5. Se requerirá confirmación antes de eliminar o sobrescribir información.