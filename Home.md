# Laboratorio de Redes y Comunicación de Datos #3

***

## 1. Introducción

En el tercer laboratorio del curso de Administración de Redes, se le asignó al grupo de trabajo trabajar en una topología de red previa implementando nuevos servicio, ademas de investigar e implementar una topologia de red empresarial utilizando mininet. Se esperaba la implementación de los conocimientos vistos a lo largo de las clases e investigados con el fin de desarrollar y cumplir con todos los requisitos propuestos en el laboratorio. Cabe recalcar que uno de los principales objetivos de este laboratorio es lograr modificar la topologia de packet tracer creada en el laboratorio pasado (LAB#2) para poder implementar servicios de administracion y seguridad en redes ademas de aprender sobre creacion de redes empresariales en nuevas herramientas como mininet. 


***
## 2. Montaje

## 2.1 Montaje Packet Tracer

### 2.1.1 Dispositivos Utilizados 

Acabada la revision anterior mente mencionada y aclarado los objetivos el grupo de trabajo decidio trabajar a partir de ciertos roles asignados a cada uno de los intregrantes. Una vez hecha esta asignacion, se decidio hacer un desglosamiento de la topologia, con el objetivo de identificar todos los elementos de red a utilizar, su organizacion y proposito en la topologia. Logrando asi organizar dichos elementos en la herramienta cisco packet tracer, lo cual nos ayudo a identificar y calsificar los elemetos identificados en dos grandes categorias

Siendo la primera los dispositivos intermedios o terminales, aquellos dispositivos que se ecnuentran en la capa 2 y 3 mayormente conocido como HOSTs. Los dispositivos que se identificaron y pertenecen a esta categoría son los siguientes: Cuatro PC's en la red "Intranet BOG" y otros cuatro en la red "Intranet MAD", lo que hace un total de 8 PC's. Además, hay cuatro impresoras, dos en cada una de las redes previamente mencionadas. También se encuentran cuatro IP Phones, dos de cada una de las redes. Los servidores son parte de los dispositivos terminales, por lo que en la topología se encuentran 3 servidores: 2 en la "LAN Servidores" y uno en la LAN "Intranet BOG".

Dejando aquellos dispositivos que pertencen a la segunda categoria, los dispositivos intermedios. Conformados  por tres switches en la red "Intranet BOG", dos en la red "Intranet MAD" y uno en la red "LAN Servidores", lo que suma un total de 6 switches(2960). Además, hay un multilayer switch(3650) en la red "Intranet MAD". Un router pertenece a la red "Intranet MAD", pero también a la red WAN, ya que está conectado, por un lado, mediante un cable FastEthernet y por el otro mediante un enlace serial a la WAN. Algo similar ocurre con un segundo switch que pertenece a dos redes LAN: la de los servidores y la de BOG, además de la red WAN. Por último, se cuentan con 4 routers(2811) que actúan como el enlace a Internet, es decir, forman parte de la red WAN que permite la conexión entre las diferentes redes LAN.


En la siguiente imagen (Imagen 1) los dispositivos terminales (u hosts) se identifican con un círculo de color rojo y los intermedios con un círculo de color azul.

![Imagen 1](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/147c5503eb6571a0a8b1f798df3c679cfea479ec/Elementos%20de%20RED.png)
> Imagen 1 - Elementos de Red.



### 2.1.2 Topología

Para configurar la topología necesaria en el laboratorio, empleamos el material proporcionado por el profesor y aplicamos nuestros conocimientos previos de laboratorios anteriores. Esto simplificó la creación de la topología y aceleró nuestro progreso. Mientras construíamos la topología, identificamos elementos que incluían las redes mencionadas previamente y notamos similitudes con otro laboratorio.


#### 2.1.2.1 Subneteo

Como se mencionó anteriormente la topología de red que se debía construir contaba con 4 redes. Cada una de estas contaba con su propio espacio de red y/o IP’s, al igual que una serie de dispositivos. Teniendo esto en cuenta la información de direccionamiento jugaría un papel crucial para el correcto funcionamiento de la topología y el cumplimiento con los objetivos del laboratorio. Esta Información podía ser manejada o administrada de dos maneras, manual o automatica. La forma de decidir cuál utilizar depende exclusivamente de las funcionalidades o necesidades que tuviera el dispositivo configurado. En este caso, cuando se configuraron las interfaces de red de los nodos terminales se utilizó el protocolo DHCP; es decir de manera automática. Por el contrario de aquellos dispositivos no pertenecientes a estos grupo, los cuales fueron configurados de manera manual, con el objetivo de que cumpliran la funcion requerida en la topología. Estos fueron todos los routers y switches, como también los servidores.

Aclarado esto, se debe de recordar que uno de los objetivos del laboratorio es lograr implementar redes IPv6 y que coexistan con redes IPv4. Si se observa la topología y los espacios de direccionamiento brindados por el docente, se puede observar que la WAN o “Internet” tiene un espacio de direccionamiento IPv4, al contrario de todas las demás la cual cuentan con un espacio de direccionamiento IPV6. Por lo cual se tuvo que realizar un esquema de direccionamiento a partir de IPv4 e IPv6. Los espacios de direccionamiento IPv6 dados fueron: para la red “Intranet BOG” se nos brindó el espacio 2001:1200:A1::/48, para la red “Intranet MAD” se nos brindó el espacio “2001:1200:B1::/48 y para la red “Lan Servidores” de dio: 2001:1200:C1::/48. Ahora el espacio IPv4 brindado para la WAN “Internet” fue: 190.90.1.0/24. En esta ocasión la única red con un requisito dado de host que debía tener fue la red “Lan Servidores” con un requisito de 10 host. Además de esta, se le dio la libertad al grupo de trabajo de analizar la funcionalidad de cada una de las redes y determinar a partir de este análisis realizar el subneteo con el espacio pertinente para cada una de ellas. Ademas, analizado cada una de las redes, la red intranet BOG y Intranet MAD contaban con 5 vlans, siendo estas VoIP, Guest, Internal, Server y ServerPool las cuales se les debía de tomar en cuenta para realizar el subneteo.

Para realizar el subneteo de IPv6, a comparación de el subneteo de IPv4, es más sencillo de lograr. Para realizar el subneteo se debe de tener claro que una IPv6 cuenta con un apartado de Global Routing Prefix o mayor mente conocido como el prefix Id que es el identificador de la red. En este caso dado que todas nuestras IPv6 son /48 esos primeros 48 bits son el global routing prefix de cada uno de ellos. Ahora bien, dado que tenemos una prefijo de /48 eso significa que contamos con un espacio de /16 o 2^16 para crear y hacer nuestras subredes. Para hacer el subneteo se debe dejar el prefijo dado quieto y comenzar a jugar con esos 16 bits anteriormente mencionados. Por lo cual si tomamos en cuenta el espacio de direccionamiento dado para la intranet BOG 2001:1200:AX::/48 para realizar de subneteo se debia de dejar el prefijo quieto es decir 2001:1200:AX y comenzar a crear subredes, por ejemplo 2001:1200:AX:0001::/64, 2001:1200:AX:0002::/64, 2001:1200:AX:0003::/64, 2001:1200:AX:0004::/64, 2001:1200:AX:0005::/64, 2001:1200:AX:0006::/64, 2001:1200:AX:0007::/64, 2001:1200:AX:0008::/64, 2001:1200:AX:0009::/64, 2001:1200:AX:000A::/64 y así sucesivamente. Ahora bien, dado que solo necesitamos 5 vlans para cada Intranet el grupo realizó el siguiente subneteo:Guest con el espacio 2001:1200:AX:0001::/64, Internal con el espacio 2001:1200:AX:0002::/64, Server con el espacio: 2001:1200:AX:0003::/64, Voip con el espacio 2001:1200:AX:0004::/64 y Native con el espacio, 2001:1200:AX:0005::/64. Terminado asi el subneteo de La red Intranet BOG; este mismo proceso se realizó de la misma manera para la "Intranet MAD" y para la red de Lan servidores se crearon dos espacio de direccionamiento uno para el servidor web y el  servidor DNS(revisar tabla de Subneteo).

Terminado el Subneteo de las redes IPv6, se realizó el proceso para el direccionamiento destinado a la red WAN es decir para la parte de IPv4. Este proceso se debía de subdividir en 5 subredes el espacio de direccionamiento dado: NET-ISP, ISP_NET, ESP-ISP e ISP-BOG. En este caso, para realizar el subneteo se reservaron ceros para el número de clientes, se reservaron algunos para el número de redes. Esto quiere decir que en lugar de ver cuántos dígitos binarios eran necesarios para escribir X número de clientes, se verificó con cuántos dígitos se podía escribir el número de redes necesarias, obteniendo así los intervalos y la máscara de subred (/30) para estas subredes (revisar tabla de Subneteo).


Toda esta información, de los cuatro procesos realizados, se encuentra organizada e ilustrada en la Tabla de Subneteo (Imagen 3), construida a partir de los procesos mencionados anteriormente.


![Imagen](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/TABLA%20SUBNETEO.png?raw=true)
> Imagen - Tabla de subneteo.


#### 2.1.2.2 Direccionamiento

Se decidió como grupo de trabajo crear una tabla de direccionamiento debido al subneteo realizado. El objetivo era tener toda la información sobre VLANs, redes y direccionamiento de dispositivos a mano. De esta manera, se tendría un lugar fácil y simple para consultar toda esta información en caso de problemas durante la configuración y revisión del proyecto.

Los espacios de red estáticos y otras variables se utilizaron en nuestra topología. Mientras que los estáticos se configuraron manualmente, las variables se configuraron a través del protocolo DHCPv6. La tabla de direccionamiento muestra los dispositivos configurados a través de DHCPv6, permitiendo distinguir los que fueron configurados manualmente de los que fueron configurados "automáticamente".

Es crucial mencionar las razones por las cuales algunos dispositivos se configuraron manualmente mientras que otros se configuraron de manera variable. Al considerar los dispositivos terminales o hosts de esta red, es razonable configurar algunos dispositivos de manera dinámica o variable. Es poco probable que haya tan pocos hosts como los que tenemos en nuestra topología en una red como la que se está implementando. Una red intranet puede tener miles o incluso más hosts, lo que hace imposible configurar manualmente. Además, con el tiempo, estos dispositivos tienden a cambiar, aumentar y desaparecer. Configurar manualmente cada nuevo host en la red sería inconveniente e ineficaz.
Los protocolos como DHCPv6 son cruciales y efectivos porque asignan automáticamente los datos del direccionamiento a los nuevos hosts que se conectan a la red, permitiéndoles utilizarlos casi de inmediato.

Por el contrario, la configuración estática se aplica a dispositivos intermedios como enrutadores, interruptores e incluso servidores. Como su información suele ser constante y estática, estos dispositivos suelen configurarse manualmente. Con frecuencia, cambiar esta información sería innecesario y poco práctico. Tomemos el gateway predeterminado como ejemplo: muchos hosts comparten esta información, y si fuera variable, tendría que actualizarse constantemente.

Imaginemos un servidor configurado por usuario. Su dirección IP nos permite acceder a él. Sin embargo, perderíamos acceso al servidor si esta dirección cambiará. Por ejemplo, si la dirección del servidor web cambiara constantemente, tendríamos que actualizar el servidor DNS constantemente, lo cual sería ineficiente y inconveniente.

Dicha configuracion del DHCPv6 se mencionara mas adelante en su propio sector.


![Imagen](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/DIRECCIONAMIENTO.png?raw=true)
> Imagen - Direccionamiento Intranet

![Imagen](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/DIRECCIONAMIENTO%202.png?raw=true)
> Imagen - Direccionamiento

![Imagen](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/Direccionamiento%20Internet.png?raw=true)
> Imagen- Direccionamiento Internet

 
***

## 2.2 Montaje Mininet.

### 2.2.1 Dispositivos Utilizados

Con el fin de plantear una red empresarial utilizando el paradigma de SDN, se llevó a cabo una exhaustiva revisión bibliográfica con el objetivo de comprender en profundidad el funcionamiento y propósito de dicho paradigma. Con base en estos conocimientos adquiridos, se procedió a diseñar una red empresarial.

Durante la investigación, se identificó que SDN emplea un controlador SDN, un dispositivo de software que centraliza el plano de control y se encarga de dirigir el tráfico según las reglas e instrucciones establecidas en dicho controlador.

Siguiendo esta premisa, se implementó una red empresarial utilizando un controlador en la herramienta Mininet. Los dispositivos utilizados se clasificaron en dos grandes categorías, como se ha hecho en laboratorios anteriores. Los dispositivos terminales incluyeron un servidor, tres hosts pertenecientes a sus respectivas subredes y un host externo a la red empresarial. Por otro lado, los dispositivos intermedios se conformaron por tres switches, siendo uno de ellos destinado al servidor llamado "dcs 31" y otro central llamado "cores21", encargado de conectar todos los elementos entre sí. El último dispositivo de red utilizado fue un controlador pox, el cual se encargaría, como se mencionó anteriormente, de controlar todo el tráfico en la red empresarial.

Cabe recalcar que este controlador SDN es centralizado. Dado que este controlador posee una perspectiva global de toda la red y toma decisiones de enrutamiento de manera centralizada. En otras palabras, el controlador SDN asume la responsabilidad de determinar la ruta que debe seguir el tráfico entre los diversos dispositivos de la red.

### 2.2.2 Topologia

En la topología de red empresarial que hemos configurado, simulamos la infraestructura de una pequeña empresa. Esta compañía cuenta con un edificio de tres pisos, donde cada planta tiene su propio switch y subred. Además, en el sótano, se ha implementado otro switch y subred para los servidores del centro de datos, mientras que un switch central conecta todos estos elementos, creando así una red integral que abarca todos los niveles de la empresa. Además, hemos configurado un host llamado Hnotrust, conectado directamente a este switch central, que desempeñará un papel fundamental en las medidas de seguridad de la red. Hnotrust se utilizará para la implementación y configuración de políticas de seguridad, asegurando un control detallado sobre el acceso y la protección de los recursos de la red empresarial.

La estructura de esta red se diseñó cuidadosamente para optimizar la eficiencia y la gestión de los recursos. Cada piso tiene su propia subdivisión de red para garantizar un rendimiento óptimo, y la presencia de un switch central permite una conectividad fluida entre todos los dispositivos, asegurando una comunicación eficiente y segura en toda la empresa.

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/topologia.jpg?raw=true)
> Imagen- Topologia Mininet


