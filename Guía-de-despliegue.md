# Guía de despliegue: BarAPP

## Antes de comenzar...
Se necesitan tener instalados, dart y el sdk flutter. Además de los entornos de desarrollo necesarios: Android Studio, XCode... .
Para descargar el proyecto simplemente es necesario hacer
```bash
git clone https://github.com/pablobarreiro131/T4_1
```
Al descargarlo estarás ya en la carpeta principal del proyecto y podrás ejecutar:
```bash
flutter pub get
```
Para descargar todas las dependencias necesarias.

---

## Despliegue en Web

Para ejecutar la app en un navegador:

1. Ejecuta el comando:
```bash 
flutter build web 
```
2. Los archivos se generaran en la carpeta:
```bash
build/web
```
3. Para probarlo localmente puedes usar:
```
flutter run -d chrome
```

---

## Despliegue en Android (APK)

Para generar el archivo instalable para dispositivos Android:

1. Abre la terminal en la carpeta raiz del proyecto.
2. Ejecuta el comando:
```
flutter build apk --split-per-abi
```
3. El archivo resultante se encontrara en:
```
build/app/outputs/flutter-apk/app-release.apk
```

---