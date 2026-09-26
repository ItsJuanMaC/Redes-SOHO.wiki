# Lab #2 -Redes SOHO y Servicios IPv4

## Integrantes 
* Andrés Felipe Ramos
* Sara Velandia
* Juan Manuel Castro

## Objetivo
Diseñar, configurar y verificar una red SOHO en Cisco Packet Tracer utilizando los conceptos VLAN, WLAN, direccionamiento IPv4, enrutamiento dinámico y servicios de red.

## Arquitectura 
* LAN SOHO, conformada por las VLAN 35, 40, 80 y 99.
* WLAN, administrada mediante el WLC1 y el LAP1.
* Router SOHO, encargado del gateway de las VLAN y de la comunicación hacia la WAN.
* Red WAN, formada por los routers ISP BOG, ISP TX e ISP NET.
* Router Servers, encargado de conectar la WAN con la red de servidores.
* Red de servidores/DMZ `172.16.50.0/24`
* Servidor Web, `172.16.50.10`.
* Servidor DNS, `172.16.50.11`.
* WLC1, con dirección `172.16.99.2`.
* LAP1, asociado al WLC.
* Switches Cisco 2960, utilizados para la segmentación mediante VLAN y enlaces troncales.

## Flujo de comunicación

```text
Usuario
↓
Switch
↓
VLAN correspondiente
↓
Gateway / Router SOHO
↓
OSPF/EIGRP
↓
Red WAN
↓
Router Servers
↓
Switch DMZ
↓
Web Server
```

## Sustentacion Deciciones Tomadas
### ¿Por qué no conectamos todos los dispositivos a una sola red?
Porque perderíamos la segmentación lógica.
### ¿Por qué utilizamos subinterfaces en R_SOHO?
Porque tenemos un único enlace físico entre el switch y R_SOHO, pero necesitamos que el router pueda trabajar con varias VLAN.
### ¿Qué significa encapsulation dot1Q 35?
Indica que la subinterfaz utiliza IEEE 802.1Q y está asociada con la VLAN 35.
### ¿Por qué los enlaces entre switches utilizan trunk?
Porque un enlace trunk puede transportar varias VLAN simultáneamente.
### ¿Por qué usamos VLAN 99 como VLAN de administración?
Porque permite separar el tráfico de administración de los usuarios finales.
### ¿Por qué utilizamos DHCP?
Porque DHCP permite asignar automáticamente parámetros IPv4 a los clientes.
### ¿Qué problema evita DHCP?
Evita errores de configuración manual
### ¿Por qué necesitamos OSPF?
Porque tenemos varios routers interconectados
### ¿Qué diferencia existe entre una ruta conectada y una ruta OSPF?
¿Qué diferencia existe entre una ruta conectada y una ruta OSPF?
### ¿Por qué necesitamos NAT?
NAT permite traducir direcciones privadas internas a una dirección que pueda utilizarse hacia la infraestructura externa.
### ¿Qué función cumple el LAP?
Es el punto de acceso inalámbrico que proporciona conectividad Wi-Fi y trabaja bajo la administración del WLC.
### ¿Cómo se relaciona una WLAN con una VLAN?
La WLAN proporciona la red inalámbrica/SSID que utiliza el usuario.


## Documentación
1. [Introduccion](https://github.com/ItsJuanMaC/Redes-SOHO/wiki/1.Introduccion)
2. [Diseño y elementos](https://github.com/ItsJuanMaC/Redes-SOHO/wiki/2.-Dise%C3%B1o-y-elementos)
3. [Direccionamiento y Configuracion](https://github.com/ItsJuanMaC/Redes-SOHO/wiki/3.-Direccionamiento-y-configuraci%C3%B3n)
4. [Servicios Protocolos y Modelos](https://github.com/ItsJuanMaC/Redes-SOHO/wiki/4.-Servicios,-protocolos-y-modelos)
5. [Implementacion y Pruebas](https://github.com/ItsJuanMaC/Redes-SOHO/wiki/5.-Implementaci%C3%B3n-y-pruebas)
6. [Frame Realy y Diagnostico](https://github.com/ItsJuanMaC/Redes-SOHO/wiki/6.-Frame-Relay-y-diagn%C3%B3stico)
7. [Problemas y Soluciones](https://github.com/ItsJuanMaC/Redes-SOHO/wiki/7.-Problemas-y-soluciones)
8. [Actas y Trabajo en Equipo](https://github.com/ItsJuanMaC/Redes-SOHO/wiki/8.-Actas-y-trabajo-en-equipo)
9. [Uso de IA y Referencias](https://github.com/ItsJuanMaC/Redes-SOHO/wiki/9.-IA-y-referencias)
10. [Conclusiones](https://github.com/ItsJuanMaC/Redes-SOHO/wiki/10.Conclusiones)