### 2.2.3 Controlador

En este entorno de red empresarial, hemos incorporado un controlador SDN centralizado basado en POX. Este controlador se encuentra estratégicamente conectado a los switches distribuidos en cada planta, al switch del centro de datos ubicado en el sótano y al core switch. El controlador POX actúa como la entidad maestra que supervisa y coordina el enrutamiento del tráfico en toda la red.

En el escenario simulado de la empresa, el controlador SDN desempeña un papel crucial. Es el encargado de gestionar de manera centralizada las decisiones de enrutamiento, asegurando una dirección eficiente del tráfico entre los switches de cada planta, el switch del centro de datos y el core switch. Además, el controlador SDN, a través de POX, se encarga de establecer y hacer cumplir las políticas de seguridad en toda la red, proporcionando un nivel adicional de protección. También tiene la capacidad de priorizar el tráfico según las necesidades específicas de la empresa, garantizando un rendimiento óptimo en situaciones diversas.

Esta integración de un controlador SDN centralizado con POX añade una capa de inteligencia a la red, permitiendo una gestión dinámica y adaptable que se ajusta a las demandas cambiantes del entorno empresarial. La combinación de una topología física bien estructurada y un controlador SDN potencia la eficiencia operativa y la seguridad en la comunicación de datos en toda la empresa simulada.

### 2.2.4 Subneteo y Direccionamiento

En la arquitectura de la red empresarial detallada, el subneteo y direccionamiento se han planificado cuidadosamente para optimizar la gestión de direcciones IP. En primer lugar, en el primer piso, el host H10 se encuentra conectado al Switch1 (s1) y tiene asignada la dirección IP 10.0.1.10/24. Esta dirección forma parte de la subred dedicada al primer piso, asegurando una segmentación lógica eficiente para dispositivos en esa ubicación específica.

En el segundo piso, el host H20 está conectado al Switch2 (s2) y posee la dirección IP 10.0.0.20/24. Esta dirección pertenece a la subred asignada a dicho piso, garantizando una distribución ordenada de direcciones IP en el espacio de red. Similarmente, en el tercer piso, el host H30, conectado al Switch3 (s3), tiene la dirección IP 10.0.3.30/24, que se encuentra dentro de la subred designada para el tercer piso.

En el sótano, donde reside el centro de datos, el servidor Serv1 está conectado al Switch (dcs31) y tiene la dirección IP 10.0.4.10/24. Esta dirección forma parte de la subred destinada al centro de datos, asegurando una gestión eficiente de las direcciones IP para los servidores.

Finalmente, el host Hnotrust está conectado directamente al core switch Cores21 y tiene asignada la dirección IP 172.16.10.100/24. Esta dirección IP pertenece a una subred separada, utilizando un rango diferente para aislar el tráfico y mantener la seguridad de la red.

Esta estrategia de subneteo y direccionamiento permite una administración ordenada de las direcciones IP en la red empresarial, asegurando una segmentación lógica adecuada y facilitando la implementación de políticas de seguridad y priorización del tráfico. La asignación cuidadosa de subredes contribuye a una comunicación eficiente y segura en todos los niveles de la empresa simulada.

## 3. Configuración y Verificación.

## 3.1 Configuracion y Verificacion Packet Tracer.

### 3.1.1 Configuración Básica

Para comenzar con la configuración básica de los dispositivos de la topología, el primer paso es configurar la información de direccionamiento de los switches, routers, servidores, multilayer switch y hosts a partir de la tabla de direccionamiento obtenida al realizar el subneteo. Esta Configuración básica involucró asignar direcciones IP, máscaras de subred y puertos de enlace a los dispositivos. Como se indicó previamente, algunos dispositivos reciben esta información automáticamente a través del protocolo DHCP, mientras que otros requieren una configuración manual.

![Imagen ](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/CONFIGURACION%20BASICA.png?raw=true)
> Imagen - Configuracion Basica.

#### 3.1.1.1 Configuración básica switches y routers

Para llevar a cabo la configuración inicial de los switches, se accedió al apartado de "Command Line" y se introdujeron las instrucciones correspondientes para asignar un nombre, establecer la contraseña de modo privilegiado, configurar los accesos a la consola y vty, así como definir el mensaje del día. Las instrucciones específicas se encuentran detalladas en el material de estudio proporcionado por el profesor [2]. El procedimiento para los routers es idéntico al de los switches.


#### 3.1.1.2 Configuración Hosts

Se implementó el protocolo DHCPv6 en los servidores de ambas intranets (BOG Y MAD), lo que facilita la configuración de hosts de manera casi instantánea. Por un lado, la configuración de los PC es sencilla, ya que solo se debe seleccionar la opción DHCP en "Config", lo que permite al servidor realizar su trabajo y asignarle la información de direccionamiento de manera automática e instantánea. En las impresoras, el procedimiento es muy similar al de los PC, pero en este caso se debe acceder al menú "Interface" y seleccionar la opción DHCPv6. para teléfonos...

![Imagen ](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/Configuracion%20Basica%20Hosts.png?raw=true)
> Imagen - Confirguracion Basica hosts.


#### 3.1.1.3 Configuración Servidores

La tabla de subneteo se utilizó para asignar la información de direccionamiento a los dispositivos que se asignaron manualmente. Esto se logra ingresando al apartado "Config" y agregando manualmente la información teniendo en cuenta la tabla de subneteo.

![Imagen ](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/Configuracion%20Basica%20DNS.png?raw=true)
> Imagen - Confirguracion Basica servidores

![Imagen ](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/Configuracion%20Basica%20Server%20DHCP.png?raw=true)
> Imagen - Confirguracion Basica servidores

![Imagen ](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/Configuracion%20Basica%20DHCP.png?raw=true)
> Imagen -  Asignacion IP mascara de subred y puerta de enlace.

#### 3.1.1.4 Configuración básica multilayer Switch

