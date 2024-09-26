# Pre-requisitos

Es fundamental instalar el siguiente software:
* [Java](https://www.java.com/es/)
* [JDK 11](https://www.oracle.com/eg/java/technologies/javase/jdk11-archive-downloads.html)
* [Python](https://www.python.org/downloads/)

## Instalación Dependencias de Avilla Forensics:

En la versión actual 3.7.1, no es necesario instalar las dependencias, pero en ocasiones nos encontraremos con algunos problemas propios del sistema operativo, y será necesario instalar seguiendo los siguientes pasos: 

1. Posterior a la instalación de Java y Python, y la descarga de [Avilla Forensics](https://github.com/UCAPEM-ACADEMY/AvillaForensics/releases), se debe instalar en la ruta por defecto sin cambiar el nombre del directorio raíz **"C:\Forensics-3.X.X"**.

2. Instalar con privilegios de Administrador, la dependencia **WhatsApp-Crypt14-Crypt15-Decrypt**, ubicada en la siguiente ruta: "C:\Forensics-3.X.X\bin\WhatsApp-Crypt14-Crypt15-Decrypter-main\install-Decrypter.bat", o en su defecto, ejecutar en la consola de Windows el siguiente comando: **pip install -r requirements.txt**

3. Instalar con privilegios de Administrador, la dependencia **Whatsapp-media-decrypt**, ubicada en la siguiente ruta: "C:\Forensics-3.X.X\bin\install_wmd.bat", o en su defecto, ejecutar en la consola de Windows el siguiente comando: **pip install pycryptodome**

## Instalación Dependencias IPED:

IPED es un software de código abierto que se puede utilizar para procesar y analizar evidencia digital, a menudo incautada en escenas del crimen por las fuerzas del orden o en una investigación corporativa por peritos o examinadores privados.

En Avilla Forensics se ha incorporado IPED, por lo que es necesario realizar una sola instalación mediante la consola de Windows para que funcione correctamente la **Transcripción de Archivos de Audio**, para este efecto, debemos ejecutar la siguiente línea de comando en la consola de windows con permisos de administrador:
   **pip install huggingsound**

