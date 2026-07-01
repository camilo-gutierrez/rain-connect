<!--
  Repo PÚBLICO de presentación: camilo-gutierrez/rain-connect
  El código de producción permanece privado. Este repo es solo vitrina:
  README + capturas + diagramas. NO subir el código del producto.
-->

# Rain Connect — Marketplace de servicios (vitrina técnica)

Repositorio de **presentación**. El código de producción es privado; aquí documento la arquitectura, las decisiones y la evidencia visual.

![Estado](https://img.shields.io/badge/estado-en%20producci%C3%B3n-success)
![Plataforma](https://img.shields.io/badge/plataforma-Flutter%20%C2%B7%20Next.js-blue)
![Backend](https://img.shields.io/badge/backend-Firebase-orange)

---

## Vistazo

**Recorrido del cliente**

| Descubrir | Reservar | Calificar |
|:---:|:---:|:---:|
| ![Descubrir](docs/screenshots/01-descubrir.png) | ![Reservar](docs/screenshots/02-reservar.png) | ![Calificar](docs/screenshots/03-calificar.png) |
| Búsqueda por categoría y ubicación, prestadores verificados | Agenda: fecha, hora y ubicación del servicio | Calificación y reseña post-servicio |

**Lado del proveedor**

| Gestión de servicios | Validación de prestador |
|:---:|:---:|
| ![Mis servicios](docs/screenshots/04-mis-servicios.png) | ![Validación](docs/screenshots/05-validacion-prestador.png) |
| Publicar servicios, precios, calificaciones y reservas | Onboarding con verificación de identidad (KYC) |

---

## Problema

Conectar clientes con proveedores de servicios locales en Colombia requiere resolver, en un solo producto, varios subproblemas difíciles a la vez: descubrir proveedores por ubicación, reservar con agenda, **pagar**, mantener un **wallet** con saldo, comunicarse por **chat**, calificar, y darle al proveedor un **panel de gestión** — todo con datos consistentes entre la app del cliente y el panel administrativo.

## Solución

Un ecosistema de tres piezas sobre una base Firebase compartida:

1. **App móvil (Flutter)** para clientes y proveedores.
2. **Panel administrativo (Next.js)** para gestión y operación.
3. **Cloud Functions (TypeScript)** como única fuente de verdad de las mutaciones sensibles (pagos, reservas, contabilidad de saldos).

## Arquitectura

```
┌──────────────────────┐         ┌───────────────────────┐
│   App Flutter         │         │   Panel Next.js        │
│   (feature-first,     │         │   (App Router,         │
│    Riverpod)          │         │    Server Actions)     │
└──────────┬───────────┘         └───────────┬───────────┘
           │                                 │
           │        Firebase compartido      │
           ▼                                 ▼
   ┌───────────────────────────────────────────────────┐
   │  Auth · Firestore · Storage · Messaging · Analytics │
   └───────────────────────┬───────────────────────────┘
                           │
                  ┌────────▼─────────┐
                  │  Cloud Functions  │  ← mutaciones sensibles:
                  │  (TypeScript)     │    pagos, reservas, wallet
                  └───────────────────┘
```

- **App Flutter:** arquitectura **feature-first** (auth, discovery, payments, wallet, chat, loyalty, panel, notifications…), estado con **Riverpod**.
- **Mutaciones críticas** centralizadas en Cloud Functions para garantizar la misma contabilidad de saldos en app y panel.
- **Paridad app ↔ panel** gestionada por lotes y documentada en ADRs.

## Tecnologías

**Móvil:** Flutter · Dart · Riverpod · `cloud_firestore` · `firebase_auth` · `firebase_storage` · `firebase_messaging` · `firebase_crashlytics` · `google_maps_flutter` · `geolocator` · `image_picker` + compresión
**Pagos:** MercadoPago (recarga de wallet)
**Panel:** Next.js (App Router) · TypeScript · Firebase Admin · Server Actions
**Backend:** Cloud Functions (TypeScript) · Firestore Security Rules
**Datos/analítica:** Firebase Analytics · GA4 · taxonomía de eventos propia

## Decisiones técnicas

- **Cloud Functions como única vía de mutación de pagos/reservas:** evita que dos clientes (app y panel) implementen contabilidades divergentes.
- **Feature-first sobre capas globales:** cada dominio encapsula su UI, estado y datos → blast radius bajo al cambiar uno.
- **Paridad por lotes con ADRs:** cada brecha app↔panel se cierra en un lote trazable, no en cambios sueltos.
- **Modelo de pagos en efectivo para el MVP**, con wallet recargable vía MercadoPago — decisión de producto registrada, no accidental.

## Funcionalidades

- Autenticación y perfiles (cliente / proveedor)
- Descubrimiento de proveedores por ubicación (Google Maps + geolocalización)
- Publicación y gestión de servicios por el proveedor (precios, estados, reservas)
- Reservas con agenda (fecha/hora/ubicación) y código de cierre
- **Wallet** con saldo y recarga vía MercadoPago
- **Chat** por reserva
- Calificaciones y reseñas post-servicio
- Programa de lealtad / loyalty
- Notificaciones push (FCM)
- Panel administrativo (gestión, ganancias, cobertura)
- Analítica de eventos end-to-end

## Testing

- Reportes de errores en producción vía **Crashlytics**.
- Verificación manual de flujos críticos (pago, reserva, recarga) antes de publicar.
- _Roadmap:_ widget/unit tests sobre la capa de estado de los features críticos.

## Cómo ejecutar

> El código es privado. Para una demo guiada o acceso de evaluación, escríbeme.

Build conceptual:
```
flutter pub get && flutter run     # app
npm install && npm run dev         # panel Next.js
```

## Capturas

| Archivo | Pantalla |
|---|---|
| `docs/screenshots/01-descubrir.png` | Descubrimiento por categoría/ubicación con prestadores verificados |
| `docs/screenshots/02-reservar.png` | Reserva con agenda (fecha/hora/ubicación) |
| `docs/screenshots/03-calificar.png` | Calificación y reseña post-servicio |
| `docs/screenshots/04-mis-servicios.png` | Gestión de servicios del proveedor |
| `docs/screenshots/05-validacion-prestador.png` | Onboarding con verificación de identidad (KYC) |

## Estado actual

En producción (Colombia). App + panel + Cloud Functions operativos; paridad app↔panel cerrada por lotes.

## Limitaciones

- Pagos con tarjeta al finalizar desactivados en el MVP (solo efectivo + wallet) — decisión de producto.
- Cobertura geográfica limitada a localidades configuradas.

## Aprendizajes

- Centralizar las mutaciones de dinero en un solo lugar (Cloud Functions) ahorra una clase entera de bugs de consistencia entre clientes.
- Documentar la paridad como lotes con ADRs hace el progreso medible y auditable.
- Una base Firebase compartida acelera, pero exige disciplina en Security Rules y en quién puede escribir qué.