Para la configuración de este dispositivo, al ser uno nunca antes utilizado, se investigó la forma de utilizarlo y configurarlo. Este Switch es especial, ya que permite, o mejor dicho, se puede comportar como un router y un switch a la vez. Su configuración básica consiste en configurarlo igual que un switch normal. Es decir, configurando su información de direccionamiento, al igual, que en el command line agregar su nombre, contraseña, vty, entre otra información.

![Imagen ](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/Conf%20MLS.png?raw=true)
> Imagen - Configuracion Basica MultilayerSwitch



### 3.1.2 Configuración Avanzada y creación de Vlans

#### 3.1.2.1 Configuración Avanzada Servidores DHCP

Después de completar las configuraciones básicas de los servidores DHCPv6, se debe activar los servicios DHCPv6 en la puerta de enlace correspondiente de cada Intranet. El proceso se lleva a cabo en la sección de servicios, donde se deben agregar los Vlans correspondientes de cada una de las redes. En "Intranet BOG" existen 5 Vlans (VLAN: Voip, Guest, internal, server y native) mientras que en "Intranet MAD" existen otras 5 Vlans (VLAN: Voip, Guest, internal, server y serverpool). Las VLANS Voip, Guest, internal y server utlizaran asignacion de direcciones, especificamente guest e internal utilizara asignacion de DNS server, esto se consigue activando la bandera "Other \config\flag". La razon de la configuracion previamente mencionada es que se decicio utilizar SLACC con DHCP, el fundamento utilizado para esta desicion radica en que los host (PCs) debian tener informacion DNS para poder acceder al servidor web, ademas de esto, para el desarrollo del laboratorio no se requeria llevar una trazabilidad del direccionamiento dinamico realizado por lo tanto no era necesaria una configuracion stateful. Por esas dos razones la configuracion utilizadad fue Stateless Slaac con DHCP para Guest e Internal y Stateless Slacc para las demas VLANS ya que no requerian del servicio DNS, todos los dispositivos con SLACC utilizaron EUI64 para autoconfigurar el ID utilizando la direcion MAC. La unica que no usa direccionamiento dinamico es native.

![Imagen ](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/DHCP%20POOL.png?raw=true)
> Imagen - Creacion y asignacion de Vlans Servidores

#### 3.1.2.2 Configuración Avanzada Lan servidores

Después de completar las configuraciones básicas de los dos servidores, es necesario habilitar los servicios HTTP en el servidor web. accediendo a su sección de servicios y activando y desactivando los servicios de HTTPS. Después de activar esta función, se pueden agregar los archivos necesarios para ver y usar la página web que se ha creado (HTML, CSS e imágenes utilizadas).

