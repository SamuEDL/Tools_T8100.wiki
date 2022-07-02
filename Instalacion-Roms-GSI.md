1. Descargamos el vbmeta.img de https://dl.google.com/developers/android/qt/images/gsi/vbmeta.img

2. Descargamos una rom GSI en arm32_binder64-ab de XDA

3. Descargamos el product_gsi.img de https://forum.xda-developers.com/t/tutorial-magisk-on-gsi-on-devices-with-dynamic-partition.4311045/

4. Desde Android, en un pc con ADB instalado ejecutamos el comando "adb reboot bootloader". (O con la tablet apagada, presionamos el vol - y también accederemos ahí)

     `fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img`

     `fastboot reboot fastboot`

5. Posteriormente metemos, los siguientes comandos cuando en la tablet salga el logo del androide con la barriga abierta


6. En la tablet, se nos iniciara un menú que pone fastbootd (Como el de la foto) y a continuación metemos los siguientes comandos:

     `fastboot delete-logical-partition product `

     `fastboot delete-logical-partition product_a `

     `fastboot delete-logical-partition product_b`

     `fastboot flash system system-xxxx.img`

     `fastboot create-logical-partition product 400000000`

     `fastboot flash product product_gsi.img`

7. Ahora en la tablet, nos movemos con los botones de volumen a "Enter recovery" y confirmamos con el boton power.  A continuación, presionamos a "wipe data/cache". Y luego a factory data.

8. Cuando termine el proceso presionamos a "reboot" y ya se nos iniciara nuestra rom GSI