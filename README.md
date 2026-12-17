# SantarApp

App web hecha con Flutter para organizar la vida de un grupo de amigos: gastos compartidos, juntadas, partidos con calificaciones y un prode.

## Funcionalidades

- **Gastos**: registro de gastos del grupo con detalle por persona.
- **Juntadas**: alta y detalle de encuentros.
- **Partidos**: calificaciones entre jugadores, cartas estilo FUT, encuestas anónimas y link compartible.
- **Prode**: pronósticos por partido.
- **Estadísticas y perfil**: resumen del grupo y avatar personalizable.

## Stack

- [Flutter](https://flutter.dev) (Dart `^3.10`)
- [Riverpod](https://riverpod.dev) para el estado y [go_router](https://pub.dev/packages/go_router) para la navegación
- [Supabase](https://supabase.com) como backend (el esquema de partidos está en `supabase/partidos.sql`)

## Cómo correrlo

Requisitos: Flutter SDK instalado.

```bash
flutter pub get
flutter run -d chrome
```

Para generar el build web:

```bash
flutter build web
```

## Estructura

```
lib/
  app/        # router y tema
  core/       # constantes, utilidades y widgets comunes
  features/   # expenses, juntadas, partidos, prode, profile, stats, auth
supabase/     # SQL del backend
```

## Licencia

[MIT](LICENSE)