![Imagen ](https://github.com/Sloac21/WikiLab1/blob/7bca25c60ef9ca1841d28a515c8e6c32ededff6d/Config%20Avanzada%20Servidor%20WEB.png)
> Imagen - Configuracion Avanzada servidor WEB

Después de completar esta configuración, se puede proceder a configurar el servidor de DNS. Ingresar a servicios y seleccionar la opción DNS. El nombre del dominio, en este caso msj.net, que son las iniciales del grupo de trabajo, y la IP del servidor web.

![Imagen ](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/Configuracion%20Avanzada%20DNS.png?raw=true)
> Imagen - Configuracion Avanzada servidor DNS


#### 3.1.2.4 Configuración protocolos

##### 3.1.2.4.1 Configuración Protocolo SNMP

Para poder implementar y utilizar el protocolo SNMP (Simple Network Management Protocol) simplemente se realizara una corta configuracion dentro de cada uno de los dispositivos que se quieran monitorear y administrar. En este caso, se realizara la configuracion para los routers correspondientes a cada una de las intranets utilizando los comandos #snmp-server community public RO y #snmp-server community private RW. El primer comando esta construido por "snmp-server community" seguido por "public" que corresponde a la cadena de comunidad que luego sera necesaria para poder realizar la conexion de este dispositivo con el administrador, y finalmente "RO" que asigna esta cadena de comunidad como de "solo lectura". El siguiente comando tiene una estructura igual, donde los unicos parametros que cambian son la cadena de comunidad y el parametro "RW" el cual indica que esa cadena es de lectura y escritura.

Ademas de esto, el documento guia indica que debe haber una restriccion en donde solamente los dispositivos de la VLAN "internal" de cada intranet deben ser capaces de hacer uso de estre protocolo. Para esto se hara uso de una lista de control de acceso que se configurara en cada intranet. El detalle de esta configuracion se puede encontrar en el numeral 3.2.4.4.


##### 3.1.2.4.2 Configuración Protocolo OSPF

Configurar un protocolo que pudiera calcular la ruta más corta y eficiente fue importante para este laboratorio. Esto se debe a que existen varias formas de llegar al destino o dispositivo deseado en la topología dada. Por lo tanto, el grupo de trabajo utilizó el protocolo OSPF, que es "Open shortest path first", para optimizar y mejorar la eficiencia del laboratorio. Este protocolo fue elegido por su eficiencia, estabilidad (ya que se utiliza en redes de gran escala), rápido funcionamiento y/o convergencia y, lo que es más importante, su capacidad para adaptarse a cambios de topología. Ahora bien, cabe mencionar que en la topología dada, en la WAN(internet) se encontraba configurada, por un lado, OSPF y por otro EIGRP IPv4, mientras que fuera de esta Wan se debía configurar OSPF en IPv6.

Este protocolo se configuró en los routers. Su configuración consiste en entrar al command line de cada uno de ellos e ingresar al nivel (config#) y utilizar los siguientes comandos: router OSPF #(número que identificara al protocolo), donde debe de ingresar al siguiente apartado (config-router) si se estuviera configurando en el router. En este caso para la configuración para el OSPF que se configuro en IPv6 se utilizo el identificador OSPF 10 mientras que el OSPF utilizado en IPv4 se utilizo el identificador OSPF 1. Una vez ingresado se deben de agregar los direcciones de los dispositivos conectados directamente al dispositivo que se está configurando. Por ejemplo, si se tuviera una topología con 3 routers conectados entre sí, se deberá de agregar la dirección de los dos que se encuentran conectados. Utilizando el comando "network" seguido por la dirección IP de uno de los dispositivos(imaginemos que se está configurando el router 1, se debe de agregar la dirección del R2 y R3), a su vez se debe de poner la máscara de subred de la red agregada, sin embargo, esta se deberá de escribir de forma volteada. Esto es mayormente conocido como WILD CARD donde si la máscara de subred es 255.255.255.0 se deberá de escribir de la siguiente manera 0.0.0.255 (básicamente la negación de la máscara) y para acabar el comando se debe de agregar "área 0". Se deberá ver de la siguiente manera: "network 191.90.1.18 0.0.0.255 area 0" este proceso se deberá de realizar para todas las redes y en los dispositivos seleccionados. Todo esto se uso en 3 Routers, los cuales fueron: isp_fl, isp_bog, ips_esp.

Ejemplo configuracion

Router ospf 1

Network 191.90.1.16 0.0.0.3 area 0

**Configuracion OSPF para IPV&**

Ahora bien, el OSPF que se configuró en los dispositivos que manejaban un direccionamiento IPv6 a la hora de configurar OSPF 10. Para configurar estas rutas se deve de utilizar el comando router-id “El id del router” y luego fue nesario indicar en las interfaces que utilizarian este protocolo lo siguiente: ospf 10 en area 0.

Ejemplo configuración

Ipv6 router ospf 10

Router-id 1.1.1.1


##### 3.1.2.4.3 Configuración Protocolo EIGRP

Para este laboratorio, en el cual se buscaba conseguir la coexistencia entre direcciones IPv4 y IPv6, se debia de configurar diferentes protocolos. En la red Wan(internet) la única que manejaba direccionamiento Ipv4 en la topología se podía observar que una parte de esta red era manejada por el protocolo OSPF mientras que la otra era manejada por el protocolo EIGRP.

El protocolo EIGRP o Enhanced Interior Gateway Ruting Protocol es un protocolo de enrutamiento el cual permite que los routers tengan la capacidad de compartir información sobre las rutas disponibles y tomen decisiones de enrutamiento a partir de estas. Logrando asi que exista un intercambio de información de enrutamiento. Este protocolo Facilita la comunicación y el intercambio de información de enrutamiento entre routers, permitiendo que la red se adapte de manera eficiente a cambios en la topología y ofrezca rutas óptimas hacia destinos específicos.

Como se configura este protocolo. La configuración es supersencilla, se debe sé ingresar al router y habilitar el protocolo EIGRP por medio del comando router eigrp y el número que identificara este proceso localmente. Seguidamente, se debe de definir las redes o rutas que se desean anunciar por medio del protocolo por medio del comando network seguido por la dirección de red que se quiere distribuir, seguida por la negación de se mascara. 


Ejemplo configuracion

Router eigrp 1

network 192.168.1.0 0.0.0.255


##### 3.1.2.4.4 Configuración Protocolo Tunneling

En el contexto de este laboratorio, donde se buscaba la coexistencia entre direcciones Ipv4 y Ipv6, se hizo nesesario configura Tunneling. El cual permite la ecapsulacion de paquetes ipv6 en paquetes ipv4 para su traporte a traves d euna red ipv4 y luego descapsuarlos nuevamente a paquetes Ipv6. En la topologia trabajada las redes Intranet BOG y MAD al igual que la red lan se servidores trabajan con direcciones Ipv6, no obstante la red Wan(Internet) tiene direcciones Ipv4 por lo cual si se desea tener una conexión entre la Intranet Mad con las otras redes es necesario configurar este protocolo.

Para configurar Tunneling es nesesario identificar dos routers los cuales llamaremos fronterisos estos routers deven de sportar Dual Stack ya que seran nuestro puntos de entrada y salida del tunnel y donde ocurrira el ecampsulamiento. En la topologia, los routes que mejor cumplen esta funcion son ISP_BOG y ISP_ESP dado que se ecuentran coenctados por un lado a las redes IPV6 y a su vez a la red Ipv4. Una vez identificado estos routers se debe de configurar el router de entrada en el cual se realizara la ecapsulacion de la red Ipv6 en Ipv4. Dicha configuracion deve de realizarce en el comand line y utilizar los siguientes comandos: interface tunnel 10, ipv6 address (dirección IPv6), tunnel source (puerto de entrada de la informacion IPv6) y tunnel destination (dirección IPv4 del punto de salida). Ahora bien, dado que se esta trabando meidante el Protocolo OSPF se debe de agregar un comando mas para que el rpotocolo utilice la nueva interfaz de tunel creada por medio del comando: Ipv6 ospf 10 area 0. Una vez acabada esta configuracion se deve de replicar la misma configuracion en el router de salida. El espacio de direccionamiento ipv6 utilizado en el router ISP_BOG es 2001:1200:C1:3::1/64 mientras que el de el router ISP_EPS es 2001:1200:D1:3::1/64. EL tunnel que se configuro fue una manual dado que al analizar la topologia se identifico que no era indispensable point to multiple, si no, que con un point to point se lograba hacer el enrutamiento desde la red BOG hasta la red de MAD.

Ejemplo configuracion

Interface Tunnel 0

Mtu 1416

Ipv6 address 2001:1200:C1:3::1/64

Ipv6 osfp 10 area 0

Tunnel source Serial 10/0/0

Tunnel destination 191.90.1.13

tunnel mode Ipv6ip

Se configuro una ruta estática en el túnel para garantizar la distribución eficiente de todo el tráfico que ingrese por dicho túnel. Esta configuración asegura que todos los datos enviados a través del túnel sean enrutados de manera adecuada hacia sus destinos correspondientes, lo que mejora la eficacia y confiabilidad de la comunicación en la red

Ipv6 route 2001:1200:D1:1::/64 2001:1200:D1:3::1

##### 3.1.2.4.5 Redistribute 

Teniendo en cuenta que se trabajo con diferentes protocolos fue nesesario que esta informacion configurada en cada uno de ellos fuera distribuida entre todos los elementos de red. Con el fin, de permitir que todos los protocolos de erutamiento configurados trabajen de manera correcta y puedan coexistir al mismo tiempo, por medio del intercambio de informacion del enrutamiento. Es nesesario utilizarlo cuando se trabaja en coexistencia o en un entorno donde se trabajen con protocolos distintos como en este caso OSPF y EIGRP(IPv4).

En el caso de nuestra topologia, cuando se configuran OSPF y EIGRP para IPv4 y OSPF y estaticas para IPv6 en la misma red, es posible que los protocolos no compartan automáticamente información de enrutamiento entre sí debido a sus diferencias de protocolo. Para resolver esto, se emplea la redistribución. La forma de configurarlo es utilizando el comando redistribute y el protocolo al cual se desea desistribuir. En este caso en EIGRP IPv4 se deveria de configurar de la siguiente manera:

redistribute ospf 1 metric 10000 100 255 1 1500

Otros ejemplos:

redistribute eigrp 2 metric 100 subnets

redistribute static.


##### 3.1.2.4.6 Access List

Teniendo en cuenta que nos solicitan filtrado de paquetes, se debera usar y configurar el Access List (ACL), de esta forma se podra dar acceso y denegacion a los servicios propuestos en el problema del laboratorio, para esto mismo se debera configurar el mismo en el router con las reglas estipuladas para darle su comportamiento deseado. Para esto mismo primero crearemos el ACL para IPv6 dandole un nombre (ipv6-acl) para despues poder asignarlo a cada una de las interfaces requeridas, en este caso Fa0/0.10 y Fa0/0.20, para seguidamente aclarar si se aplicaria a la entrada de paquetes o a la salida de paquetes.

Para esto mismo deberemos darle las direcciones IPv6 de origen y destino, donde ademas se podra agregarle los puertos que seran usados por ACL para mayor versatilidad en su funcionamiento y ser mas preciso en sus reglas de acceso o salida. Una ves creado el ACL con sus respectivas reglas, se debera asignar dicho ACL al dispositivo, e interfaces mencionadas anteriormente, que va a monitoriear y filtrar el trafico. Se configuro de la siguiente manera: 

ipv6 access-list ipv6-acl

deny tcp 2001:1200:A1:2::/64 host 2001:1200:C1:1::2 eq 443

deny tcp 2001:1200:A1:1::/64 host 2001:1200:C1:1::2 eq www

permit udp 2001:1200:A1:2::/64 host 2001:1200:A1:2::1 eq snmp

deny udp any any eq snmp

permit tcp any any

permit udp any any

permit ipv6 any any

Entre otras reglas (Utilizadas principalmente en para gestionar el trafico hacia el servidor web), podemos resaltar la 3 y 4, las cuales nos ayudaran para poder negar el uso del protocolo SNMP a los dispositivos de la VLAN "User", solo permitiendo a los de la VLAN "Internal" el uso de esta funcion, ademas no permiten el uso de este protocolo a dispositivos externos a la intranet.

#### 3.1.2.4 FireWall

Con el objetivo de implementar un sistema de seguridad dentro de la red empresarial de Cisco Packet Tracer se realizo una configuracion de un FireWall basico con distintas reglas para negar o permitir el trafico. 

Este firewall esta enfocado en permitir el acceso a los servicios web y DNS en el DMZ y la proteccion de cada intranet frente a las "Areas" publicas. Para lograr esto se realizo la siguiente configuracion en el Router de Bogota:

ipv6 access-list firewall

 permit tcp any any eq 443

 permit tcp any any eq www

 permit ipv6 2001:1200:C1:1::/64 any
 
 permit ipv6 2001:1200:B1::/48 2001:1200:A1:1::/64

 permit ipv6 2001:1200:B1::/48 2001:1200:A1:2::/64

 deny ipv6 any 2001:1200:A1:1::/64

 deny ipv6 any 2001:1200:A1:2::/64

 permit ipv6 any any

Y seguidamente se configuro su equivalente para la red de madrid:

ipv6 access-list firewall

 permit tcp any any eq 443

 permit tcp any any eq www

 permit ipv6 2001:1200:C1:1::/64 any

 permit ipv6 2001:1200:A1::/48 2001:1200:B1:1::/64

 permit ipv6 2001:1200:A1::/48 2001:1200:B1:2::/64

 deny ipv6 any 2001:1200:B1:1::/64

 deny ipv6 any 2001:1200:B1:2::/64

 permit ipv6 any any

Y finalmente se asignaron cada una de estas listas a las interfaces "externas", las que se comunicaban con el internet ó DMZ. Gracias a esto se logra efectuar una comunicacion y acceso a los servicios DNS y WEB para cada una de las intranets, y se inhabilitan acciones como PINGs que vengan desde una red distinta a intranet de madrid o bogota para prevencion de ataques ó uso de protocolos como SNMP desde una intranet EXTERNA lo cual, de poder hacerce, podria representar una amenaza. De esta forma solamente se permitiran la comunicacion entre Intranets (Bogota y Madrid) y el uso de servicios WEB y DNS, y se bloqueara, en caso de haber otras intranets, la comunicacion desde intranets externas distintas a madrid y bogota. Cabe recalcar que la configuracion del ACL en el numeral 3.2.5.4 tambien hace parte del sistema de Firewall, principalmente permitiendo o denegando el uso de los servicios de SNMP ya que no dejara que los dispositivos de cada intranet modifiquen o adquieran informacion de intranets distintas a las suyas.

### 3.1.3 Verificación General

#### 3.1.3.1 Verificación routers y Switches

Para poder comprobar la correcta configuración de los routers y switches se utilizó la funcionalidad de Command line Interface. Donde utilizando el comando "show running-config" se puede observar la configuración del mismo y comparar con la tabla de subneteo su correcto funcionamiento.


![Imagen ](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/Verificacion%20Switch.png?raw=true)
> Imagen - Verificación SW

![Imagen ](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/Verificacion%20Router.png?raw=true)
> Imagen - Verificacion Router


#### 3.1.3.2 Verificación DHCP

Para comprobar el protocolo DHCPv6, se tuvo que revisar de manera detallada todos los dispositivos, los cuales obtuvieron su información de red por medio del mismo. Buscando que la información proporcionada por el mismo fuera correcta y coherente con lo que se buscaba en la topología de red. Buscando y comprobando sus IP's, que pertenecieran a las vlans correspondientes, la puerta de enlace fuera la indicada, al igual, que información crucial como la máscara de red y más información.

Como se puede ver en la segunda imagen, se pueden ver las configuraciones en los vlans con el DCHPv6, se ve como "ipv6 dhcp server guest" en la vlan .10 y asi sucesivamente en las demas vlans que tiene su respectivo pool de dhcp.


![Imagen ](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/Verificacion%20DHCP.png?raw=true)
> Imagen - Verificación DHCP

![Imagen ](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/Verificacion%20Router.png?raw=true)
> Imagen - Verificacion DHCP CLI

![Imagen ](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/DHCP%20POOL.png?raw=true)
> Imagen - Verificación Vlans Servidor DHCP

#### 3.1.3.3 Verificación asignación Vlans

Al buscar comprobar la correcta asignación de las vlans es totalmente necesario utilizar el comando "show vlans brief" en los switches dado que al utilizarlo podemos ver todas las vlans utilizadas/ asignadas a cada uno de ellos y como fueron aprendidas. A su vez, se debe de comprobar con la tabla de direccionamiento los puertos que debía de ser utilizados por cada una de ellas. También, es prudente comprobar la información de direccionamiento ubicada en el servidor DHCPv6, dado que, es este el que brinda la información al resto de dispositivos. Por lo que si esta información está mal desde este instante, el resto de dispositivos tendrá información errónea.


![Imagen ](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/Verificacion%20Vlans%20SW.png?raw=true)
> Imagen - Verificación Vlans SW




#### 3.1.3.4 Verificación Conectividad Vlans

Si se quiere verificar la conectividad de las Vlans es necesario utilizar el comando "ping" dado que este nos permite de manera rápida y concisa revisar si existe la comunicación en las Vlans. En primer lugar, se revisa si dicha comunicación se puede lograr entre dispositivos de la misma Vlan.

![Imagen ](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/PING%20MISMO%20VLAN.png?raw=true)
> Imagen - Verificación misma Vlan

Por otro lado, se utilizó el mismo proceso para comprobar la conexión entre dos dispositivos pertenecientes a otra Vlan. Confirmando así la correcta comunicación y configuración de las mismas.

![Imagen ](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/PING%20DIF%20VLAN.png?raw=true)
> Imagen - Verificación diferente Vlan

#### 3.1.3.5 Verificación servidores WEB Y DNS

Para comprobar el funcionamiento de los servidores pertenecientes a la red "Lan de Servidores" se debe de ingresar a la página web (mcs.net) desde alguno de los PC. Esto de debe de hacer en el apartado de desktop--> Web Browser. Si se puede visualizar la página se puede concluir si correcto funcionamiento.

![Imagen ](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/VERIFICACION%20PC%202%20DNS%20y%20WEB%20SERVER.png?raw=true)
> Imagen - Verificación servidores web y DNS


#### 3.1.3.6 Verificación acceso a página WEB

Con el fin de verificar que todos los hosts pueden acceder a la página WEB se debe de acceder a web browser y buscar la página web mcs.net y verificar que se abra de manera correcta.

![Imagen ](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/VERIFICACION%20PC.png?raw=true)
> Imagen - Verificación Pagina web desde PC


#### 3.1.3.7 Verificación Multilayer Switch

Para verificar la correcta configuración del MultiSW se debe de revisar meticulosamente las vlans asignadas y los puertos troncales. Con esto se puede verificar que está realizando su trabajo de manera correcta y no dando información errónea.

![Imagen ](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/VERIFICACION%20MLS.png?raw=true)
> Imagen - Verificación Multilayer Switch Puertos troncales


#### 3.1.3.8 Verificación Protocolos

##### 3.1.3.8.1 Verificación OSPF, EIGRP, Redistribute

Para verificar que se configuró de manera correcta el protocolo se deberá utilizar el command line y por medio del comando "show running-config" y revisar la correcta asignación de las redes.

![Imagen ](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/Verificacion%20OSPF.png?raw=true)
> Imagen - Verificación OSPF

Se uso dos veces OSPF, uno OSPF 1 que se usa para la IPv4 mientras el OSPF 10 se uso para el IPv6. Tambien se puede ver en la imagen anterior que los 3 protocolos usados, OSPFv4, OSPFv6 y EIGRP estan usando redistribute para poder comunicar la informacion que tienen cada uno.


![Imagen ](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/EIGRP%20OSPF%20v6.png?raw=true)
> Imagen - Verificación OSPF y EIGRP

Para verificar que se configuró de manera correcta el protocolo se usa el comando "ping" desde una PC de ESP al servidor web y revisar la correcta ejecución del comando.

![Imagen ](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/Verificacion%20OSPF%20Ping.png?raw=true)
> Imagen - Verificación OSPF Ping

![Imagen ](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/OSPF%20v4%20Iterno.png?raw=true)
> Imagen - Verificación OSPF Interno


##### 3.1.3.8.2 Verificación Access List

Para verificar que se configuró de manera correcta el protocolo se deberá conectar al Web Server desde 2 PCs diferentes, una Interna y una de tipo Guest para ver que en las que no tienen acceso, se mostrara Timeout y en las que sí tienen acceso se podrá visualizar la página web.
 
![Imagen ](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/Verificacio%CC%81n%20ACCess%20List%20BOG%20PC%203-4.png?raw=true)
> Imagen - Verificación Access List ESP PC 7-8

![Imagen ](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/%20Verificacio%CC%81n%20Access%20List%20ESP%20PC%207-8.png?raw=true)
> Imagen - Verificación ACCess List BOG PC 3-4

##### 3.1.3.8.3 Verificación Tunneling

Para verificar que se configuró de manera correcta el protocolo de tunneling se debera enviar paquetes mediante el PDU y verificar que dichos mensajes se siendo encapsulados a la hora de envio.

![Imagen ](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/Verificacion%20Tunnel%20PDU.png?raw=true)
> Imagen - Verificación Tunneling

![Imagen ](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/Tunnel%20Verif.png?raw=true)
> Imagen - Verificación Tunneling CLI

![Imagen ](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/Tunnel%20Otro%20lado.png?raw=true)
> Imagen - Verificación Tunneling CLI Otro Lado

##### 3.1.3.8.3 Verificación protocolo SNMP (Comandos GET y SET y Firewall) 

Para realizar la verificacion del funcionamiento de SNMP se tomaran ejemplos desde los PCs 1 y 2 de Bogota y Madrid respectivamente. Empezando por bogota al momento de acceder al PC1 al apartado de "MIB Browser" se procedera a acceder al router de bogota introduciendo la informacion de direccion, puerto, comunidad de escritura y lectura y version. Seguidamente vamos a navegar por el arbol MIB hasta encontrarnos con el objeto de "SysDescr" el cual vamos a consultar utilizando la operacion GET. A partir de esto nos encontramos con un mensaje de error lo cual quiere decir que el ACL configurado para no dejar acceder al protocolo SNMP a los dispositivos de la VLAN Guest esta funcionando perfectamente ya que el PC1 hace parte de esta red.

![Imagen ](https://github.com/mnuP/Lab-AR-3/blob/main/Screenshot%202023-11-12%20185450.png)
> Imagen - Verificación SNMP GET desde Intranet Bogota y ACL Negando SNMP

Seguidamente se realiza el mismo procedimiento desde el PC2, esta vez desde la intranet de Madrid. Al momento de intentar acceder al objeto "SysDescr" utilizando la operacion GET obtenemos:

![Imagen ](https://github.com/mnuP/Lab-AR-3/blob/main/dddd.png)
> Imagen - Verificación SNMP GET desde Intranet Madrid y ACL Permitiendo SNMP

A su vez, podemos utilizar la operacion SET para modificar alguno de los atributos del dispositivo, en este caso se realizara una modificacion al nombre o "SysName" teniendo como resultado el nombre de "principal_De_Madrid", esto se puede observar a continuacion.

![Imagen ](https://github.com/mnuP/Lab-AR-3/blob/main/set.png)
> Imagen - Verificación SNMP SET desde Intranet Madrid y ACL Permitiendo SNMP

Finalmente se realizara una comprobacion de acceso al router de Bogota desde la intranet de madrid, un proceso que no deberia estar permitido y cuya funcionalidad reside en un ACL configurado en los routers. Para esto desde el PC2 de madrid se ingresa la informacion para acceder al router de Bogota y se obtiene un mensaje negativo indicando que no fue posible esta operacion, esto nos indica que el funcionamiento del ACL es correcto.

![Imagen ](https://github.com/mnuP/Lab-AR-3/blob/main/ext.png)
> Imagen - Verificación SNMP GET externo desde Intranet Madrid y ACL Negando SNMP




## 3.2 Configuracion y Verificacion Mininet.

## 3.2.1 Instalaciones

Aca se podran ver los programas necesarios para poder ejecutar el proyecto.

## 3.2.1.1 Vagrant

Con el fin de poder hacer la práctica de SDN se deben llevar a cargo unas cuantas instalaciones, una de ellas es la instalación de vagrant, el cual se encargará de crear la máquina virtual correspondiente con los componentes necesarios para abordar el proyecto solicitado, para esto se deberá bajar el instalador de vagrant desde la página oficial de Vagrant, e instalarlo en la máquina en uso.

## 3.2.1.2 Virtualbox

Posteriormente, Vagrant necesita de una máquina virtual, la que ellos recomiendan en Virtual Box, por lo cual se deberá bajar el respectivo software e instalar Virtualbox en la máquina de uso.

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/Inicializacion%20VM.png?raw=true)
> Imagen - Virtualbox isntalacion.

## 3.2.1.3 Mininet

	Mininet, uno de los componentes que se deberá usar en este proyecto, se bajará al hacer vagrant up con el git clone del repositorio especificado por la práctica propuesta por el profesor, en caso de haber errores se puede instalar manualmente dentro de la máquina virtual en virtualbox con “sudo apt-get install mininet”


## 3.2.2 Configuracion Mininet

Una vez bajado el repositorio proporcionado por la guía, se deberá hacer “cd” a él mismo mediante la terminal, una vez encontrado en el directorio donde se bajó/clono el repositorio

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/Configuracion%20Mininet.png?raw=true)
> Imagen - Mininet cd al repositorio.


Se deberá hacer “vagrant up” que se encargará de hacer la instalación del repositorio mediante el archivo .sh dentro de virtualbox. Esto puede tomar unos minutos en instalar todas las dependencias y archivos necesarios para la práctica.

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/vagrant%20up.png?raw=true)
> Imagen - vagrant up.

Una vez creado todo esto, se podrá hacer el “vagrant ssh” a la máquina virtual creada, esto nos dejará poder ver por medio del terminal todo lo que tiene dicha máquina virtual y poder usarla desde la terminal de la PC y no desde la terminal proporcionada por virtualbox.



## 3.2.3 Configuracion Visual Studio

Para hacer la conexión con Visual Studio, la cual es opcional pero ayuda a mejorar la visibilidad y el codeo del proyecto dentro de la máquina virtual, se deberá correr el código de “vagrant ssh-config” cuando uno está en el repositorio del proyecto en la terminal, lo cual nos dará una configuración de ssh que podemos ingresar a visual studio para poder hacer la conexión ssh desde el mismo. Una vez hecha la conexión será mucho más fácil navegar y visualizar los archivos dentro de la máquina virtual, al mismo tiempo de poder crear, ver, modificar y eliminar archivos dentro de la máquina virtual.

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/vagrant%20ssh-config.png?raw=true)
> Imagen - vagrant ssh-config.

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/SSH%20VSCode.png?raw=true)
> Imagen - SSH Visual Sudio.


## 3.2.4 Configuracion Avanzada

## 3.2.4.1 Creación Topología

Para crear la topología se crea un archivo .py llamado topología.

La topología deberá usar la librería mininet para unas funcionalidades, esta librería se creó cuando se inicializó la máquina virtual mediante el vagrant up.

Para la creación de la topología propuesta, en la cual tenemos una oficina de 3 pisos cada uno con un host conectado, cada una con su respectivo switch, y su propia vlans, que estarán conectadas a un switch core que se encargará del tráfico, el cual está conectado a un switch que tendrá un servidor conectado al mismo, y al mismo tiempo ese switch core tendrá un host que viene por fuera, externo a la red de la empresa que nos proporciona el uso de firewalls para que este mismo no pueda tener acceso al server o a los host. Por esto mismo tendremos que crear un total de 5 switches, 5 hosts y el controlador que se encargará de toda la lógica del firewall para ver qué paquetes pasan y cuales no tienen acceso, al mismo tiempo que chequear las vlans y enrutamientos de los paquetes.

la creación de los hosts respectivos se hace mediante el código:

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/host%20creation.png?raw=true)
> Imagen - Creacion Hosts.

