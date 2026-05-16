# Spec: Habit Tracker

## Objetivo

Crear una app web simple para que una persona registre hábitos personales, marque su cumplimiento diario y vea una señal básica de progreso. La app debe ayudar a responder qué hábitos se propuso sostener, cuáles cumplió hoy y cómo va su continuidad reciente.

## Scope

### Sí entra

- Registro, login y logout con email y password.
- Lista principal de hábitos del usuario autenticado.
- Crear, editar y eliminar hábitos personales.
- Cada hábito tiene nombre y frecuencia básica.
- Marcar un hábito como completado para el día actual.
- Mostrar estado pendiente o completado de cada hábito en la vista principal.
- Mostrar progreso simple por hábito, como racha actual o estado reciente.
- Navegación básica entre acceso, lista de hábitos, creación/edición y progreso.
- Extensión incluida: nota breve al hacer check-in.

### No entra

- Recuperación de contraseña en la primera versión.
- Login con Google, Apple u otros proveedores externos.
- Hábitos compartidos, comunidad, rankings o funciones sociales.
- Edición retroactiva de check-ins de días pasados.
- Estadísticas avanzadas, gráficas históricas o análisis mensual.
- Notificaciones, recordatorios automáticos o calendario completo.
- Pagos, onboarding sofisticado o analíticas de producto.

## Criterios de aceptación

1. Dado que una persona no tiene cuenta, cuando se registra con email y password, entonces puede acceder a la app.

2. Dado que una persona ya tiene cuenta, cuando inicia sesión con credenciales válidas, entonces ve su lista de hábitos.

3. Dado que una persona inició sesión, cuando cierra sesión, entonces deja de ver sus hábitos.

4. Dado que el usuario está autenticado, cuando crea un hábito con nombre y frecuencia, entonces aparece en su lista.

5. Dado que el usuario tiene un hábito, cuando lo edita o elimina, entonces la lista refleja el cambio.

6. Dado que un hábito está pendiente hoy, cuando el usuario hace check-in, entonces queda marcado como completado para hoy.

7. Dado que un hábito ya fue completado hoy, cuando el usuario ve la lista, entonces se distingue de los pendientes.

8. Dado que el usuario consulta un hábito, cuando hay actividad registrada, entonces ve una señal simple de progreso.

9. Dado que el usuario hace check-in, cuando agrega una nota breve, entonces la nota queda asociada a ese check-in.

10. Dado que el usuario navega por la app, cuando cambia entre las vistas principales, entonces puede volver a la lista de hábitos sin perder contexto.

## No-goals

- No se busca una app comercial completa.
- No se evaluará diseño visual premium ni sistema de diseño exhaustivo.
- No se requiere cobertura completa de tests automatizados.
- No se exige responsive perfecto en todos los dispositivos.
- No se optimizará performance más allá de una experiencia razonable para uso básico.
