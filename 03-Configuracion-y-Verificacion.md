# 3. Montaje, configuración y verificación

Esta página responde las preguntas guía (*Hints*) de cada punto del Procedimiento y resume cómo se verificó cada uno. Las configuraciones completas están en `running-config/`.

---

## Punto 1 — Esquema de direccionamiento
Desarrollado en [Direccionamiento](02-Direccionamiento).

## Punto 2 — Montaje de la topología y configuración básica

**Equipos usados:**

| Rol | Modelo |
|---|---|
| Routers | Cisco 2811 (R1_BOG, R2_ESP e ISP) |
| Switches de acceso | Cisco 2960 |
| Switch multicapa de Madrid | Cisco 3650-24PS |

Los routers llevan módulos **HWIC-2T**, instalados con el equipo apagado.

**Configuración básica aplicada a todos los equipos:**
- `hostname`, `no ip domain-lookup`, `ip domain-name sslmjp.net`.
- `enable secret`, `service password-encryption`, `banner motd`.
- Contraseña de consola y VTY. R1, R2 y MLSW usan además **SSH v2** con usuario local.

**Configuración del switch multicapa (MLSW_MAD):**
1. `ip routing` y `ipv6 unicast-routing` para que el switch enrute.
2. SVI `interface VlanX` como gateway de cada VLAN, con su `ip helper-address`.
3. `no switchport` en G1/0/1 para convertirlo en un puerto enrutado hacia R2_ESP.
4. Trunks 802.1Q hacia SW4 y SW5, con VLAN nativa 98 y VLAN permitidas 40, 50, 60 y 98.

```
MLSW_MAD# show ip interface brief | include Vlan|Gig
MLSW_MAD# show ip route
```

**Cables:**

| Conexión | Cable |
|---|---|
| Router–router | Serial DCE/DTE; el `clock rate 2000000` va en el lado DCE |
| PC/servidor–switch y switch–router | Directo |
| Switch–switch | Cruzado (trunk) |

## Punto 3 — Servicios de asignación de direcciones

**¿Qué métodos de asignación se configuran?**

| Tipo de equipo | Método |
|---|---|
| Infraestructura y servidores | Estática |
| PCs, en IPv4 | **DHCPv4** centralizado en **DHCP_Server** (172.16.5.130, VLAN 30 de Bogotá), con un pool por VLAN de usuarios |
| PCs, en IPv6 | **DHCPv6 con estado** en R1_BOG y MLSW_MAD |

Detalles:
- **DHCPv4:** los gateways reenvían las solicitudes con `ip helper-address 172.16.5.130`. Los clientes de Madrid llegan al servidor a través del túnel GRE + IPsec.
- **DHCPv6:**
  - Las interfaces de las VLAN de usuario tienen `ipv6 nd managed-config-flag` (bandera M) y `other-config-flag` (bandera O). Así el PC obtiene la dirección y el DNS por DHCPv6 y el gateway por RA.
  - En las VLAN de servidores e impresoras solo se activa la bandera O, porque esos equipos son estáticos.

**¿En qué equipos?**
- Pools DHCPv4: `serverPool` (VLAN 10), `BOG_INTERNAL_20`, `MAD_GUEST_40` y `MAD_INTERNAL_50` en DHCP_Server.
- Pools DHCPv6: `DHCPV6-BOG-*` en R1_BOG y `DHCPV6-MAD-*` en MLSW_MAD.

**Verificación:**
- En cada PC, *Desktop > IP Configuration*: elegir DHCP y DHCPv6 y confirmar la IPv4, la IPv6 global, el gateway y el DNS.
- `show ipv6 dhcp binding` en R1_BOG y MLSW_MAD.

## Punto 4 — Filtros de acceso web, página personalizada y DNS