Para cada host se le asigna una MAC adress, una IP y el puerto de conexión que usará.


la creación de los switches se hace usando el siguiente código:

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/switches%20Creation.png?raw=true)
> Imagen - Creacion Switches.

se deberá agregar los links entre las partes necesarias usando el código:

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/add%20Links.png?raw=true)
> Imagen - Creacion Switches.


Aca se especifica qué dispositivos están conectados con cuales, por ejemplo el host1 al switch1, el cual deberá estar conectado al switch core y así respectivamente con cada uno, sin crear conexiones extras innecesarias.

Para esto se usó como base el part2.py que trae el git una vez clonado, y se crea un nuevo archivo .py con la nueva topología propuesta.


## 3.2.4.2 Creación Controlador

Para la creación del controlador se crea otro archivo .py, llamado controller.

Esta misma deberá usar la librería POX, la cual se creó con la máquina virtual para su correcto funcionamiento dado que tiene muchas funciones esenciales y de suma importancia para poder hacer que el controlador funcione de la manera correcta.

Este archivo tendrá la lógica de cómo debería funcionar el switch core que es el que se encarga de todo el firewall que se le implementara.

El mismo hace los setups de cada componente proporcionando un dpid con el cual se identificará, y una vez tenido dicho ipid se le hará una función que a algunos les deje pasar todo el tráfico, otros deberán tener bloqueado todo tráfico, y otros deberán tener bloqueados ciertos accesos a ciertos lugares, ejemplo al servidor, esto se hará paso a paso.

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/inicializar%20switches%20controller.png?raw=true)
> Imagen - Obtener IPIDs y configuracion.

