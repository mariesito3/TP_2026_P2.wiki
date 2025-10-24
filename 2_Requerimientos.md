# Requerimientos funcionales

1. El sistema debe permitir registrar nuevos usuarios con nombre, edad, y objetivos de entrenamiento.

2. El sistema debe permitir registrar entrenadores con su nombre y especialidad.

3. El sistema debe permitir crear ejercicios con su nombre, repeticiones, numero de series y tiempo de descanso.

4. El sistema debe permitir crear rutinas de entrenamiento (nombre, ejercicios, duración).

5. El sistema debe permitir asignar una rutina y un entrenador a un usuario específico.

6. El sistema debe permitir mostrar qué entrenador está asignado a cada usuario.

7. El sistema debe permitir buscar usuarios, entrenadores y rutinas por su nombre.

# Requerimientos no funcionales

1. La interfaz debe ser de línea de comandos (consola), clara y amigable.

2. El código debe estar estructurado siguiendo principios SOLID.

3. El sistema debe ser fácilmente extensible para futuras funcionalidades (como
monitoreo de progreso).

4. Debe incluir pruebas unitarias para los casos principales.

##Entradas y salidas
Elemento Entradas esperadas Salidas esperadas
Usuario Nombre, edad, objetivo Asignación de rutina, Objeto

Usuario

Ejercicio Nombre, repeticiones, series,

descanso Objeto ejercicio

Rutina Nombre, duración, lista de

ejercicios

Agregar Ejercicios, Obtener Lista
de Ejercicios

Entrenador Nombre, especialidad

Crear Lista de usuarios asignados,
Obtener Lista de Usuarios
Asignados

Sistema

Comandos del administrador
(registro de usuarios, registro de
entrenadores, asignación de
rutinas, asignación de
entrenadores, búsqueda de
usuarios, entrenadores y rutinas)

Mensajes de éxito y reportes