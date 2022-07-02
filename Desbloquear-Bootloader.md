**Aviso:** Cuando se desbloquea el bootloader de la tablet, la partición de datos se formatea. Por lo que se quedara la tablet como salida de fabrica, sin ninguna aplicación o configuración que hayas realizado posteriormente.

1. Ve a Ajustes → Sistema → Acerca de la tablet
2. Baja al final y pulsa número de compilación varias veces hasta que aparezca "Ahora eres un desarrollador"
3. Ve ahora a Ajustes → Sistema → Opciones para desarrolladores y activa la opción "Desbloqueo de OEM"
4. Apaga la tablet y deja pulsados los botones de encendido y bajar volumen hasta que se encienda la pantalla. Saldrá la imagen de un Android tumbado. Esto es el modo fastboot
5. Conecta la tablet al ordenador, abre la línea de comandos en la carpeta donde hayas descomprimido adb y fastboot y escribe fastboot oem unlock 
6. Cuando se haya ejecutado el comando introduccimos el comando fastboot reboot y se reiniciara la tablet.

P.D: Después de desbloquear el bootloader, siempre que encendamos la tablet. Nos saldrá una advertencia de que esta abierto.