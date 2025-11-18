# Historias de Usuario

A continuación se listan las historias de usuario del simulador de procesos aeroportuarios, redactadas bajo el estándar ágil.

---

## Usuario 1 - Registrar vuelo
**Como** operador aeroportuario  
**Quiero** registrar un vuelo con código, destino, hora y prioridad  
**Para** añadirlo al sistema y gestionarlo adecuadamente  

### Criterios de aceptación (Gherkin):
- Given el sistema está activo
- When ingreso datos válidos del vuelo
- Then el sistema almacena el vuelo y lo agrega a la cola de espera

---

## Usuario 2 - Mostrar vuelos
**Como** operador  
**Quiero** ver la lista de vuelos con su estado actual  
**Para** conocer la situación de operación

### Criterios de aceptación:
- Given existen vuelos registrados
- When selecciono la opción "Mostrar"
- Then el sistema muestra la lista agrupada por estados
