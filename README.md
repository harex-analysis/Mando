# Mando

Mando convierte un teléfono Android en un control remoto para una PC con Windows. Permite controlar la reproducción y la lectura, mover el cursor y escribir desde el teclado del celular.

Mando es un proyecto de **Harex**. Su canal de distribución en GitHub es `harex-analysis/Mando`.

## Descargas

| Archivo | Requisitos |
| --- | --- |
| `Mando-Instalador-0.16.4-x64.msi` | Windows 11 de 64 bits |
| `Mando-Android-0.15.2.apk` | Android 8.0 o posterior |

Abre [Releases](https://github.com/harex-analysis/Mando/releases/latest) y descarga ambos archivos. Compara sus huellas SHA‑256 con `SHA256SUMS.txt` de esa misma publicación antes de instalarlos.

## Instalar y enlazar

1. Abre el instalador de Windows. Tras la bienvenida, elige la carpeta y decide si quieres un acceso en el escritorio en la misma pantalla. Pulsa **Instalar**. Al terminar, puedes marcar **Abrir Mando** y pulsar **Finalizar**.
2. Abre el APK en Android. Si ya tienes Mando 0.15, instálalo como actualización sobre la app existente para conservar los equipos guardados. Android puede pedir autorización para instalar desde la app con la que abriste el archivo.
3. Conecta el teléfono y la PC a la misma red local. En Android, escanea el QR de Mando para Windows o pega el código de enlace. Autoriza el teléfono en la computadora.
4. Para escribir, habilita el trackpad y toca un campo de texto en Windows desde el mando. El teclado aparece automáticamente.

El APK está firmado con el certificado de Mando. El MSI carece de firma Authenticode y Windows puede advertir sobre el editor o bloquearlo según su configuración. [Avisos de SmartScreen](https://learn.microsoft.com/windows/apps/package-and-deploy/smartscreen-reputation) · [Google Play Protect](https://support.google.com/android/answer/2812853?hl=es)

## Licencia

El código propio de Mando se distribuye bajo la [licencia MIT](LICENSE), con copyright de Harex. Los componentes y las marcas de terceros conservan sus respectivos avisos y condiciones.

## Cambios de esta versión

- Android 0.15.2 incluye la licencia de Harex y conserva la apertura automática del teclado de la línea 0.15.
- Windows 0.16.4 muestra un check con el texto **Celular enlazado** al conectar Android.
