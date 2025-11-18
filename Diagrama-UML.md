# Diagrama UML - Diagrama de Clases

A continuación se presenta el diagrama preliminar del sistema. Este diagrama podrá ser actualizado conforme avance la implementación.

```mermaid
classDiagram
    class Vuelo {
      -String codigo
      -String destino
      -String hora
      -int prioridad
      -String estado
    }

    class GestorVuelos {
      +registrarVuelo()
      +mostrarVuelos()
      +buscarVuelo()
      +ordenarVuelos()
      +reiniciarSimulacion()
    }

    class ColaEspera {
      +encolar()
      +desencolar()
      +mostrarCola()
    }

    class PilaFinalizados {
      +push()
      +pop()
      +mostrarPila()
    }

    GestorVuelos --> Vuelo
    GestorVuelos --> ColaEspera
    GestorVuelos --> PilaFinalizados
