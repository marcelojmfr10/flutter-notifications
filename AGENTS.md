# AGENTS.md — flutter-notifications

Notificaciones push (Firebase Cloud Messaging) y locales.

## Stack

- Flutter
- Dart SDK ^3.13.5
- Bloc 9.1.1
- go_router 18.1.2
- Firebase Messaging 17.0.1

## Comandos

| Comando | Uso |
|---|---|
| `flutter pub get` | Instalar dependencias |
| `flutter run` | Ejecutar |
| `flutter analyze` | Lint |
| `dart format .` | Formato |
| `flutter build apk` | Build Android |

## Estructura

| Ruta | Contenido |
|---|---|
| `lib/config/` | Notificaciones locales, router, tema |
| `lib/domain/entities/` | `PushMessage` |
| `lib/presentation/blocs/notifications/` | Bloc: permisos, token, mensajes |
| `lib/presentation/screens/` | home y detalle |
| `lib/firebase_options.dart` | Config generada por FlutterFire |

## Arquitectura

- Mensaje FCM → `NotificationsBloc` → estado + notificación local → navegación a `/push-details/:messageId`.
- Callbacks de notificación local inyectados al Bloc.

## Convenciones

- Eventos/estados Bloc con Equatable.
- `snake_case` en archivos, `PascalCase` en clases; barrel files donde existan.
- Lint con `flutter_lints` (`analysis_options.yaml`).

## Precauciones

- Requiere proyecto Firebase propio (`flutterfire configure`).
- Push solo se prueba de forma fiable en dispositivo real.

Más detalle en [README.md](./README.md).
