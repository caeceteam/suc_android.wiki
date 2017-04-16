# Pasos a seguir para instalar y configurar el Android Studio

## Instalar compilador de Java y la maquina virtual

1. Descargar el JDK desde: http://www.oracle.com/technetwork/es/java/javase/downloads/index.html
2. Ejecutar el archivo con las opciones por defecto.

## Instalar Android Studio

1. Descargar el instalador desde: https://developer.android.com/studio/index.html?hl=es **NOTA:** Tener en cuenta que el instalador pesa aproximadamente 1,6 GB.
2. Ejecutar el instalador. Durante el proceso de instalación dejar en configuración por defecto los siguientes pasos: **Choose components** y **Configuration Settings**
3. Ejecutar Android Studio y utilizar como Standard la configuración de Install Type. Paso seguido se instalan los componentes necesarios.

## Configurar windows para poder debugear desde el telefono

1. Activar el modo developer en el celular yendo a Ajustes -> Más -> Acerca del dispositivo -> Tapear 7 veces sobre el número de compilacion. Se deberían haber activado las opciones de desarrollador.
2. Volver al menú Más, acceder a las opciones del desarrollador y tildar la opción "Depuración USB".
3. Dependiendo el windows es necesario descargar el driver del telefono, primero probar si el Android Studio detecta el telefono al darle play a un proyecto, de no detectarlo seguir los pasos del siguiente link: https://developer.android.com/studio/run/oem-usb.html?hl=es-419#Drivers

## Descargar Virtual Machine de Android

1. Descargar la version free de genymotion: https://www.genymotion.com/fun-zone/ (Elegir con o sin Virtual Box dependiendo si ya lo tenemos instalado)
2. Descargar el plugin para Android Studio siguiendo estas instrucciones: https://docs.genymotion.com/pdf/PDF_Plugin_for_Android_Studio/Plugin-for-Android-Studio-1.0.7-Guide.pdf

