# Fundamentos de Programación
## Presentaciones
* [Clase 1](https://github.com/juanibarral/unbosque_fund_N/blob/master/Presentaciones/Presentacion_Fundamentos_2016_001_N.pptx)
* [Clase 2](https://github.com/juanibarral/unbosque_fund_N/blob/master/Presentaciones/Presentacion_Fundamentos_2016_002_N.pptx)
* [Clase 3](https://github.com/juanibarral/unbosque_fund_N/blob/master/Presentaciones/Presentacion_Fundamentos_2016_003_N.pptx)
* [Clase 4](https://github.com/juanibarral/unbosque_fund_N/blob/master/Presentaciones/Presentacion_Fundamentos_2016_004_N.pptx)

## Tutoriales
### Configurar el path para Java
Para poder compilar un programa en Java desde la línea de comandos se necesita del comando `javac` que se encuentra en la carpeta de instalación de Java JDK. Para poder usarlo, se necesita que este comando se encuentre disponible en el path a través de la variable JAVA_HOME. Para configurar el path, abra una terminal e ingrese lo siguiente:
```
> SET JAVA_HOME=C:\Program Files\Java\JDK
> SET PATH=%PATH%;%JAVA_HOME%\bin
```
### Compilar y ejecutar un programa simple desde la línea de comandos
Para compilar un programa simple de java (sin paquetes), se utiliza el comando `javac` desde la línea de comandos:
```
> javac MiPrograma.java
```
Esto me crea un archivo en lenguaje de máquina o códgio ejecutable llamado `MiPrograma.class`. Para ejecutar dicho archivo se debe llamar al comando `java` y el nombre del archivo sin extensión
```
> java MiPrograma
```
### Compilar y ejecutar un programa con paquetes desde la línea de comandos
Cuando se tienen paquetes, es aconsejable organizar el código en dos carpetas: la carpeta fuente (src) y la carpeta que contenga el código ejecutable (bin). En la carpeta fuente se van a encontrar todos los archivos fuente (.java) y en la de código ejecutable todos los archivos compilados (.class)
Para compilar un programa de java se utiliza el comando `javac` con el argumento -d sobre  cada paquete y se envían los archivos compilados a la carpeta bin:
```
> cd src
> javac -d ../bin mi_paquete/*.java
```
Esto compila todos los archivos fuentes dentro del paquete mi_paquete y los envía a la carpeta bin/mi_paquete. Este proceso se debe hacer para todos los paquetes del programa. Una vez se hayan compilado todos los paquetes, se puede ejecutar el programa entrando a la carpeta bin y lanzando el comando java
```
> cd ../bin
> java mi_paquete.ClasePrincipal
```
