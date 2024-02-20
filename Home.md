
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

### Configuración básica Switch

Se le añaden las VLans requeridas al Switch y en el puerto correspondiente se le asigna la VLan.

### Configuración básica Router

Se le añaden las VLans requeridas al Switch y en una interfaz se le asignan encapsulación, default Gateway y a quien le solicita la IP el DHCP por cada VLan, Luego en la ACL se le asigna a donde puede ir, adonde no y una estándar que permite cualquier otro tipo de dirección comunicarse por defecto, porque sino se activa el resto de intentos de comunicación serán denegados.

### VOIP
EN el Router se configura una Vlan para VoIP y se le configura el servicio telefónico fijando el máximo de de teléfonos y luego asignando un numero y finalmente asignar a cada teléfono el numero, y en cada Switch se modifica la interfaz que conecte con el teléfono a un puerto tipo Voice.
### ACL
Se crea una lista de reglas que dicen desde donde son validas las comunicaciones y hasta porque puertos es posible funcionando como un tipo de firewall básico, luego esta lista de reglas se le asigna a una interfaz en el Router y se le especifica donde se le aplica este bloqueo, INBOUND o OUTBOUND, esto decide donde se aplica el bloqueo.
![Imagen de WhatsApp 2024-02-19 a las 20 47 19_46f9599a](https://github.com/GermanG55/Lab1GestionRedes/assets/40509764/93d0a1cb-8e8b-43c2-af8b-bfee90f5b473)
## Servers
### DNS y Web Server
Una configuración de IP estática en la que el servidor DNS esta configurado para traducir al servidor web para que pueda ser accedido por Internet y todos los PCs conocen la ubicación de este servidor DNS gracias al servidor DHCP, y el servidor web posee una pagina básica que posee un link que muestra una imagen.

### DHCP Server y Printers
Tiene una pool de IPs por VLan que asignan automáticamente una dirección IP, una mascara de red y una puerta de Enlace a los dispositivos que lo soliciten, además el VoIP tiene configurado extra el TFTP, además las impresores no tienen asignaciones de IP dinámica debido a que si se llegan a desconectar puede que una persona intente imprimir algo desde su impresora mas cercana pero debido a la asignación automática puede que use una impresora lejana o no llame ninguna impresora.
