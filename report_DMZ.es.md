
# Informe de configuración de DMZ con Cisco Packet Tracer


### 1. Objetivo del laboratorio

> El objetivo de este proyecto es diseñar e implementar una arquitectura de red con una zona desmilitarizada, el diseño de la misma
consta de dispositivos routers cisco. Se segmentaron las redes LAN, la DMZ y la red externa, utilizando un esquema de direccionamiento ip.
También se configuraron mecanismos de seguridad como NAT y listas de control de acceso (ACLs), con esto logramos regular el tráfico entre 
los distintos segmentos de red, de esta manera permitimos solo las comunicaciones autorizadas y se logró proteger la red interna de accesos
externos no autorizados.

**Ejemplo:**  
Configurar una DMZ segura usando un router Cisco ISR, aplicando NAT y ACLs para controlar el tráfico entre LAN, DMZ y red externa.

---

### 2. Topología implementada

> Describe la red. Puedes incluir una imagen si el software lo permite (captura de Packet Tracer).

- Cantidad de redes: se configuraron 3 redes (LAN, DMZ, y Red externa).
- Dispositivos usados: 3 SW cisco 2960, 1 router cisco 2900, 1 server-PT Web-DMZ y PCs.
- Breve descripción de la función de cada zona (LAN, DMZ, Externa).
LAN: Es la red interna de la organización donde se encunetran los equipos de los usuarios, es la zona
más protegida y se bloque su acceso desde redes externas.

DMZ:: Es nuestra zona desmilitarizada como lo indica su nombre, este segmento de red esta destinado a alojar nuestros servicios que 
deben ser accedidos desde el exterior, como es el caso de nuestro servidor web. Con esto logramos mantener aislada la red interna.

Red externa: Esta red simula internet o una red externa, desde la misma se reciben las conexiones a nuestro servidor, esta red se 
encuentra aislada de nuestra red interna.

Imagen de la topología:

![alt text](image-1.png)



### 3. Plan de direccionamiento IP

Completa la tabla con las IPs asignadas (puedes copiarla del enunciado si no cambió).

| Dispositivo             | IP               | Máscara           | Gateway           |
|-------------------------|------------------|-------------------|-------------------|
| PC_Internal             | 192.168.1.10     | 255.255.255.0     | 192.168.1.1       |
| Server_DMZ              | 192.168.2.10     | 255.255.255.0     | 192.168.2.1       |
| PC_External             | 192.168.3.10     | 255.255.255.0     | 192.168.3.1       |
| Router_FW Gi0/0 (LAN)   | 192.168.1.1      | 255.255.255.0     |                   |
| Router_FW Gi0/1 (DMZ)   | 192.168.2.1      | 255.255.255.0     |                   |
| Router_FW Gi0/2 (Ext)   | 192.168.3.1      | 255.255.255.0     |                   |


### 4. Configuración aplicada (resumen)

> Resume los comandos o pasos más relevantes que ejecutaste. Usa texto + fragmentos de código cuando sea necesario.

ROUTER: 

Router> enable
Router# configure terminal

Router_FW(config)# interface GigabitEthernet0/0
Router_FW(config-if)# ip address 192.168.1.1 255.255.255.0
Router_FW(config-if)# no shutdown
Router_FW(config-if)# exit

Router_FW(config)# interface GigabitEthernet0/1
Router_FW(config-if)# ip address 192.168.2.1 255.255.255.0
Router_FW(config-if)# no shutdown
Router_FW(config-if)# exit

Router_FW(config)# interface GigabitEthernet0/2
Router_FW(config-if)# ip address 192.168.3.1 255.255.255.0
Router_FW(config-if)# no shutdown
Router_FW(config-if)# exit

Router_FW(config)# end
Router_FW# write memory

PC_Interna::

IP Address: 192.168.1.10
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.1.1
DNS Server: 0.0.0.0

Server-PT Web_DMZ:

IP Address: 192.168.2.10
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.2.1
DNS Server: 0.0.0.0

PC_Externa:

IP Address: 192.168.3.10
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.3.1
DNS Server: 0.0.0.0

- Interfaces configuradas con `ip address`
- NAT:
```bash
ip nat inside source static 192.168.2.10 192.168.3.1
```
- ACLs:
```bash
access-list 101 permit tcp any host 192.168.3.1 eq 80
access-list 100 deny ip 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255
```



### 5. Verificaciones realizadas

> Describe las pruebas y su resultado. Incluye capturas o salidas de comandos si se puede.

- `ping` desde PC_Internal al router: ✅
- Acceso web desde PC_External: ✅
- Bloqueo de acceso desde DMZ a LAN: ✅


### 6. Conclusiones y recomendaciones

> ¿Qué aprendiste con este ejercicio? ¿Qué mejorarías?

Este laboratorio permitió comprender la implementación de una DMZ y la importancia de la segmentación de redes 
mediante NAT y ACL para proteger la red interna. Se recomienda verificar la conectividad entre los dispositivos 
antes de aplicar las reglas de seguridad y documentar la configuración para facilitar futuras modificaciones.

### 7. Capturas de evidencia

> Adjunta aquí (o en un PDF anexo) las capturas solicitadas: pings, navegador, comandos `show`, etc.
