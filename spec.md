# Spec — Habit Tracker

## 1. Nombre del proyecto

Habit Tracker

---

## 2. Objetivo del producto

Crear una aplicación web que permita a una persona registrar hábitos, marcarlos como completados día por día y visualizar su progreso de forma sencilla.

El objetivo principal es ayudar al usuario a construir constancia mediante seguimiento diario, rachas y una vista clara de sus hábitos activos.

---

## 3. Problema que resuelve

Muchas personas quieren crear hábitos nuevos, pero pierden seguimiento porque no tienen una forma simple de visualizar su progreso diario.

El Habit Tracker busca resolver esto con una herramienta ligera donde el usuario pueda:

- Definir qué hábitos quiere trabajar.
- Marcar si cumplió o no cada hábito en el día.
- Ver su progreso reciente.
- Mantener motivación mediante rachas.

---

## 4. Usuario objetivo

Personas que quieren mejorar su rutina personal y necesitan una herramienta simple para dar seguimiento a hábitos diarios.

Ejemplos:

- Una persona que quiere tomar más agua.
- Una persona que quiere leer todos los días.
- Una persona que quiere hacer ejercicio.
- Una persona que quiere meditar o dormir mejor.

---

## 5. Alcance del MVP

El MVP debe permitir que un usuario pueda gestionar hábitos básicos y registrar su cumplimiento diario.

### Incluye

- Crear un hábito.
- Ver la lista de hábitos.
- Marcar un hábito como completado en el día actual.
- Desmarcar un hábito si se marcó por error.
- Editar un hábito.
- Eliminar un hábito.
- Ver la racha actual de cada hábito.
- Ver el historial básico de los últimos 7 días.
- Guardar la información de forma persistente.

### No incluye en el MVP

- Login o registro de usuarios.
- Sincronización en la nube.
- Notificaciones push.
- Recordatorios por correo.
- Compartir progreso en redes sociales.
- Estadísticas avanzadas.
- Gamificación compleja.
- App móvil nativa.

---

## 6. Funcionalidades principales

### 6.1 Crear hábito

El usuario puede crear un nuevo hábito con la siguiente información:

- Nombre del hábito.
- Descripción opcional.
- Frecuencia.
- Fecha de creación.
- Estado activo.

Ejemplo:

```txt
Nombre: Tomar agua
Descripción: Tomar 2 litros de agua al día
Frecuencia: Diario
```

#### Reglas

- El nombre del hábito es obligatorio.
- El nombre no debe estar vacío.
- El nombre debe tener máximo 60 caracteres.
- La descripción es opcional.
- Al crearse, el hábito queda activo por defecto.

---

### 6.2 Ver hábitos

El usuario puede ver una lista de sus hábitos activos.

Cada hábito debe mostrar:

- Nombre.
- Descripción, si existe.
- Estado del día actual: completado o pendiente.
- Racha actual.
- Acciones disponibles: completar, editar, eliminar.

---

### 6.3 Marcar hábito como completado

El usuario puede marcar un hábito como completado para el día actual.

#### Reglas

- Un hábito solo puede marcarse una vez por día.
- Si ya está completado, debe mostrarse como completado.
- El usuario puede desmarcarlo si fue un error.

---

### 6.4 Editar hábito

El usuario puede modificar la información básica de un hábito.

Campos editables:

- Nombre.
- Descripción.
- Frecuencia.
- Estado activo/inactivo.

#### Reglas

- No se debe perder el historial del hábito al editarlo.
- El nombre sigue siendo obligatorio.
- Si un hábito se desactiva, ya no aparece en la lista principal de hábitos activos.

---

### 6.5 Eliminar hábito

El usuario puede eliminar un hábito.

#### Reglas

- Antes de eliminar, debe mostrarse una confirmación.
- Al eliminar el hábito, también se elimina su historial.
- Esta acción no se puede deshacer en el MVP.

---

### 6.6 Ver historial de 7 días

El usuario puede ver si cumplió o no cada hábito durante los últimos 7 días.

La vista puede ser una tabla sencilla:

