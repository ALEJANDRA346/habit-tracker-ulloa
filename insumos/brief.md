# Brief: Habit Tracker

## 1. El problema

Muchas personas quieren construir hábitos diarios, pero pierden continuidad porque no tienen una forma simple de registrar avances y ver si están sosteniendo el compromiso. Las herramientas genéricas de notas o calendarios obligan a inventar un sistema manual, y muchas apps de hábitos agregan demasiada gamificación, métricas o presión social para una necesidad que debería sentirse ligera.

Este producto busca resolver el seguimiento básico de hábitos personales: crear hábitos, marcarlos como cumplidos y entender el progreso reciente. El foco no es motivación compleja ni comunidad, sino un espacio claro para saber "qué me propuse" y "qué cumplí".

## 2. Núcleo obligatorio

1. Registro y acceso de usuario
Cada persona debe poder crear una cuenta, iniciar sesión y salir de la app para ver solo sus propios hábitos. La experiencia debe ser suficiente para proteger datos personales sin convertirse en un sistema de identidad complejo.
Decisiones abiertas: ¿se permitirá solo email y password o también recuperación de contraseña desde la primera versión?

2. Gestión de hábitos
El usuario debe poder crear, ver, editar y eliminar hábitos personales. Cada hábito debe tener la información mínima necesaria para entender qué se quiere sostener y con qué frecuencia general.
Decisiones abiertas: ¿qué campos son realmente obligatorios para crear un hábito útil sin complicar el formulario?

3. Check-in diario
El usuario debe poder marcar el cumplimiento de un hábito para el día actual desde una vista principal. La app debe comunicar claramente qué hábitos ya fueron completados y cuáles siguen pendientes.
Decisiones abiertas: ¿se permitirá desmarcar un check-in hecho por error durante el mismo día?

4. Vista de progreso
El usuario debe poder ver una señal simple de avance por hábito, como estado reciente o racha actual. Esta vista debe ayudar a entender continuidad sin exigir análisis avanzado.
Decisiones abiertas: ¿la racha se calculará solo para hábitos diarios o también para hábitos semanales?

5. Experiencia base de navegación
La app debe tener una estructura sencilla para moverse entre acceso, lista de hábitos, creación/edición y progreso. El objetivo es que el flujo principal sea comprensible para una persona sin explicación externa.

## 3. Extensiones (elegir máximo 1)

| Extensión | Descripción |
| --- | --- |
| Notas de check-in | Permitir añadir una nota breve al marcar un hábito como cumplido. |
| Historial reciente | Mostrar los últimos días o semanas de cumplimiento de cada hábito. |
| Categorías | Agrupar hábitos por áreas como salud, estudio, trabajo o bienestar. |
| Objetivo semanal | Permitir definir cuántas veces por semana se espera cumplir un hábito. |
| Archivo de hábitos | Permitir pausar u ocultar hábitos sin eliminarlos definitivamente. |
| Resumen semanal | Mostrar un resumen simple del desempeño de la semana actual. |

## 4. Restricciones técnicas

- Next.js 15 con App Router.
- Supabase para Postgres y Auth.
- Vercel para deploy.
- TypeScript estricto.
- Tailwind CSS.
- Alcance pensado para 2-3 semanas de trabajo enfocado por un developer con experiencia básica dirigiendo agentes de IA.

## 5. Lo que NO se evalúa

- Diseño visual premium o sistema de diseño exhaustivo.
- Performance avanzada más allá de una experiencia razonable para uso básico.
- Cobertura completa de tests automatizados.
- Responsive perfecto en todos los tamaños y dispositivos.
- Funciones comerciales como pagos, onboarding sofisticado o analíticas de producto.
