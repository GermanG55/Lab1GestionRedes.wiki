
# Laboratorio #1

## Metodologia montaje.
### Topología:
La topología se realizo replicando topología presentada por el profesor, en la que se pueden observar 2 LANs cada una con su propio subneteo, una DMZ, y una zona WAN a la que las 2 LANs deberían de tener acceso. atreves de  subneteo, uso de protocolos y servicios para el funcionamiento correcto de: InterVlan Routing, IntraVlan Routing, configuración de VOIP, NAT, DHCP, DNS, Servidor web, Enrutamiento de paquetes EIGRP y ACL.

![topologia](https://github.com/GermanG55/Lab1GestionRedes/assets/40509764/11577281-5c20-400c-9af7-0c4c32ea1524)
***
### Tabla de Direccionamiento:
Se realizo una Tabla de direccionamiento que incluyo:
* 6 Routers
* 8 PCs
* 6 Switches
* 1 Multilayer Switch
* 4 Impresoras
* 4 Telefonos Fijos
* 3 Servidores
Y cada uno de estos elementos se les asigno una interfaz, dirección IP, Mascara de subred y Puerta de enlace, todo esto de acuerdo de las necesidades y conveniencias, como pueden ser la asignación de IPs, Mascara de subred e incluso puerta de enlace atreves de dhcp o la asignación de ip basada en su VLan. Todo esto sirvió como guía a la hora de realizar la configuración de la topología realizada.

![image](https://github.com/GermanG55/Lab1GestionRedes/assets/40509764/98c405b5-6984-4500-afac-141a5dca9b13)
![image](https://github.com/GermanG55/Lab1GestionRedes/assets/40509764/f83f9119-63e2-4137-befc-9f7b71379ce5)
![image](https://github.com/GermanG55/Lab1GestionRedes/assets/40509764/04aabbb4-4d61-4492-91a0-c8d0a68530a0)

## Configuración y verificación funcionamiento

###configuración básica Switch

Se le añaden las VLans requeridas al Switch y en el puerto correspondiente se le asigna la VLan.

###configuración básica Router

Se le añaden las VLans requeridas al Switch y en una interfaz se le asignan encapsulación, default Gateway y a quien le solicita la IP el DHCP por cada VLan, Luego en la ACL se le asigna a donde puede ir, adonde no y una estándar que permite cualquier otro tipo de dirección comunicarse por defecto, porque sino se activa el resto de intentos de comunicación serán denegados.

###VOIP
