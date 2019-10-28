# **Getting Started**


## Como compilar Minecraft

Para compilar el proyecto se requiere instalar: 
* Java SE Runtime Environment 8 y Java SE Development Kit 8
* Eclipse Oxygen o versiones posteriores
* Minecraft Forge v1.12.2 - Mdk

Pasos:
1. Ir a propiedades del sistema -> variables del entorno; en variables del sistema editar PATH, posteriormente desde la dirección donde está ubicado el Java SE Development Kit 8 buscar la carpeta bin y agregarlo como nuevo variable.
2. En variables del sistema del paso 1, presionar NEW luego en nombre de variable escribir JAVA_HOME y en valor de la variable escribir la dirección donde está ubicado el Java SE Development Kit 8.
3. Extraer el contenido del rar del Mdk de Minecraft Forge v1.12.2 a una carpeta que servirá como Workplace en eclipse.
4. Abrir el Command Prompt y actualizar la dirección a donde está ubicado la carpeta donde se extrajo el Mdk luego, para esto introducir el comando `cd`, salto de linea y introducir la dirección de la carpeta.
5. Instalar el Workspace que usara eclipse con la siguiente linea de código: `gradlew setupDecompWorkspace`
6. Seguidamente desempaquetar los paquetes que usará Eclipse con la siguiente linea de código: `gradlew eclipse`
7. Abrir Eclipse y cambiar el directorio de Workspace a la carpeta eclipse que está ubicada donde se extrajo el Mdk.
8. Compilar el proyecto




