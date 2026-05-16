# Spec: Habit Tracker

## Objetivo

Una app web para personas que quieren sostener hábitos diarios o semanales, registrar check-ins y visualizar su progreso mediante rachas, sin funciones sociales ni gamificación compleja.

## Scope

### Sí entra

- Registro de usuario con email y password.
- Login y logout.
- CRUD de hábitos personales.
- Hábitos con frecuencia diaria o semanal.
- Check-in del día actual.
- Vista de progreso con racha actual.
- Extensión: notas breves al hacer check-in.
- Persistencia de datos del usuario.

### No entra

- Login con Google, Apple u OAuth.
- Hábitos compartidos entre usuarios.
- Feed social o comunidad.
- Notificaciones push.
- Calendario mensual completo.
- Estadísticas avanzadas.
- Gamificación con puntos, niveles o recompensas.
- App móvil nativa.

## Criterios de aceptación

1. Dado que una persona no tiene cuenta, cuando ingresa email, password válido y confirma registro, entonces se crea su cuenta y puede acceder a la app.

2. Dado que una persona ya tiene cuenta, cuando ingresa email y password correctos, entonces entra a la vista principal de hábitos.

3. Dado que una persona inició sesión, cuando hace click en “Cerrar sesión”, entonces vuelve a la pantalla de login y ya no puede ver sus hábitos sin autenticarse de nuevo.

4. Dado que el usuario está autenticado, cuando crea un hábito con nombre y frecuencia diaria o semanal, entonces el hábito aparece en su lista de hábitos.

5. Dado que el usuario intenta crear un hábito sin nombre, cuando presiona “Guardar”, entonces se muestra un error y el hábito no se crea.

6. Dado que el usuario tiene hábitos creados, cuando entra a la vista principal, entonces ve cada hábito con nombre, descripción opcional, frecuencia, estado del día actual y racha actual.

7. Dado que el usuario tiene un hábito existente, cuando edita su nombre, descripción o frecuencia y guarda, entonces la lista muestra el hábito actualizado.

8. Dado que el usuario tiene un hábito existente, cuando confirma eliminarlo, entonces el hábito deja de aparecer en su lista.

9. Dado que el usuario tiene un hábito diario pendiente hoy, cuando hace check-in, entonces el hábito queda marcado como completado para el día actual.

10. Dado que el usuario ya hizo check-in de un hábito hoy, cuando intenta marcarlo otra vez, entonces no se crea un segundo check-in para la misma fecha.

11. Dado que el usuario hizo check-in de un hábito diario durante N días consecutivos terminando en hoy, cuando ve el progreso, entonces la racha actual muestra N.

12. Dado que el usuario no hizo check-in de un hábito diario hoy, cuando ve el progreso, entonces la racha actual no cuenta el día actual como completado.

13. Dado que el usuario tiene un hábito semanal, cuando hace al menos un check-in dentro de la semana actual, entonces esa semana cuenta como completada para ese hábito.

14. Dado que el usuario hace check-in de un hábito, cuando escribe una nota breve y guarda, entonces la nota queda asociada a ese check-in.

15. Dado que un check-in tiene nota guardada, cuando el usuario consulta el historial reciente del hábito, entonces puede ver la nota asociada a ese día.

## No-goals

- No habrá autenticación con Google, Apple ni proveedores externos.
- No habrá funcionalidades sociales, rankings ni hábitos compartidos.
- No habrá notificaciones push ni recordatorios automáticos.
- No habrá calendario mensual completo en esta versión.
- No habrá estadísticas avanzadas como gráficas históricas o porcentajes mensuales.
- No habrá app móvil nativa.
- No habrá edición retroactiva de check-ins de fechas pasadas.
