# Actualizacion-de-KALI-LINUX
Actualización

Actualización de Kali
Tabla de contenido
¿Cuándo deberías actualizar Kali?
Si tiene una instalación predeterminada de Kali, debería buscar actualizaciones cada pocas semanas. Si necesita una nueva versión de una herramienta o se entera de una actualización de seguridad, esto podría acelerar el proceso. Sin embargo, es recomendable asegurarse de que todas las herramientas funcionen antes de una colaboración y, durante ella, no actualizar. Dado que Kali es una versión continua, ocasionalmente pueden surgir problemas que puedan dañar una herramienta necesaria.

Si usas last-snapshot , no recibirás actualizaciones hasta que lancemos la próxima versión de Kali. Puedes recibir notificaciones consultando las publicaciones de nuestro blog a través del boletín informativo o RSS , así como siguiendo a Kali en redes sociales . Kali se publica cuatro veces al año y sigue un calendario trimestral flexible.

¿Cómo actualizar Kali?
Para actualizar Kali, primero asegúrese de que /etc/apt/sources.listesté correctamente completado :

kali@kali:~$ cat /etc/apt/sources.list
# See https://www.kali.org/docs/general-use/kali-linux-sources-list-repositories/
deb http://http.kali.org/kali kali-rolling main contrib non-free non-free-firmware

# Additional line for source packages
# deb-src http://http.kali.org/kali kali-rolling main contrib non-free non-free-firmware
kali@kali:~$
Después de eso podemos ejecutar los siguientes comandos que nos actualizarán a la última versión de Kali:

kali@kali:~$ sudo apt update
[...]
kali@kali:~$
kali@kali:~$ sudo apt full-upgrade -y
[...]
kali@kali:~$
