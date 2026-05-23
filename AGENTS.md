# AGENTS.md - Contrato del Proyecto Habit Tracker

Este archivo es obligatorio para agentes y developers humanos. Si una
instruccion de una tarea contradice este contrato, se detiene el trabajo y se
pide aclaracion antes de ejecutar.

## Stack
- Next.js 15 con App Router.
- TypeScript en modo estricto.
- Tailwind CSS para estilos.
- Supabase para Postgres, Auth y Storage.
- Vercel para deploy.
- Agentes del proyecto: arquitecto, disenador, qa, reviewer e implementer.

## Decisiones Libres
- Elegir nombres de componentes, funciones y archivos dentro de la estructura
  esperada.
- Proponer pequenas mejoras de UX, accesibilidad o mantenibilidad.
- Dividir una tarea aprobada en pasos tecnicos internos si no cambia el alcance.
- Agregar helpers locales cuando reduzcan duplicacion real y mantengan tipado
  estricto.

## Decisiones Cerradas
- No se escribe codigo sin plan aprobado.
- No se cambia el stack sin autorizacion explicita.
- No se agregan dependencias nuevas sin justificar necesidad, impacto y alcance.
- No se reescribe historial ni se borran commits existentes.

## Convenciones de TypeScript
- `strict` debe permanecer activo.
- Tipar entradas, salidas, props, payloads de Supabase y respuestas esperadas.
- Preferir tipos explicitos para contratos compartidos y datos persistidos.
- Evitar inferencias ambiguas en limites entre UI, servidor y base de datos.
- Prohibido usar `any` sin justificacion documentada en `CONTEXT.md`.
- Usar `unknown` mas refinamiento cuando el tipo real no este garantizado.

## Estructura de Carpetas Esperada
- `app/`: rutas, layouts, loading/error states y server actions del App Router.
- `components/`: componentes reutilizables de UI.
- `features/`: logica agrupada por dominio funcional cuando el alcance crezca.
- `lib/`: clientes, adaptadores, utilidades puras y configuracion compartida.
- `types/`: tipos compartidos que cruzan modulos.
- `supabase/`: migraciones, seeds y artefactos relacionados con base de datos.
- `docs/`: documentacion del proyecto.
- `insumos/`: prompts, especificaciones y material de direccion de agentes.

## Politica de Commits
- Commits atomicos y verificables: un commit por unidad funcional.
- No usar commits tipo "implement everything" o mezclas de cambios inconexos.
- Cada commit debe poder revisarse y revertirse con bajo impacto.
- El mensaje debe indicar tipo y alcance, por ejemplo `docs: define agents`.
- Nada queda sin commitear al cerrar una unidad de trabajo.

## Flujo Git
- `main` es estable y solo recibe cambios integrados y validados.
- `develop` es la rama de integracion.
- Cada unidad de trabajo usa una rama tipada desde `develop`.
- Prefijos permitidos: `feat/`, `docs/`, `chore/`, `fix/`.
- Al terminar, la rama tipada se mergea a `develop`.
- No se trabaja directo sobre `main` salvo tareas administrativas aprobadas.

## Regla de CONTEXT.md
- Toda edicion manual de codigo no generada por un agente se documenta en
  `CONTEXT.md`.
- La entrada debe incluir fecha, archivo afectado, motivo y decision tomada.
- Cambios de documentacion o prompts tambien pueden registrarse si alteran el
  contrato operativo del proyecto.

## Prohibiciones Explicitas
- Prohibido usar `any` sin justificacion en `CONTEXT.md`.
- Prohibido incorporar librerias de componentes pesadas como Material UI o
  Chakra.
- Prohibido agregar tests automatizados para este alcance.
- Prohibido introducir codigo, archivos o dependencias fuera del plan aprobado.
- Prohibido dejar cambios relevantes sin rama tipada, commit y ruta hacia
  `develop`.
