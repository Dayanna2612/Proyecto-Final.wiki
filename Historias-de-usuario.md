# Historias de Usuario

Las siguientes historias de usuario han sido diseñadas siguiendo el estándar ágil de proyectos de software. Cada historia incluye criterios de aceptación utilizando el formato Gherkin.

---

### Usuario 1 - Registrar vuelo
**Como** operador aeroportuario  
**Quiero** registrar un vuelo con código, destino, hora y prioridad  
**Para** gestionarlo dentro del sistema de simulación  

**Criterios de aceptación**
- Given el sistema está activo
- When ingreso datos válidos de un vuelo
- Then el vuelo se registra correctamente en el listado general y en la cola de espera

---

### Usuario 2 - Mostrar vuelos
**Como** operador  
**Quiero** visualizar todos los vuelos con su estado actual  
**Para** monitorear el flujo de procesamiento  

**Criterios de aceptación**
- Given existen vuelos registrados
- When selecciono la opción "Mostrar"
- Then el sistema muestra la lista organizada por estados: en espera, en ejecución y finalizados

---

### Usuario 3 - Encolar vuelo en espera
**Como** operador  
**Quiero** agregar vuelos nuevos a una cola dinámica  
**Para** mantener un orden de atención por prioridad o turno  

**Criterios de aceptación**
- Given el vuelo está registrado
- When selecciono "Agregar a espera"
- Then el vuelo se agrega a la cola de espera

---

### Usuario 4 - Ejecutar vuelo
**Como** operador  
**Quiero** asignar un vuelo en ejecución desde la cola  
**Para** simular su procesamiento operativo  

**Criterios de aceptación**
- Given la cola no está vacía
- When selecciono "Ejecutar vuelo"
- Then el primer vuelo de la cola pasa a estado "en ejecución"

---

### Usuario 5 - Finalizar vuelo
**Como** operador  
**Quiero** mover un vuelo procesado a una pila de finalizados  
**Para** mantener el histórico del proceso  

**Criterios de aceptación**
- Given un vuelo está en ejecución
- When selecciono "Finalizar vuelo"
- Then el vuelo se mueve a la pila de vuelos finalizados

---

### Usuario 6 - Buscar vuelos
**Como** operador  
**Quiero** buscar vuelos por código o destino  
**Para** encontrarlos rápidamente dentro del sistema  

**Criterios de aceptación**
- Given existen vuelos registrados
- When ingreso un código o destino
- Then el sistema me muestra el resultado coincidente o un mensaje de no encontrado

---

### Usuario 7 - Ordenar vuelos
**Como** operador  
**Quiero** ordenar vuelos por horario o prioridad  
**Para** optimizar la toma de decisiones operativas  

**Criterios de aceptación**
- Given hay vuelos registrados
- When selecciono el tipo de ordenamiento
- Then el sistema muestra la lista ordenada correctamente

---

### Usuario 8 - Reiniciar simulación
**Como** operador  
**Quiero** limpiar todas las estructuras de datos  
**Para** reiniciar el sistema desde cero ante una nueva jornada  

**Criterios de aceptación**
- Given confirmo la acción
- When se ejecuta el reinicio
- Then se vacían la lista, la cola y la pila correctamente