Se le crean las funciones de bloqueo y acceso:

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/controller%20accesos.png?raw=true)
> Imagen - Funciones de acceso y bloqueo.


Aca se ven en mas detalle estas funciones:

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/firewall%20accesos.png?raw=true)
> Imagen - Funciones de acceso y bloqueo 2.


Primero el permit all traffic se hará usando el siguiente código:

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/allow.png?raw=true)
> Imagen - Funcion Allow.


Para el bloqueo de ICMP hacia el servidor se hará mediante el código:

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/block.png?raw=true)
> Imagen - Funcion bloqueo.

La navegacion interna se hará mediante el código:

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/interno%20a%20externo.png?raw=true)
> Imagen - Funcion Interna Externo.

Después usando un código similar podemos bloquear el acceso de X al servidor usando este código:

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/block.png?raw=true)
> Imagen - Funcion bloqueo.


la cual su única diferencia es que este tiene un source y destination que especificamos como donde se bloquea

Para todo esto se usa la tabla de enrutamiento IPS que tiene en la primera parte la IP y en la segunda el puerto que se utiliza, de esta forma podemos ir llamándolos en cada una de las funciones como deseemos y especificar cuál usar para dejar o restringir accesos.


## 3.2.4 Verificaciones

## 3.2.4.1 Verificación vagrant up

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/vagrant%20up.png?raw=true)
> Imagen - Verificación vagrant up.


## 3.2.4.2 Verificación ssh

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/Vagrant%20SSH.png?raw=true)
> Imagen - Verificación SSH.

## 3.2.4.3 Verificación Visual Studio conection

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/SSH%20VSCode.png?raw=true)
> Imagen - Verificación SSH Visual Studio.


## 3.2.4.4 Verificación topologia

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/topologia%20connect.png?raw=true)
> Imagen - Verificación Topologia coneccion.


## 3.2.4.5 Verificación Controlador

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/controller%20connect.png?raw=true)
> Imagen - Verificación Topologia coneccion.


## 3.2.4.6 Verificación funcionamiento

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/pingall.png?raw=true)
> Imagen - Verificación Funcionamiento.



***
## 4. RESULTADOS Y ANÁLISIS

## 4.1 Parte 1 (Packet Tracer)

### 4.1.1 Presente el  análisis  y  proceso de  configuración  de  los  servicios  de  red  requeridos para  el  correcto funcionamiento de la red empresarial.

En este laboratorio, se ha estructurado una topología de red que consta de dos categorías principales de dispositivos: terminales e intermedios. Estos dispositivos están distribuidos estratégicamente en varias redes.Dentro de la categoría de dispositivos terminales, encontramos una variedad de equipos que incluyen 8 PCs, 4 impresoras y 4 IP Phones. Estos dispositivos están ubicados en las redes "Intranet BOG" y "Intranet MAD". Además, en estas redes se encuentran 3 servidores que desempeñan un papel fundamental en el funcionamiento de la red. Por otro lado, en la categoría de dispositivos intermedios, contamos con 6 switches distribuidos de la siguiente manera: 3 en la red "Intranet BOG", 2 en la red "Intranet MAD" y 1 en la red "LAN Servidores". Además, se incorpora un multilayer switch en la red "Intranet MAD" y un router que actúa como punto de conexión entre "Intranet MAD" y la red WAN de Internet. También, se utilizan 4 routers específicos para la conexión a Internet.

La configuración de estos dispositivos implica asignar direcciones IP, máscaras de subred y configuración de puertos de enlace. Para lograrlo, se utilizan protocolos de asignación como DHCP o configuración manual. Los servidores DHCP se implementan en las redes Intranet para lograr una rápida configuración de los hosts. Los PCs y las impresoras también hacen uso de DHCP. La configuración especial del switch requiere investigar y ajustar su información de direccionamiento. Luego, se habilitan los servicios DHCP en las puertas de enlace de las Intranets, donde se configuran las respectivas VLAN con puertas de enlace, servidores DNS, direcciones IP y máscaras de subred.

En los servidores web, se activan los servicios HTTP y se cargan archivos para su visualización. El Multilayer Switch se configura mediante la creación de VLAN, asignación de direcciones IP y configuración de puertos troncales. Se habilita el enrutamiento IP y se conecta con el router para posibilitar el enrutamiento de paquetes. En este escenario, se opta por el protocolo OSPF para lograr un enrutamiento eficiente, el cual se configura en routers, servidores y el Multilayer Switch.

Cabe recalcar, que base del laboratorio se trabajo sobre una red IPv6 en todas las redes internas, específicamente a través del protocolo de enrutamiento OSPF. Esto permite que los dispositivos en "Intranet BOG" y "Intranet MAD" se comuniquen eficazmente utilizando direcciones IPv6. Sin embargo, en la red WAN de Internet, se continúa utilizando IPv4, y se emplean tanto el protocolo OSPF como EIGRP para facilitar el enrutamiento de los paquetes a través de la red global.Además de la configuración de direccionamiento IPv6, se lleva a cabo la configuración de rutas estáticas para IPv6, lo que proporciona una mayor flexibilidad en el enrutamiento de datos dentro de la red. Un componente esencial en esta configuración es la implementación de un túnel punto a punto manual, que permite la comunicación entre redes IPv6 e IPv4, logrando así la coexistencia de ambas versiones del protocolo en la red. 

Finalmente, se hacen uso de protocolos de administracion y servicios de seguridad, SNMP y Firewalls especificamente. Empezando por SNMP, es el protocolo que nos permitira utilizar dos caracteristicas principales para la obtencion de informacion y modificacion de esta "SET" y "GET" respectivamente. Por el lado del Firewall, es un sistema que implementa metodos para brindar seguridad dentro de la red, para conseguir esto se configuran listas de control de acceso con parametros (reglas) asignadas por el administrador para negar o permitir el trafico entre redes. Estos protocolos y servicios se configuran en los routers de BOGOTÁ y MADRID, como parte de las medidas de seguridad y administracion implementadas en la red. Y, especificamente para el Firewall, ya que este esta construido a partir de listas de acceso, estas mismas deben ser asignadas a las interfaces del router establecidas por el administrador para poder surtir efecto en el filtrado de paquetes y asi proporcionar una capa de seguridad para la red.


### 4.1.2 Compare el flujo bidireccional de datos generado al acceder al Servido Web por el puerto 80 y 443 desde los PC1 y PC6 utilizando un navegador Web. Justifique su análisis utilizando capturas con el simulador y los filtros de paquetes de Cisco Packet Tracer.


Con el fin se comprobar el flujo bidireccional de datos cuando el Pc1 y PC6 acceden a la pagina web, es nesesario utilizar la herramienta de simulacion de cisco packet tracer. La cual nos permite ver graficamente y detalladamente el mocimiento bidireccional que se mueve a traves de la topologia para accedes al servidor DNS. Para dar comienzo a la simulacion se deve de activar e ingresar a a uno de los PC's, ingresar al apartado de WEB BROWSER y se haga el request para acceder al dominio creado (https://msj.net).

#### 4.1.2.1 Flujo bidireccional PC1-Pagina WEB

Una vez activada la herramienta de simulacion, se tiene que activar la simulacion y se podra observar graficamente como el request generado por el Pc1 se mueve a traves de la topologia hasta llegar al servidor DNS y se devuelve hasta el PC1 nuevamente. Esto nos permite observar y analisar el flujo de datos.

En primer lugar, se puede observar como el PC1 crea un DNS query con destino el servidor DNS.

![Imagen](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/632d398ee58b602f527fa6748aed90b6777561c2/Request%20Pc1-Web%20Server.png)
> Imagen- flujo bidireccional pc1-pagina web

Este usa su default gateway(en este caso SW2) para mandar el query y dar comienzo al flujo de datos.

![Imagen](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/632d398ee58b602f527fa6748aed90b6777561c2/Pc1%20Router%20Bog-Sw2%20Red%20Web.png)
> Imagen- flujo bidireccional pc1-pagina web

El query se mueve a través de los Sw para poder llegar al Sw que le dará la salida de la red Intranet a la cual pertenece.

![Imagen](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/632d398ee58b602f527fa6748aed90b6777561c2/Salida%20PC1%20de%20Intranet%20Bog.png)
> Imagen- flujo bidireccional pc1-pagina web

El query sale de la topología y llega al Router_BOG donde se lee su información donde se saca su destino, el cual en este caso es el Sw de la "LAN de Servidores".

![Imagen](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/632d398ee58b602f527fa6748aed90b6777561c2/Pc1%20Router%20Bog-Sw2%20Red%20Web.png)
> Imagen- flujo bidireccional pc1-pagina web