```txt
Hábito        Lun   Mar   Mié   Jue   Vie   Sáb   Dom
Tomar agua    ✓     ✓     -     ✓     ✓     -     ✓
Leer          -     ✓     ✓     ✓     -     -     ✓
```

#### Reglas

- Se muestra únicamente el historial de hábitos activos.
- Un día completado se representa con un indicador visual.
- Un día no completado se representa como pendiente o vacío.

---

### 6.7 Calcular racha actual

La aplicación debe calcular cuántos días consecutivos lleva el usuario completando un hábito.

Ejemplo:

```txt
Si el usuario completó el hábito lunes, martes y miércoles, la racha es 3.
Si el jueves no lo completa, la racha vuelve a 0.
```

#### Reglas

- La racha se calcula por hábito.
- Solo cuentan días consecutivos completados.
- La racha se rompe cuando hay un día sin completar.
- Para el MVP, la racha se calcula únicamente sobre hábitos diarios.

---

## 7. Modelo de datos inicial

### Habit

```ts
type Habit = {
  id: string;
  name: string;
  description?: string;
  frequency: "daily";
  isActive: boolean;
  createdAt: string;
  updatedAt: string;
};
```

### HabitLog

```ts
type HabitLog = {
  id: string;
  habitId: string;
  date: string;
  completed: boolean;
};
```

---

## 8. Estados principales de la aplicación

### Estado vacío

Cuando el usuario no tiene hábitos creados, debe ver un mensaje como:

```txt
Aún no tienes hábitos registrados. Crea tu primer hábito para empezar.
```

Debe mostrarse un botón para crear un hábito.

### Estado con hábitos pendientes

Cuando existen hábitos, pero aún no se han completado en el día actual, se muestran como pendientes.

### Estado con hábitos completados

Cuando el usuario marca un hábito como completado, debe cambiar visualmente su estado.

### Estado de error

Si ocurre un error al guardar, editar o eliminar información, debe mostrarse un mensaje simple:

```txt
No pudimos guardar los cambios. Intenta nuevamente.
```

---

## 9. Reglas de negocio

1. Un hábito debe tener un nombre obligatorio.
2. Un hábito activo aparece en la lista principal.
3. Un hábito inactivo no aparece en la lista principal.
4. Un hábito solo puede tener un registro por día.
5. La racha se calcula con base en días consecutivos completados.
6. El historial de cumplimiento pertenece a un hábito específico.
7. Si se elimina un hábito, se elimina también su historial.
8. Para el MVP, todos los hábitos son diarios.

---

## 10. Flujos principales

### 10.1 Crear un hábito

1. El usuario entra a la aplicación.
2. Da clic en “Crear hábito”.
3. Ingresa el nombre del hábito.
4. Opcionalmente ingresa una descripción.
5. Guarda el hábito.
6. El hábito aparece en la lista principal.

### 10.2 Completar un hábito

1. El usuario ve su lista de hábitos.
2. Identifica un hábito pendiente.
3. Da clic en “Completar”.
4. El hábito cambia a estado completado.
5. La racha se actualiza.

### 10.3 Editar un hábito

1. El usuario selecciona un hábito.
2. Da clic en “Editar”.
3. Modifica los campos necesarios.
4. Guarda los cambios.
5. El hábito actualizado aparece en la lista.

### 10.4 Eliminar un hábito

1. El usuario selecciona un hábito.
2. Da clic en “Eliminar”.
3. La aplicación muestra confirmación.
4. El usuario confirma.
5. El hábito desaparece de la lista.

---

## 11. Requisitos funcionales

### RF01 — Crear hábito

El sistema debe permitir crear un hábito con nombre, descripción opcional y frecuencia diaria.

### RF02 — Listar hábitos

El sistema debe mostrar todos los hábitos activos del usuario.

### RF03 — Editar hábito

El sistema debe permitir modificar nombre, descripción y estado del hábito.

### RF04 — Eliminar hábito

El sistema debe permitir eliminar un hábito previa confirmación.

### RF05 — Completar hábito

El sistema debe permitir marcar un hábito como completado para el día actual.

### RF06 — Desmarcar hábito

El sistema debe permitir desmarcar un hábito completado en el día actual.

### RF07 — Ver racha

El sistema debe mostrar la racha actual de cada hábito.