**¿Qué servicio se configura?**
Listas de control de acceso (**ACL**). Como el Web_Server está en una DMZ solo IPv6, el filtro es una **ACL IPv6 extendida** (`WEB-POLICY`). Se aplica en **R1_BOG Fa0/0 en dirección `out`**, la interfaz que da a la DMZ. Todo el tráfico hacia el servidor web, de Bogotá y de Madrid (que llega por el túnel 6in4), pasa por esa interfaz. Ahí la ACL queda lo más cerca posible del destino y cubre a ambas intranets con una sola lista.

```
ipv6 access-list WEB-POLICY
 permit tcp 2001:1200:EA15:10::/64 host 2001:1200:EC15:1::10 eq www   ! Invitados BOG: solo HTTP
 deny   tcp 2001:1200:EA15:10::/64 host 2001:1200:EC15:1::10 eq 443
 permit tcp 2001:1200:EA15:20::/64 host 2001:1200:EC15:1::10 eq 443   ! Internos BOG: solo HTTPS
 deny   tcp 2001:1200:EA15:20::/64 host 2001:1200:EC15:1::10 eq www
 permit tcp 2001:1200:EB25:40::/64 host 2001:1200:EC15:1::10 eq www   ! Invitados MAD: solo HTTP
 deny   tcp 2001:1200:EB25:40::/64 host 2001:1200:EC15:1::10 eq 443
 permit tcp 2001:1200:EB25:50::/64 host 2001:1200:EC15:1::10 eq 443   ! Internos MAD: solo HTTPS
 deny   tcp 2001:1200:EB25:50::/64 host 2001:1200:EC15:1::10 eq www
 permit ipv6 any any
interface FastEthernet0/0
 ipv6 traffic-filter WEB-POLICY out
```

**Página web y dominio:**
- **Página web:** el Web_Server (HTTP y HTTPS activos) sirve una página `index.html` personalizada, "SSLMJP Corp.", que muestra los integrantes del equipo (archivo `web/index.html`).
- **Dominio:** **`sslmjp.net`**, formado con las iniciales de **S**amuel **S**antiago, **L**izeth **M**arianyi y **J**uan **P**ablo.
- **Registros AAAA en DNS_Server:**

| Nombre | Dirección IPv6 |
|---|---|
| `www.sslmjp.net` y `sslmjp.net` | 2001:1200:EC15:1::10 |
| `tracker.sslmjp.net` | 2001:1200:EC15:1::30 |
| `dns.sslmjp.net` | 2001:1200:EC15:1::53 |

- **DNS secundario:** DHCP_Server también tiene el servicio DNS, con los mismos registros. Se hizo así porque en Packet Tracer los PCs de doble pila con DNS IPv4 vacío no resuelven nombres (ver [Retos](06-Retos)).

**Resultados de las pruebas:**