El query llega al Sw que controla los servidores y lo manda al servidor DNS.

![Imagen](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/632d398ee58b602f527fa6748aed90b6777561c2/Llegada%20PC1%20request%20al%20DNS%20Server.png)
> Imagen- flujo bidireccional pc1-pagina web

El query llega al servidor DNS para acceder al dominio y manda una respuesta.

![Imagen](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/632d398ee58b602f527fa6748aed90b6777561c2/Llegada%20PC1%20request%20al%20DNS%20Server.png)
> Imagen- flujo bidireccional pc1-pagina web

La respuesta se devuelve por el mismo camino, el cual tomo el query para llegar al servidor.

![Imagen](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/632d398ee58b602f527fa6748aed90b6777561c2/DNS%20response%20PC1%20request%20.png)
> Imagen- flujo bidireccional pc1-pagina web

La respuesta llega al PC1 y se le da acceso al HTML.

![Imagen](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/632d398ee58b602f527fa6748aed90b6777561c2/Coneccion%20Pc1%20web%20server.png)
> Imagen- flujo bidireccional pc1-pagina web

#### 4.1.2.2 Flujo bidireccional PC6-Pagina WEB

Una vez activada la herramienta de simulacion, se tiene que activar la simulacion y se podra observar graficamente como el request generado por el Pc6 se mueve a traves de la topologia hasta llegar al servidor DNS y se devuelve hasta el PC6 nuevamente. Esto nos permite observar y analisar el flujo de datos.


Se crea un query en el Pc6 para acceder al servidor DNS.

![Imagen](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/632d398ee58b602f527fa6748aed90b6777561c2/Request%20Pc5-Web%20Server.png)
> Imagen- flujo bidireccional pc6-pagina web

El query a través del Sw6 llega al multilayer switch para salir de la intranet.

![Imagen](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/632d398ee58b602f527fa6748aed90b6777561c2/Salida%20PC6%20de%20Intranet%20MAD%20-%20Router%20R2_ESP.png)
> Imagen- flujo bidireccional pc6-pagina web

El query sale de la intranet y llega al Router2_ESP el cual mandara la informacion al router ISP_ESP donde esta el tunnel que cambiara si informacion IPV6 a IPv4 para darle paso por la WAN INTERNET.

![Imagen](https://github.com/Sloac21/WikiLab1/blob/1092386c8b720ca04b933276376925461c65c0ad/Flujo%20bidireccional%20Pc6-Pagina%20web%203.png)
> Imagen- flujo bidireccional pc6-pagina web

![Imagen](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/cc2910994231a902c93bbf00fcbb59c318d41fad/Tunnel%20Pc6%20request.png)
> Imagen- flujo bidireccional pc6-pagina web

El query se desplaza por el internet llegando al Router_Bogota el cual descomprime la informacion IPv4 y la vuelve IPv6 que le dará paso a la red "LAN Servidores".

![Imagen](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/632d398ee58b602f527fa6748aed90b6777561c2/PC6%20Request%20-%20wan%20Internet.png)
> Imagen- flujo bidireccional pc6-pagina web

![Imagen](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/06337d3d6e0f0fe1b228391f7efdbf49d4867a24/Salida%20Tunnel%20Pc6.png)
> Imagen- flujo bidireccional pc6-pagina web

El query llega al servidor DNS para acceder al dominio y manda una respuesta.

![Imagen](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/632d398ee58b602f527fa6748aed90b6777561c2/PC6%20Request%20-%20DNS%20Server.png)
> Imagen- flujo bidireccional pc6-pagina web

La respuesta se devuelve por el mismo camino, el cual tomo el query para llegar al servidor.

![Imagen](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/632d398ee58b602f527fa6748aed90b6777561c2/DNS%20response%20Pc6%20request.png)
> Imagen- flujo bidireccional pc6-pagina web

La respuesta llega al PC y se le da acceso al HTML.

![Imagen](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/632d398ee58b602f527fa6748aed90b6777561c2/Llegada%20PC6%20request%20al%20DNS%20Server.png)
> Imagen- flujo bidireccional pc6-pagina web

### 4.1.3 Explique el flujo bidireccional de mensajes SNMP intercambiados entre los dispositivos gestionados desde las diferentes Intranets al utilizar capacidades “get” y “set” sobre una variable MIB de su elección. Justifique su análisis utilizando capturas con elsimulador y los filtros de paquetes de Cisco Packet Tracer.

#### 4.1.3.1 Flujo Bidireccional GET

Para empezar a realizar un analisis de este flujo se comenzara por consultar la variable "SysDescr" del router de Bogota desde el PC2 de la intranet de Madrid generando el siguiente paquete:

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/primer.png)
> Imagen- Generacion de paquete a partir de la consulta GET "SysDescr"

Este paquete es enviado al switch directamente conectado a este PC y a partir de STP va pasando por varios de los Switches buscando llegar hasta su destino, su puerta de salida por defecto (Interfaz del router):

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/segun.png)
> Imagen- Paquete de capa 2 avanzando por los Switches.

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/tercer.png)
> Imagen- Paquete de capa 2 avanzando por los Switches.

Seguidamente, el paquete llega hasta el router el cual lo acepta y manda una respuesta al dispositivo administrador (PC), todo esto realizandose en el puerto 161.

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/cuar.png)
> Imagen- Respuesta del router a comando GET.

Vuelve a viajar por los switches

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/quin.png)
> Imagen- Paquete de capa 2 volviendo por los Switches.

Hasta llegar al dispositivo adiminstrador el cual acepta y procesa este paquete obteniendo efectivamente la informacion consultada mediante el GET.

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/sex.png)
> Imagen- Paquete luego de llegar al administrador (PC).

Para obtener la siguiente informacion:

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/fin.png)
> Imagen- Informacion Obtenida.

#### 4.1.3.2 Flujo Bidireccional SET

Para verificar el flujo bidireccional de una operacion SET se realizara el mismo procedimiento desde el PC2. Se comienza por generar la operacion desde el MIB Browser cambiando el nombre del router:


![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/primerS.png)
> Imagen- Generacion de la Operacion SET.

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/segunS.png)
> Imagen- Generacion de la Operacion SET (Paquete).

Este paquete se encamina a los switches para llegar hasta el router. 

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/tercerS.png)
> Imagen- Paquete de capa 2 avanzando por los Switches.

Luego, es aceptado por el router y se puede observar como pasa las reglas y criterios de la ACL (Ser parte de la VLAN Internal) configurada en esa interfaz (Fa0/0.20), el router procesa el paquete y luego crea uno nuevo con una respuesta GET, el cual llevara el nuevo nombre del router.

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/cuarS.png)
> Imagen- Paquete aceptado por el router cumpliendo con la ACL.


![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/quinS.png)
> Imagen- Paquete GET generado por el router devolviendo el nuevo valor del nombre.

Este paquete es seguidamente enviado de vuelta hasta el dispositivo administrador (PC) el cual acepta y procesa el paquete obteniendo el nuevo nombre que ha configurado para el router.

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/sepS.png)
> Imagen- Paquete al llegar al dispositivo administrador (PC).

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/sexS.png)
> Imagen- Resultado operacion SET.

## 4.2 Parte 2 (Mininet)

### 4.2.1 Explique el funcionamiento de  la red empresarial emulada en Mininet utilizando comandos tales como iperf y pingall

En la red empresarial emulada en Mininet, hemos configurado un entorno donde los nodos autorizados dentro de la empresa pueden comunicarse entre sí y con el servidor del centro de datos. Utilizando el comando "pingall", hemos verificado la conectividad entre todos los nodos, asegurándonos de que puedan enviar y recibir paquetes ICMP sin restricciones. Esto se evidencia en la captura de pantalla del comando "pingall", donde todos los nodos, excepto hnotrust1, muestran una comunicación exitosa.

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/pingall.png?raw=true)
> Imagen - Pingall.


Además, hemos utilizado el comando "iperf" para realizar pruebas de rendimiento en la red. En particular, ejecutamos "iperf" entre hnotrust1 y h10, así como entre h10 y serv1. Aunque no se muestra en los comandos, hemos configurado la red de manera que hnotrust1 no pueda transferir tráfico ICMP a h10, h20, h30 o serv1. Esta restricción se refleja en la captura de pantalla del comando "iperf", donde se evidencia que hnotrust1 puede transferir datos a otros hosts, pero no a serv1.

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/iperf.png?raw=true)
> Imagen - iperf h10 a serv1.


![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/ping.png?raw=true)
> Imagen - ping hnotrust1 a h10.

El controlador POX se ha diseñado para gestionar estas restricciones. Se han implementado reglas específicas en los switches para bloquear el tráfico no autorizado desde hnotrust1 hacia serv1 y para limitar el tráfico ICMP desde hnotrust1 hacia los hosts regulares. La captura de pantalla del comando "dpctl dump-flows" muestra todas las reglas que se han insertado en los switches para lograr estos objetivos. Estas reglas han sido cuidadosamente configuradas para permitir la comunicación esencial mientras se aplican restricciones específicas para proteger la red de accesos no autorizados y para evitar la revelación de direcciones IP internas al Internet no confiable.