### RF08 — Ver historial

El sistema debe mostrar el historial de cumplimiento de los últimos 7 días.

### RF09 — Persistencia

El sistema debe guardar los hábitos y registros para que no se pierdan al recargar la página.

---

## 12. Requisitos no funcionales

### RNF01 — Simplicidad

La interfaz debe ser sencilla y fácil de entender sin explicación previa.

### RNF02 — Persistencia local

Para el MVP, la información puede almacenarse en localStorage o una base de datos simple, según la arquitectura definida después.

### RNF03 — Responsividad

La aplicación debe poder usarse en desktop y mobile.

### RNF04 — Performance

La aplicación debe cargar rápido y responder de forma inmediata en acciones básicas como completar hábitos.

### RNF05 — Mantenibilidad

El código debe organizarse de forma clara para permitir agregar nuevas funcionalidades en el futuro.

### RNF06 — Accesibilidad básica

Los botones, inputs y mensajes deben ser entendibles y navegables.

---

## 13. Criterios de aceptación

### Crear hábito

- Dado que el usuario está en la aplicación,
- cuando ingresa un nombre válido y guarda,
- entonces el hábito aparece en la lista principal.

### Validar nombre obligatorio

- Dado que el usuario intenta crear un hábito sin nombre,
- cuando presiona guardar,
- entonces el sistema muestra un mensaje de error.

### Completar hábito

- Dado que existe un hábito pendiente,
- cuando el usuario lo marca como completado,
- entonces el hábito aparece como completado en el día actual.

### Evitar duplicados por día

- Dado que un hábito ya fue completado hoy,
- cuando el usuario intenta completarlo otra vez,
- entonces no se crea un segundo registro para el mismo día.

### Desmarcar hábito

- Dado que un hábito está completado hoy,
- cuando el usuario lo desmarca,
- entonces el hábito vuelve a estado pendiente.

### Ver racha

- Dado que un hábito fue completado varios días consecutivos,
- cuando el usuario ve la lista,
- entonces se muestra la racha actual correcta.

### Eliminar hábito

- Dado que existe un hábito,
- cuando el usuario confirma su eliminación,
- entonces el hábito deja de aparecer en la lista.

---

## 14. Suposiciones

- El MVP será usado por una sola persona.
- No se requiere autenticación en esta primera versión.
- Todos los hábitos serán diarios.
- La fecha se manejará con base en la fecha local del usuario.
- El historial inicial será limitado a los últimos 7 días.
- La persistencia puede resolverse inicialmente de forma local.

---

## 15. Fuera de alcance

Las siguientes funcionalidades no se construirán en el MVP:

- Login.
- Registro de usuarios.
- Multiusuario.
- Notificaciones.
- Estadísticas mensuales.
- Calendario completo.
- Integraciones externas.
- Compartir hábitos.
- Personalización visual avanzada.
- Metas semanales o mensuales.
- Frecuencias personalizadas.

---

## 16. Riesgos y preguntas abiertas

### Riesgos

- El cálculo de rachas puede complicarse si después se agregan frecuencias semanales o personalizadas.
- El uso de localStorage puede quedarse corto si el producto crece.
- El manejo de fechas puede generar errores si no se define claramente el formato.
- Eliminar hábitos de forma permanente puede ser riesgoso para el usuario.

### Preguntas abiertas

- ¿Más adelante se necesitará login?
- ¿Se debe permitir archivar hábitos en lugar de eliminarlos?
- ¿Se agregarán hábitos semanales o personalizados?
- ¿Se necesitará una vista mensual tipo calendario?
- ¿Se desea mostrar estadísticas más avanzadas en futuras versiones?

---

## 17. Métricas de éxito del MVP

El MVP se considera exitoso si el usuario puede:

- Crear al menos un hábito.
- Completar hábitos diariamente.
- Ver si cumplió o no sus hábitos en los últimos 7 días.
- Entender su progreso sin instrucciones externas.
- Conservar su información después de recargar la página.

---

## 18. Versión inicial

Esta spec define la primera versión del Habit Tracker.

El enfoque principal es construir una base simple, clara y mantenible antes de agregar funcionalidades más complejas.