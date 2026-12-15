# Train Away

Aplicación Flutter para reservar viajes en tren y consultar las reservas guardadas en el dispositivo. El formulario recuerda las estaciones del último trayecto confirmado.

## Ejecutar en Android

Con Flutter y el SDK de Android instalados, inicia un dispositivo virtual desde Device Manager en Android Studio o conecta un móvil con depuración USB. Desde la carpeta que contiene `pubspec.yaml`, ejecuta:

```sh
flutter pub get
flutter devices
flutter run -d <identificador-del-dispositivo>
```

## Pruebas

Ejecuta `flutter test` para comprobar la validación del trayecto, el calendario y la fecha del resumen. En Android, confirma una reserva, cierra la aplicación y vuelve a abrirla. Comprueba el trayecto en el formulario y la fecha en «Mis reservas» y en el detalle.

## Organización

Las pantallas comparten la reserva en curso mediante provider. go_router gestiona las dos secciones y sus rutas. SQLite conserva las reservas confirmadas y shared_preferences guarda los identificadores de las estaciones del último viaje.