![Imagen](https://github.com/mnuP/Lab-AR-3/blob/main/dump%20flows.png?raw=true)
> Imagen - Dump Flow.


***

## 5 Revisión bibliográfica sobre el paradigma de Redes definidas por Software 

Las Redes Definidas por Software (SDN) representan un enfoque revolucionario en la gestión de redes al separar el plano de control del plano de datos [8]. En el paradigma tradicional, estos dos planos están integrados en dispositivos de red, lo que dificulta su gestión individual. La importancia de SDN radica en su capacidad para ofrecer flexibilidad, agilidad y eficiencia en la gestión de la red.

En términos de funcionamiento, SDN emplea un controlador SDN, un dispositivo de software que centraliza el plano de control. Este controlador se comunica con dispositivos de red llamados dispositivos de ruta de datos SDN, los cuales carecen de capacidad de control y solo reenvían el tráfico según las instrucciones del controlador. Las aplicaciones SDN, programas que utilizan la interfaz de programación de aplicaciones (API) del controlador, permiten implementar servicios, responder a eventos y optimizar el rendimiento de la red.

Existe un contraste significativo entre las redes SDN de arquitectura abierta, que fomentan la interoperabilidad y competencia mediante estándares abiertos, y las de arquitectura cerrada, que optan por estándares propietarios, permitiendo un control más específico para mejorar el rendimiento y la fiabilidad de la red. Esta diferenciación es esencial para comprender las dinámicas y elecciones estratégicas en la implementación de SDN.
Las ventajas de SDN son notables. Proporciona flexibilidad y agilidad al facilitar la gestión centralizada de la red mediante software. Aumenta la seguridad al permitir una aplicación más eficaz de políticas de seguridad. Además, mejora la eficiencia al automatizar tareas de gestión, liberando tiempo para otras responsabilidades. SDN también posibilita la utilización de hardware y software de diferentes proveedores.[8]

No obstante, SDN presenta limitaciones. Su implementación y gestión son más complejas en comparación con las redes tradicionales. Además, su dependencia de estándares abiertos puede generar desafíos, y las redes SDN de arquitectura abierta pueden experimentar menor rendimiento y fiabilidad. Lo cual es crucial tener en cuenta a la hora de utilizar este paradigma.

En conclusión, SDN es una tecnología emergente con el potencial de transformar la gestión de redes. A pesar de algunas limitaciones, sus ventajas en flexibilidad, agilidad y eficiencia son destacables [8]. Con el tiempo, es probable que SDN continúe desarrollándose y madurando, superando sus limitaciones y estableciéndose como el paradigma dominante en la gestión de redes.



## 6. Retos y Recomendaciones del grupo de trabajo

### 6.1 Dificultades Mininet
Una de las grandes dificultades para este proyecto fue, primero, la creacion de la maquina virtual usando vagrant dado que muchas veces daba timeout y no debaja conectarse al repositorio creado, con este mismo problema salia que debes en cuando las dependencias no se creaban por lo cual se debian crear manualmente dentro de la maquina virtual y los componentes podrian estar desactualizados por lo cual se debia actualizar todo por linea de comando en la terminal.

Atado a las dependencias siepre habia problemas con los llamados a las dependencias y liibrerias usadas, por lo cual era necesario colocar ciertos archivs en lugares especificos para correrlos correctamente y sin problemas, lo cual muchas veces requeria de permisos que no teniamos en la consola, lo cual nos llevaba a usar sudo, y al ser una terminal por donde se hacia todo, se debia usar un editor de texto en terminal, en este caso vim, el cual no ayudaba a hacer cambios rapidos y grandes como hacerlo en visual estudio, esto por los permisos que no dejaban editarlos de otra forma.

Mas problemas atados con la informacion era del uso del controllador, dado que se recomendaba usar pox, pero no funcioanaba muchas veces, por lo cual recurrimos a usar ryu, otro controllador similar, el cual nos trajo nuevos problemas, y magicamente pox a los siguientes dias decidio funcionar como debia sin haberle hecho ninguna modificacion alguna, muchas cosas no funcionaban al rato de instalarlo y reiniciar, pero magicamente despues de unos dias sin hacerle nada por darnos por vencido, deciden funcionar como deberian lo cual no ayudaba con la confuncion y tiempo perdido para que las cosas funcionen como debian en un tiempo adecuado.

Posteriormente, por falta de documentacion, las replicas en computadores de los otros integrantes daban problemas distintos, teniendo en cuenta que todos tenian exactamente el mismo codigo, misma instalacion de dependencias y las mismas maquinas virtuales. Para resolver dichos problemas se tuvo que buscar en forums si alguna persona tuvo problemas similares.


### 6.2 Dificultades Packet Tracer

Una de las dificultades presentadas, consiste en la continuidad del Bug presentado en el LAB#2, donde aparecia un mensaje de error critico que cerraba el archivo de packet tracer. Este error, se volvio a presentar en el desarrollo del tercer laboratorio y tuvo afectaciones en el mismo borrando y alterando distintas configuraciones principalmente de routers. 

![Imagen](https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/bug.png)
> Imagen- Bug Packet Tracer

EL archivo log del Bug presentado se encuentra anexo dentro del repositorio y su direccion se puede encontrar en las referencias[7].

### 6.3 Recomendaciones

Finalmente, aunque de igual manera sumamente significativo, el equipo presenta diversas sugerencias para aquellas personas que deseen utilizar el presente informe en calidad de fuente de inspiración o manual en futuros proyectos. En un enfoque general, se recomienda abordar tareas similares con una meticulosa atención al detalle al momento de llevar a cabo adiciones o modificaciones en la configuración del marco de trabajo. Es crucial mantener una secuencia lógica, establecer conexiones coherentes entre los dispositivos y mantener un registro preciso de los datos gestionados, tales como direcciones IP, tablas de enrutamiento y Vlans. Estos procedimientos revisten una gran importancia, no solamente en términos de ahorro de tiempo valioso, sino también para facultar al equipo en la identificación de cada componente tanto en la estructura como en el proyecto, en caso de que surjan fallos o dificultades inesperadas. La eficiente organización de estos aspectos ha propiciado la rápida corrección o solución de cualquier problema o error en la configuración que pudiese emerger en el seno de la estructura.

Hubo bastantes retos en el uso de Mininet, pero fue una magnifica experiencia para utilizar una nueva tecnologia que se usa en el dia a dia para la creacion de redes y el testeo de las mismas, por medio de tiempo (mucho tiempo) se pudo ir solucionando problema y pues mayormente se solucionaban solos muchos sin tener alguna idea de como paso, seria bueno tener mas tutoriales sobre esta tecnologia paso a paso como seria el caso de packet tracer, dado que no hay mucha informacion concreta y facil de entender de esta tecnologia, se recomienda usar gits y tutoriales que son muy chicos para darse una idea principal de como correr Mininet y la instalacion de la misma.

***
## 7. Conclusiones

La ejecución del proyecto final ha resultado en un éxito, lo que refleja un crecimiento sustancial en nuestra experiencia. Abordamos con éxito las complejas demandas de la topología de red, al igual, que la coexistencia de redes ipv4 y ipv6. Nuestra topología de red facilitó la comunicación efectiva entre los dispositivos, tanto dentro como fuera de sus respectivas redes, lo cual fue una gran victoria para nosotros.

Resolvimos con precisión las interrogantes planteadas por el profesor en el documento y logramos cumplir de manera satisfactoria los objetivos que nuestro equipo de trabajo se había propuesto. La creación y configuración del Multilayer Switch, junto con la implementación de los protocolos OSPF, eigrp, redistrubute,tunneling, entre otros. Esto nos permitió proporcionar los diferentes servicios necesarios para la topología, lo que facilitó la simulación y el análisis detallado de los flujos de datos.

A pesar de los desafíos iniciales encontrados en la configuración, instalación y funcionamiento de Mininet, logramos superar obstáculos y cumplir con éxito los objetivos establecidos para emular una red empresarial bajo el paradigma SDN. La complejidad a la hora de la creación de una infraestructura de red simulada, especialmente al implementar restricciones específicas para garantizar la seguridad y eficiencia, requirió una cuidadosa planificación y resolución de problemas. La versatilidad de Mininet, junto con la capacidad de personalización proporcionada por el controlador POX, nos permitió diseñar y configurar una red que reflejara fielmente la topología y los requisitos establecidos para la empresa simulada.

Esta experiencia no solo demostró la eficacia de la emulación SDN en Mininet para replicar escenarios empresariales complejos, sino también resaltó la importancia de la persistencia y la resolución de problemas en el campo de las redes definidas por software. A través de la adaptabilidad y la comprensión detallada de los componentes, logramos no solo superar las dificultades iniciales, sino también implementar con éxito medidas de seguridad y conectividad específicas, demostrando así la capacidad de Mininet como herramienta valiosa para la investigación y desarrollo en el ámbito de las redes empresariales SDN.

A pesar de los desafíos y obstáculos que encontramos durante el proyecto, nuestro equipo demostró su capacidad para superarlos y proponer soluciones eficaces y ágiles. Es importante destacar que queremos expresar nuestro agradecimiento por el material didáctico y las herramientas proporcionadas durante el curso, ya que desempeñaron un papel crucial en el éxito de este proyecto. En particular, la informacion y documentaciosn que se nos brindó pór el docente. Lo que nos dios una amplia gama de herramientas, conocimientos y estrategias que resultaron fundamentales para abordar proyectos de este tipo de manera más efectiva y eficiente.

***

***
## 8. Referencias

[1] J. M. Aranda, "LA2 - Redes y Servicios IPv4_v2.0", 2023, Documento Laboratorio No. 1, Chía, Colombia.

[2] J. M. Aranda, "Lecture#2", DHCPv4, NAT, ACL . Slides, Chía, Colombia, Content Library.

[3] “Configure InterVLAN Routing on Layer 3 Switches,” Cisco, Sep. 2023. https://www.cisco.com/c/en/us/support/docs/lan-switching/inter-vlan-routing/41860-howto-L3-intervlanrouting.html (accessed Sep. 29, 2023).

[4] S. Empson, “Configuration Example: IPv6 Inter-VLAN Communication > Implementing Inter-VLAN Routing | Cisco Press,” Ciscopress.com, 2020. https://www.ciscopress.com/articles/article.asp?p=3004580&seqNum=5 (accessed Sep. 29, 2023).
‌
[5] Rodriguez, S. (2020). Protocolo de Enrutamiento OSPF Packet Tracer [YouTube Video]. In YouTube. https://www.youtube.com/watch?v=0sWL3SuF3qQ

[6] JLSOFTWARE, “Dhcp y Vlans Ipv4 en Switch multicapa | 2021 Cisco Packet Tracer,” YouTube. Feb. 25, 2021. [YouTube Video]. Available: https://www.youtube.com/watch?v=13ksikxagQw

[7]
Log Bug Cisco Packet Tracer - https://github.com/Sloac21/WIKILAB2-ADMINREDES/blob/main/crash.dmp.log.

[8]
Bilal Babayigit, B. Ulu, and M. Abubaker, “Survey Studies of Software-Defined Networking: A Systematic Review and Meta-analysis,” Engineering Journal, vol. 27, no. 10, pp. 33–66, 2023, doi: https://doi.org/10.4186/ej.2023.27.10.33.

