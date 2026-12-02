# AyudaPE

Plataforma hiperlocal **Offline-First** para economía vecinal (oficios y productos), cadena de favores sin dinero, alertas SOS con privacidad por diseño, copiloto IA con triaje de primeros auxilios y juntas vecinales.

> Proyecto desarrollado para la **Hackathon UTP – El Comercio** (Lima & Huancayo).  
> **Estado:** Pausado / listo para continuar (`handoff` técnico completo).

---

## Arranque rápido (sin base de datos)

La aplicación funciona en un dispositivo sin configurar Supabase, PostgreSQL ni claves de IA:

```bash
# 1. Instalar dependencias
npm install

# 2. (Opcional) Copiar plantilla de entorno
cp .env.example .env.local

# 3. Iniciar en desarrollo
npm run dev
```

Abre `http://localhost:3000`.  
Funciona sin base de datos remota porque usa **IndexedDB (`Dexie.js`)**, datos semilla locales en `src/lib/initial-data.ts` y un motor de **IA heurística determinista** en el navegador.

---

## Qué funciona sin nube vs. qué necesita nube

| Capacidad | Sin nube (Local / Offline) | Con Supabase + PostgreSQL | Con Gemini API |
| :--- | :--- | :--- | :--- |
| Mapa, oficios, productos y favores | Funciona completo en el dispositivo (IndexedDB + `localStorage`) | Persiste en BD y sincroniza entre vecinos | — |
| Alertas SOS, baliza Morse (880 Hz) y modo 72h | Funciona completo en el dispositivo | Difusión Realtime por WebSocket entre dispositivos | — |
| Copiloto IA y clasificación de avisos | Funciona con RAG local sobre IndexedDB y lexicón NLP (`<15ms`) | Enriquece contexto con datos del sector en PostgreSQL | Respuestas generativas más ricas |
| Verificación de DNI | Modo `mock-token` local | Igual, usando hash SHA-256 + sal | — |

---

## Recrear la base de datos (Supabase o PostgreSQL local)

1. Crea un proyecto en Supabase (o levanta un PostgreSQL 15+ local).
2. Configura `DATABASE_URL` en `.env.local` (para Supabase Realtime agrega también `NEXT_PUBLIC_SUPABASE_URL` y `NEXT_PUBLIC_SUPABASE_ANON_KEY`).
3. Ejecuta las migraciones SQL en orden sobre la base de datos:
   1. `src/database/migrations/001_initial_enterprise_schema.sql`
   2. `src/database/migrations/002_functions_and_triggers.sql`
   3. *(Opcional)* `src/database/seeds/003_seed_lima_sector4.sql`
   - Alternativa con Drizzle ORM: `npm run db:push` (usa `src/server/db/schema.ts`).

---

## Mapa de carpetas

```text
├── docs/                  # Manual de usuario, arquitectura, contratos y especificaciones
├── public/                # Iconos, SVG, Lottie (loading.json), manifest.json y sw.js
├── src/
│   ├── app/               # Páginas Next.js App Router y endpoints REST (/api/v1/*)
│   ├── components/        # UI modular (mapa, directorio, muro solidario, SOS, IA, juntas)
│   ├── database/          # Migraciones SQL y seeds iniciales
│   ├── lib/
│   │   ├── ai/            # Orquestador IA 3 niveles, Copiloto RAG y base de triaje
│   │   ├── mesh/          # Adaptador P2P / Bluetooth / BroadcastChannel
│   │   ├── offline/       # Dexie.js (RedVecinaLocalDB) + cola Outbox + SyncManager
│   │   ├── realtime/      # Canal Supabase Realtime (se desactiva si no hay credenciales)
│   │   └── safety/        # Baliza acústica Morse SOS (880 Hz vía Web Audio API)
│   ├── server/            # Drizzle ORM, casos de uso, adaptador DNI y estado en memoria
│   └── shared/            # Esquemas Zod y contratos TypeScript compartidos
├── tests/                 # Suite Vitest (unitarios, integración PGlite, E2E)
└── .env.example           # Plantilla de variables opcionales
```

---

## Comandos principales

```bash
npm run dev        # Servidor de desarrollo
npm run build      # Build de producción Next.js
npm run typecheck  # Verificación de tipos TypeScript
npm test           # Suite de pruebas con Vitest
```

---

## Decisiones clave de arquitectura

- **Offline-First con Outbox idempotente:** Toda escritura se guarda primero en IndexedDB y se encola en `outbox` con un `client_mutation_id` (UUID v4) para evitar duplicados al sincronizar.
- **IA híbrida en 3 niveles:** Gemini Cloud (desactivable con `NEXT_PUBLIC_PAUSE_CLOUD_AI=true`) → Copiloto RAG local sobre IndexedDB → Motor heurístico NLP determinista con distancia de Levenshtein.
- **Privacidad por diseño (Ley N° 29733):** En `SOS_VULNERABLE`, las coordenadas públicas se difuminan en un anillo de 35 m–49 m y los datos sensibles (dirección exacta, teléfono, notas médicas) se aíslan en `post_sensitive_pii` con auditoría en `pii_access_audit_log`.
- **Identidad progresiva:** Acceso inmediato sin login obligatorio; verificación voluntaria de DNI mediante adaptador `IDniProvider` guardando únicamente `SHA-256(DNI + SALT)` y máscara `****1234` (listo para integrar convenio PIDE/RENIEC).

---

## Próximos pasos sugeridos (aprendizajes de la hackatón)

1. **Mayor impacto visual en SOS:** Añadir alerta visual a pantalla completa (parpadeo rojo de alto contraste y sirena opcional) al activar una emergencia.
2. **Flujo biométrico simulado (Sandbox):** Mostrar una vista previa interactiva de verificación facial simulada mientras se gestiona un convenio oficial PIDE/RENIEC.
3. **Donaciones dentro de Favores Solidarios:** Ampliar la sección de recursos de `FavorCard` para soportar aportes/donaciones además de compromisos vecinales.
4. **Enfoque de demo:** En presentaciones cortas, destacar 2 flujos estrella (ej. SOS + Copiloto offline) y diferenciar explícitamente la red comunitaria P2P del SOS nativo de Android.

---

## Documentación y demo

- Documentación detallada en [`docs/`](./docs/MANUAL_DE_USUARIO.md) ([arquitectura](./docs/arquitectura.md), [contratos](./docs/especificacion-contratos.md), [especificación funcional](./docs/especificacion-funcional.md)).
- Demo previa en Vercel: https://hackaton-rho-six.vercel.app *(puede encontrarse sin base de datos remota activa tras el cierre de la hackatón)*.
