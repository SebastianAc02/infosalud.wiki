# Semana 1 

## Objetivos
- Configurar Supabase (Auth, Postgres, Storage) y variables de entorno.
- Conectar el front Next.js con un cliente Supabase (server/client).
- Definir roles iniciales: `admin`, `medico`, `enfermeria`, `paciente`.

## Tareas
- Crear proyecto en Supabase; anotar URL, anon key y service-role.
- Crear bucket `attachments` (privado).
- Configurar `.env.local` en el front con `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` (solo servidor).
- Implementar `/lib/supabase/client.ts` y `/lib/supabase/server.ts`.
- Pantalla simple de **login** funcional (email+password).

## Entregables
- Proyecto Supabase activo; `.env.local` en el front.
- Login funcionando (sesión persiste).

## Criterios
- DOR: credenciales de prueba definidas; diseño mínimo de login aprobado.
- DOD: login OK, sesión válida, sin exponer secretos; README con variables.

## Riesgos
- Mala gestión de claves → usar `.env` ignorado en git y secretos en el deploy.
