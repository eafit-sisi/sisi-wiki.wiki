# Modelo OSI
Es el proceso de transmisión de la información entre equipo informáticos, se divide en siete capas donde cada una se encarga de ejecutar una determinada parte del proceso global.

Cuando se trabaja con el modelo OSI, normalmente se empieza desde la capa de aplicación para ir descendiendo hasta la capa física; este método es a su vez utilizado para detectar posibles daños.

## Capas
### Aplicación
Aquí es donde se corren las aplicaciones que el usuario ve y a su vez ofrece los servicios de red relacionados con esas aplicaciones (FTP, SSH, Telnet, HTTP, entre otros).

### Presentación
Esta capa se encarga de realizar la trasformación de paquetes al formato que toda computadora puede entender. Los paquetes creados en esta capa son los que viajarán por todo el modelo OSI.

### Sesión
Esta capa es la que se encarga de realizar, mantener y desconectar la conexión entre el equipo emisor y el equipo receptor. Aquí trabajan los protocolos [TCP](https://github.com/eafit-sisi/sisi-wiki/wiki/Protocolos#protocolo-tcp) y [UDP](https://github.com/eafit-sisi/sisi-wiki/wiki/Protocolos#protocolo-udp).

### Transporte
Se encarga de realizar el trasporte entre los nodos que establecen la comunicación y a su vez entregarlos sin errores y con la secuencia ordenada, el tamaño de los paquetes es verificado por esta capa.

### Red
Esta capa es la que se encarga de entregar los paquetes y encaminarlos por los diferentes dispositivos, aquí es donde las direcciones IP pasan a convertirse a direcciones MAC; los routers son los principales actores.

### Enlace de datos
En la capa de enlace de datos, los datos son ubicados en tramas(unidades de datos), que vienen a ser definidas por la arquitectura de red utilizada(Ethernet, Token Ring, entre otros). Esta capa es la que reconoce los equipos conectados en la red por medio de su dirección MAC.

### Física
Es la que se encarga de convertir los datos en una secuencia única de bits, para luego ser transferida por el entorno físico de la red(cables, router, entre otros).
