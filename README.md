# flutter-notifications

Notificaciones push (Firebase Cloud Messaging) y locales.

## Stack

- Flutter
- Dart SDK ^3.13.5
- Bloc 9.1.1
- go_router 18.1.2
- Firebase Messaging 17.0.1

## Arquitectura

- Mensaje FCM → `NotificationsBloc` → estado + notificación local → navegación a `/push-details/:messageId`.
- Callbacks de notificación local inyectados al Bloc.

### Estructura

| Ruta | Contenido |
|---|---|
| `lib/config/` | Notificaciones locales, router, tema |
| `lib/domain/entities/` | `PushMessage` |
| `lib/presentation/blocs/notifications/` | Bloc: permisos, token, mensajes |
| `lib/presentation/screens/` | home y detalle |
| `lib/firebase_options.dart` | Config generada por FlutterFire |

## Puesta en marcha

```bash
flutter pub get
flutter run
```

## Scripts

| Comando | Uso |
|---|---|
| `flutter pub get` | Instalar dependencias |
| `flutter run` | Ejecutar |
| `flutter analyze` | Lint |
| `dart format .` | Formato |
| `flutter build apk` | Build Android |

## Notas

- Requiere proyecto Firebase propio (`flutterfire configure`).
- Push solo se prueba de forma fiable en dispositivo real.