| Origen | URL | Esperado | Resultado |
|---|---|---|---|
| PC1 (invitado BOG) | `http://www.sslmjp.net` | Carga | ✅ Carga |
| PC1 (invitado BOG) | `https://www.sslmjp.net` | Bloqueado | ✅ Request Timeout |
| PC2 (interno BOG) | `https://www.sslmjp.net` | Carga | ✅ Carga |
| PC2 (interno BOG) | `http://www.sslmjp.net` | Bloqueado | ✅ Request Timeout |
| PC7 (interno MAD) | `https://[2001:1200:EC15:1::10]` | Carga | ✅ Carga |
| PC7 (interno MAD) | `ping www.sslmjp.net` | Resuelve | ✅ Responde |
 | PC5 (invitado MAD) | `http://www.sslmjp.net` | Carga | ✅ Carga |
   | PC5 (invitado MAD) | `https://www.sslmjp.net` | Bloqueado | ✅ Request Timeout |

   ![PC5 invitado Madrid - HTTP carga](https://raw.githubusercontent.com/SamuelBlanco-65/Proyecto-Final-RCD-Equipo5/main/capturas/web_pc5_http_ok.jpg)

   ![PC5 invitado Madrid - HTTPS bloqueado](https://raw.githubusercontent.com/SamuelBlanco-65/Proyecto-Final-RCD-Equipo5/main/capturas/web_pc5_https_bloqueado.jpg)
```
R1_BOG# show ipv6 access-list WEB-POLICY
```
El comando muestra los contadores de coincidencias de cada regla.

## Punto 5 — Comunicación intra e inter-VLAN y enrutamiento

**Comunicación entre VLAN:**
- **Trunks IEEE 802.1Q** entre switches y hacia los gateways, con VLAN nativa sin uso (99 y 98), `switchport nonegotiate` y lista explícita de VLAN permitidas.
- **Bogotá:** *router-on-a-stick* en R1_BOG, con las subinterfaces Fa0/1.10, .20 y .30 (`encapsulation dot1Q`) y la .99 como nativa.
- **Madrid:** enrutamiento con las SVI del switch multicapa 3650.
- **Spanning tree:** Rapid PVST+ con SW1 y MLSW como raíz, y PortFast + BPDU Guard en los puertos de acceso.

**¿Dónde va cada protocolo de enrutamiento?**

| Dominio | Protocolo | Equipos / interfaces |
|---|---|---|
| Internet (IPv4) | **EIGRP AS 55** | ISP_BOG–ISP_NET–ISP_ESP |
| Internet (IPv4) | **OSPFv2 proceso 1, área 0** | ISP_BOG–ISP_FL–ISP_ESP (triángulo inferior) e ISP_NET–ISP_FL |
| Redistribución | `redistribute eigrp 55 subnets` / `redistribute ospf 1 metric 1544 2000 255 1 1500` | ISP_BOG e ISP_ESP (ASBR) |
| Acceso de los clientes | Ruta estática por defecto | R1_BOG → 86.106.81.1, R2_ESP → 86.106.81.25 |
| Red corporativa IPv4 | **OSPFv2 proceso 10** | R1_BOG, R2_ESP y MLSW_MAD, sobre Tunnel0 y el enlace R2–MLSW |
| Red corporativa IPv6 | **OSPFv3 proceso 10** | R1_BOG, R2_ESP y MLSW_MAD, sobre Tunnel1 (6in4) |

Las interfaces hacia los hosts son `passive-interface`. RIP no se usó en ninguna parte, como pide el enunciado.

**Verificación:**

```
ISP_BOG# show ip eigrp neighbors
ISP_BOG# show ip ospf neighbor
ISP_BOG# show ip route
R1_BOG#  show ip ospf neighbor
R1_BOG#  show ipv6 ospf neighbor
R1_BOG#  show ipv6 route
```

Resultados obtenidos:
- **Internet:** las adyacencias EIGRP y OSPF quedaron establecidas.
  - **ISP_FL** solo corre OSPF, y aun así aprende las redes que existen únicamente en el dominio EIGRP (86.106.81.0/30, .4/30, .12/30 y .24/30) como **`O E2`**. Las recibe por dos caminos de igual costo: ISP_BOG (.9) e ISP_ESP (.22), los dos puntos de redistribución. Esto confirma que la redistribución EIGRP → OSPF funciona.

    ![show ip route ISP_FL](https://raw.githubusercontent.com/SamuelBlanco-65/Proyecto-Final-RCD-Equipo5/main/capturas/route_isp_fl_redistribucion.jpg)
  - **ISP_NET** participa en ambos dominios: aprende por EIGRP (`D`) los enlaces de los clientes R1 y R2 y por OSPF (`O`) los del triángulo inferior.

    ![show ip route ISP_NET](https://raw.githubusercontent.com/SamuelBlanco-65/Proyecto-Final-RCD-Equipo5/main/capturas/route_isp_net.jpg)
- **Red corporativa:** R1_BOG ve a R2_ESP (router-id 2.2.2.2) en estado **FULL** por Tunnel0 (OSPFv2) y por Tunnel1 (OSPFv3). En la consola aparecen los mensajes `%OSPF-5-ADJCHG ... on Tunnel0 from LOADING to FULL` y `%OSPFv3-5-ADJCHG ... on Tunnel1 ... FULL`.

## Punto 6 — Migración IPv6 sobre Internet IPv4 y VPN IPsec

**¿Qué servicio de migración se usa?**
**Túnel manual IPv6-sobre-IPv4 (6in4, `tunnel mode ipv6ip`)** entre R1_BOG y R2_ESP. Es la interfaz Tunnel1, con prefijo 2001:1200:EC15:FF::/64. Con él los hosts de Madrid llegan a la DMZ solo IPv6 cruzando una Internet que solo enruta IPv4.

Además, un túnel **GRE IPv4** (Tunnel0, 172.16.5.160/30) transporta el tráfico IPv4 privado entre intranets, por ejemplo DHCP relay y SNMP. Se usan dos túneles porque Packet Tracer no reenvía IPv6 dentro de GRE (ver [Retos](06-Retos)).

**¿Qué servicio da la comunicación segura?**
Una **VPN IPsec sitio a sitio** entre las IP públicas 86.106.81.2 (R1) y 86.106.81.26 (R2):

```
crypto isakmp policy 10
 encryption aes 256
 hash sha
 authentication pre-share
 group 5
crypto isakmp key ******** address 86.106.81.26
crypto ipsec transform-set TS-RCD esp-aes 256 esp-sha-hmac
access-list 110 permit ip host 86.106.81.2 host 86.106.81.26
crypto map VPN-RCD 10 ipsec-isakmp
 set peer 86.106.81.26
 set transform-set TS-RCD
 match address 110
interface Serial0/0/0
 crypto map VPN-RCD
```

**¿Dónde se configura?**
Solo en los routers de borde, R1_BOG y R2_ESP: el crypto map va en la interfaz WAN. La ACL 110 selecciona el tráfico **entre los extremos de los túneles**, así que todo lo que viaja por GRE y por 6in4 se cifra con ESP. Los ISP solo ven paquetes IPv4 con protocolo 50 (ESP).

**Evidencias:**

`show crypto ipsec sa` en R1_BOG muestra el SA activo con `#pkts encaps: 4703, #pkts encrypt: 4703, #pkts decaps: 3821, #pkts decrypt: 3821`:

![IPsec SA en R1](https://raw.githubusercontent.com/SamuelBlanco-65/Proyecto-Final-RCD-Equipo5/main/capturas/ipsec_sa_r1.jpg)

Modo Simulación, en R1_BOG: entra un paquete **IPv6** (Tracker_Server → PC7) y sale un paquete **IPv4** 86.106.81.2 → 86.106.81.26, es decir, la encapsulación 6in4:

![6in4 en R1](https://raw.githubusercontent.com/SamuelBlanco-65/Proyecto-Final-RCD-Equipo5/main/capturas/sim_tracker_r1_6in4.jpg)

Detalle de la PDU de salida: el campo `PRO: 0x32` (50 = **ESP**) confirma que el paquete sale cifrado por IPsec:

![ESP en R1](https://raw.githubusercontent.com/SamuelBlanco-65/Proyecto-Final-RCD-Equipo5/main/capturas/sim_tracker_r1_esp.jpg)

## Punto 7 — Gestión con SNMP

**¿Qué se configuró?**
- **Agentes SNMP:** comunidades `RCD_RO` (solo lectura, *get*) y `RCD_RW` (lectura/escritura, *set*) en R1_BOG, R2_ESP, MLSW_MAD y los switches 2960 (en su SVI de gestión).
- **Bloqueo de las demás VLAN:** **ACL IPv4 extendidas aplicadas `in` en los gateways de cada VLAN**:

| ACL | Dónde se aplica | Qué hace |
|---|---|---|
| `SNMP-BLOCK` | VLAN de invitados y de servidores/impresoras (R1 Fa0/1.10 y .30, MLSW Vlan40 y Vlan60) | Niega UDP 161/162 y permite el resto |
| `SNMP-INT-BOG` | R1 Fa0/1.20 | Solo permite SNMP hacia los equipos de la intranet Bogotá: 172.16.5.0/26, 172.16.5.128/28 y la loopback 10.255.5.1. Niega SNMP hacia cualquier otro destino, incluida la intranet Madrid |
| `SNMP-INT-MAD` | MLSW Vlan50 | Igual que la anterior, pero para Madrid: 172.16.5.64/26, 172.16.5.144/28, 172.16.5.164/30 y las loopbacks de R2 y MLSW |

Así, solo los PCs internos gestionan **su propia** intranet.

**Resultados:**

| Prueba (MIB Browser) | Esperado | Resultado |
|---|---|---|
| PC2 (interno BOG) → R1_BOG `get sysName` | Respuesta | ✅ `R1_BOG` |
| PC2 → R1_BOG `set sysLocation = Bogota-COL` | Aceptado | ✅ |
| PC7 (interno MAD) → R2_ESP `get sysName` | Respuesta | ✅ `R2_ESP` |
| PC7 → R2_ESP `set sysLocation = Madrid-ESP` | Aceptado | ✅ |
| PC1 (invitado BOG) → R1_BOG `get` | Bloqueado | ✅ *SNMP request timed out* |
| PC7 (MAD) → R1_BOG (otra intranet) `get` | Bloqueado | ✅ *SNMP request timed out* |

```
R1_BOG# show access-lists SNMP-BLOCK
    deny udp any any eq snmp (1 match(es))     <- intento de PC1
R1_BOG# show access-lists SNMP-INT-BOG
    permit udp any 172.16.5.0 0.0.0.63 eq snmp (2 match(es))   <- get + set de PC2
```

> **Limitación observada:** el MLSW_MAD (3650) no respondió peticiones SNMP en Packet Tracer 9.0.1, ni siquiera con la ACL quitada temporalmente. No se pudo determinar si es una limitación del agente SNMP de ese modelo en el simulador. Por eso la gestión de la intranet Madrid se demostró sobre R2_ESP, que también pertenece a esa intranet.

El análisis del flujo de mensajes está en [Análisis SNMP](05-Analisis-SNMP).

## Punto 8 — Servicios adicionales

| Servicio | Justificación |
|---|---|
| **DNS secundario en DHCP_Server (IPv4)** | Los PCs de doble pila de Packet Tracer necesitan un DNS IPv4 válido para resolver nombres. El servidor responde los mismos registros AAAA de la DMZ. |
| **DHCP relay (`ip helper-address`)** | Centraliza DHCPv4 en un solo servidor para ambas sedes. |
| **Túnel GRE adicional** | Lleva el tráfico IPv4 privado entre intranets (DHCP relay y gestión), porque la Internet no enruta direcciones privadas. |
| **OSPFv2/OSPFv3 corporativo** | Enrutamiento dinámico entre las sedes y la DMZ sin publicar las redes internas en Internet. |
| **SSH v2** en R1, R2 y MLSW | Gestión remota cifrada (Telnet no se habilitó en esos equipos). |
| **Rapid PVST+, PortFast y BPDU Guard** | Convergencia rápida de capa 2 y protección contra bucles en los puertos de acceso. |
| **Loopbacks de gestión** | Router-id estable y dirección de gestión SNMP que no depende de una interfaz física. |

## Punto 9 — Employee Tracker
Ver [Employee Tracker](04-Employee-Tracker).

## Punto 10 — Exportación de configuraciones
- El `show running-config` de los 13 equipos de red (ISP_BOG, ISP_NET, ISP_FL, ISP_ESP, R1_BOG, R2_ESP, MLSW_MAD, SW1–SW5 y SW_DMZ) está en la carpeta `running-config/`, en formato .txt.
- Las configuraciones de diseño que se pegaron por CLI están en `configs-diseno/`.
