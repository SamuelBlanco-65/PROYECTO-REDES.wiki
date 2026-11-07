# 2. Diseño del esquema de direccionamiento IPv4 / IPv6

> **Nota:** el equipo no tuvo acceso a un documento escrito de la "guía de diseño estructurado" de clase. Las preguntas guía de esta página siguen los pasos habituales del diseño estructurado: requerimientos, bloque base, dimensionamiento, asignación y documentación. Si la guía oficial tiene preguntas adicionales, deben agregarse aquí.

## 2.1 Preguntas guía del diseño

**1. ¿Cuál es el valor de X y qué bloques se derivan de él?**
X = 5 (número del equipo). Con él se obtienen:

| Uso | Bloque |
|---|---|
| Internet (IPv4 pública) | `86.106.(76+X).0/24` = **`86.106.81.0/24`** |
| Intranets (IPv4 privada) | **`172.16.5.0/24`** |
| Gestión (loopbacks IPv4) | `10.255.5.0/24` |
| IPv6 Bogotá | `2001:1200:EA15::/48` |
| IPv6 Madrid | `2001:1200:EB25::/48` |
| IPv6 DMZ y túnel 6in4 | `2001:1200:EC15::/48` |
| IPv6 loopbacks | `2001:1200:ED15::/48` |
| IPv6 enlace R2–MLSW | `2001:1200:ED25::/48` |

**2. ¿Qué segmentos (redes) hay que direccionar?**
- 3 VLAN de usuario/servicio en cada intranet, más una VLAN nativa sin IP.
- La DMZ.
- 7 enlaces seriales de Internet.
- El túnel GRE y el túnel 6in4.
- El enlace enrutado R2_ESP–MLSW_MAD.
- Las loopbacks de gestión.

**3. ¿Cuántos hosts necesita cada segmento?**
La topología tiene 2 PCs por VLAN de usuario y 2–3 equipos por VLAN de servidores/impresoras. El equipo dimensionó con margen de crecimiento:
- hasta **30 hosts** por VLAN de usuarios → /27;
- hasta **14** por VLAN de servidores, impresoras y gestión de switches → /28;
- **2** por enlace punto a punto → /30.

**4. ¿En qué orden se asignan las subredes (VLSM)?**
De mayor a menor tamaño, para evitar solapamientos y dejar el espacio libre contiguo al final: primero los /27, luego los /28 y por último los /30.

**5. ¿Por qué la DMZ y los túneles no usan IPv4 privada?**
El enunciado exige una DMZ **solo IPv6**. Además, la Internet es solo IPv4, así que el tráfico IPv6 entre sedes viaja encapsulado (6in4) y el IPv4 privado viaja en GRE. En ambos casos va cifrado con IPsec.

**6. ¿Qué tamaño de prefijo IPv6 se usa?**
- **/64 por segmento**, necesario para SLAAC/DHCPv6 y recomendado por RFC 4291.
- El cuarto hexteto identifica la VLAN: `:10`, `:20`, `:30`, `:40`, `:50`, `:60`. Así es fácil asociar prefijo y VLAN.
- Las loopbacks usan /128.

**7. ¿Cómo se asignan las direcciones a los hosts?**
- **Estáticas:** routers, switches (SVI de gestión), servidores e impresoras.
- **Dinámicas:** los PCs, por **DHCPv4** (DHCP_Server, con `ip helper-address`) y **DHCPv6 con estado**. El detalle está en la página 3.

## 2.2 Tabla de subneteo IPv4 privado (VLSM sobre 172.16.5.0/24)

| # | Segmento | Red / Prefijo | Máscara | Rango útil | Broadcast | Gateway | Hosts útiles |
|---|---|---|---|---|---|---|---|
| 1 | VLAN 10 GUEST_BOG | 172.16.5.0/27 | 255.255.255.224 | .1 – .30 | .31 | .1 (R1 Fa0/1.10) | 30 |
| 2 | VLAN 20 INTERNAL_BOG | 172.16.5.32/27 | 255.255.255.224 | .33 – .62 | .63 | .33 (R1 Fa0/1.20) | 30 |
| 3 | VLAN 40 GUEST_MAD | 172.16.5.64/27 | 255.255.255.224 | .65 – .94 | .95 | .65 (MLSW Vlan40) | 30 |
| 4 | VLAN 50 INTERNAL_MAD | 172.16.5.96/27 | 255.255.255.224 | .97 – .126 | .127 | .97 (MLSW Vlan50) | 30 |
| 5 | VLAN 30 SRV_PRN_BOG | 172.16.5.128/28 | 255.255.255.240 | .129 – .142 | .143 | .129 (R1 Fa0/1.30) | 14 |
| 6 | VLAN 60 SRV_PRN_MAD | 172.16.5.144/28 | 255.255.255.240 | .145 – .158 | .159 | .145 (MLSW Vlan60) | 14 |
| 7 | Tunnel0 GRE R1–R2 | 172.16.5.160/30 | 255.255.255.252 | .161 – .162 | .163 | — | 2 |
| 8 | Enlace R2_ESP–MLSW_MAD | 172.16.5.164/30 | 255.255.255.252 | .165 – .166 | .167 | — | 2 |
| — | Libre (crecimiento) | 172.16.5.168 – .255 | | | | | |

Las VLAN nativas (99 en BOG, 98 en MAD) no tienen direccionamiento.

## 2.3 Tabla de subneteo IPv4 pública (Internet, 86.106.81.0/24)

| Enlace | Red | Extremo A | Extremo B |
|---|---|---|---|
| R1_BOG – ISP_BOG | 86.106.81.0/30 | R1 S0/0/0 .2 | ISP_BOG S0/0/0 .1 (DCE) |
| ISP_BOG – ISP_NET (EIGRP) | 86.106.81.4/30 | ISP_BOG S0/0/1 .5 (DCE) | ISP_NET S0/0/0 .6 |
| ISP_BOG – ISP_FL (OSPF) | 86.106.81.8/30 | ISP_BOG S0/2/0 .9 (DCE) | ISP_FL S0/0/0 .10 |
| ISP_NET – ISP_ESP (EIGRP) | 86.106.81.12/30 | ISP_NET S0/0/1 .13 (DCE) | ISP_ESP S0/0/0 .14 |
| ISP_NET – ISP_FL (OSPF) | 86.106.81.16/30 | ISP_NET S0/2/0 .17 (DCE) | ISP_FL S0/0/1 .18 |
| ISP_FL – ISP_ESP (OSPF) | 86.106.81.20/30 | ISP_FL S0/2/0 .21 (DCE) | ISP_ESP S0/0/1 .22 |
| ISP_ESP – R2_ESP | 86.106.81.24/30 | ISP_ESP S0/2/0 .25 (DCE) | R2 S0/2/0 .26 |
| Loopbacks de los ISP (router-id) | 86.106.81.241–.244/32 | ISP_BOG .241, ISP_NET .242, ISP_FL .243, ISP_ESP .244 | |

## 2.4 Tabla de subneteo IPv6

| Segmento | Prefijo | Gateway (link-local / global) |
|---|---|---|
| VLAN 10 GUEST_BOG | 2001:1200:EA15:10::/64 | FE80::1 / 2001:1200:EA15:10::1 |
| VLAN 20 INTERNAL_BOG | 2001:1200:EA15:20::/64 | FE80::1 / 2001:1200:EA15:20::1 |
| VLAN 30 SRV_PRN_BOG | 2001:1200:EA15:30::/64 | FE80::1 / 2001:1200:EA15:30::1 |
| VLAN 40 GUEST_MAD | 2001:1200:EB25:40::/64 | FE80::3 / 2001:1200:EB25:40::1 |
| VLAN 50 INTERNAL_MAD | 2001:1200:EB25:50::/64 | FE80::3 / 2001:1200:EB25:50::1 |
| VLAN 60 SRV_PRN_MAD | 2001:1200:EB25:60::/64 | FE80::3 / 2001:1200:EB25:60::1 |
| DMZ (VLAN 70) | 2001:1200:EC15:1::/64 | FE80::1 / 2001:1200:EC15:1::1 |
| Tunnel1 6in4 R1–R2 | 2001:1200:EC15:FF::/64 | R1 ::1, R2 ::2 |
| Enlace R2_ESP–MLSW_MAD | 2001:1200:ED25:1::/64 | R2 ::1, MLSW ::2 |
| Loopbacks | 2001:1200:ED15::1/128 (R1), ::2 (R2), ::3 (MLSW) | — |

## 2.5 Tabla de direccionamiento por dispositivo

| Dispositivo | Interfaz | IPv4 / Máscara | IPv6 | Gateway | VLAN |
|---|---|---|---|---|---|
| R1_BOG | Fa0/0 (DMZ) | — | 2001:1200:EC15:1::1/64, FE80::1 | — | 70 (DMZ) |
| R1_BOG | Fa0/1.10 | 172.16.5.1 /27 | 2001:1200:EA15:10::1/64 | — | 10 |
| R1_BOG | Fa0/1.20 | 172.16.5.33 /27 | 2001:1200:EA15:20::1/64 | — | 20 |
| R1_BOG | Fa0/1.30 | 172.16.5.129 /28 | 2001:1200:EA15:30::1/64 | — | 30 |
| R1_BOG | Fa0/1.99 | — (nativa) | — | — | 99 |
| R1_BOG | S0/0/0 | 86.106.81.2 /30 | — | 86.106.81.1 (ruta por defecto) | — |
| R1_BOG | Tunnel0 (GRE) | 172.16.5.161 /30 | — | — | — |
| R1_BOG | Tunnel1 (6in4) | — | 2001:1200:EC15:FF::1/64 | — | — |
| R1_BOG | Loopback0 | 10.255.5.1 /32 | 2001:1200:ED15::1/128 | — | — |
| R2_ESP | Fa0/0 | 172.16.5.165 /30 | 2001:1200:ED25:1::1/64, FE80::2 | — | — |
| R2_ESP | S0/2/0 | 86.106.81.26 /30 | — | 86.106.81.25 (ruta por defecto) | — |
| R2_ESP | Tunnel0 (GRE) | 172.16.5.162 /30 | — | — | — |
| R2_ESP | Tunnel1 (6in4) | — | 2001:1200:EC15:FF::2/64 | — | — |
| R2_ESP | Loopback0 | 10.255.5.2 /32 | 2001:1200:ED15::2/128 | — | — |
| MLSW_MAD | G1/0/1 (enrutado) | 172.16.5.166 /30 | 2001:1200:ED25:1::2/64, FE80::3 | — | — |
| MLSW_MAD | Vlan40 | 172.16.5.65 /27 | 2001:1200:EB25:40::1/64 | — | 40 |
| MLSW_MAD | Vlan50 | 172.16.5.97 /27 | 2001:1200:EB25:50::1/64 | — | 50 |
| MLSW_MAD | Vlan60 | 172.16.5.145 /28 | 2001:1200:EB25:60::1/64 | — | 60 |
| MLSW_MAD | Loopback0 | 10.255.5.3 /32 | 2001:1200:ED15::3/128 | — | — |
| SW1_Intranet | Vlan30 | 172.16.5.135 /28 | — | 172.16.5.129 | 30 |
| SW2_Intranet | Vlan30 | 172.16.5.136 /28 | — | 172.16.5.129 | 30 |
| SW3_Intranet | Vlan30 | 172.16.5.137 /28 | — | 172.16.5.129 | 30 |
| SW4_Intranet | Vlan60 | 172.16.5.150 /28 | — | 172.16.5.145 | 60 |
| SW5_Intranet | Vlan60 | 172.16.5.151 /28 | — | 172.16.5.145 | 60 |
| Web_Server | Fa0 | — | 2001:1200:EC15:1::10/64 | FE80::1 | 70 |
| DNS_Server | Fa0 | — | 2001:1200:EC15:1::53/64 | FE80::1 | 70 |
| Tracker_Server | Fa0 | — | 2001:1200:EC15:1::30/64 | FE80::1 | 70 |
| DHCP_Server | Fa0 | 172.16.5.130 /28 | 2001:1200:EA15:30::10/64 | 172.16.5.129 / FE80::1 | 30 |
| Printer0 | Fa0 | 172.16.5.131 /28 | 2001:1200:EA15:30::31/64 | 172.16.5.129 / FE80::1 | 30 |
| Printer1 | Fa0 | 172.16.5.132 /28 | 2001:1200:EA15:30::32/64 | 172.16.5.129 / FE80::1 | 30 |
| Printer2 | Fa0 | 172.16.5.146 /28 | 2001:1200:EB25:60::46/64 | 172.16.5.145 / FE80::3 | 60 |
| Printer3 | Fa0 | 172.16.5.147 /28 | 2001:1200:EB25:60::47/64 | 172.16.5.145 / FE80::3 | 60 |
| PC1, PC3 (invitados BOG) | Fa0 | DHCPv4 (.10–.30) | DHCPv6 (2001:1200:EA15:10::/64) | .1 / FE80::1 | 10 |
| PC2, PC4 (internos BOG) | Fa0 | DHCPv4 (.42–.62) | DHCPv6 (2001:1200:EA15:20::/64) | .33 / FE80::1 | 20 |
| PC5, PC8 (invitados MAD) | Fa0 | DHCPv4 (.74–.94) | DHCPv6 (2001:1200:EB25:40::/64) | .65 / FE80::3 | 40 |
| PC6, PC7 (internos MAD) | Fa0 | DHCPv4 (.106–.126) | DHCPv6 (2001:1200:EB25:50::/64) | .97 / FE80::3 | 50 |

Los ISP solo tienen IPv4 (ver la tabla 2.3).

### Tabla de VLAN

| Sede | VLAN | Nombre | Uso | Puertos de acceso |
|---|---|---|---|---|
| BOG | 10 | GUEST_BOG | Invitados | SW2 Fa0/11 (PC1), SW3 Fa0/11 (PC3) |
| BOG | 20 | INTERNAL_BOG | Empleados | SW2 Fa0/12 (PC2), SW3 Fa0/12 (PC4) |
| BOG | 30 | SRV_PRN_BOG | Servidores, impresoras y gestión de switches | SW2 Fa0/10 (DHCP_Server), SW3 Fa0/20–21 (Printer0–1) |
| BOG | 99 | NATIVE_BOG | Nativa de los trunks (sin uso) | — |
| MAD | 40 | GUEST_MAD | Invitados | SW4 Fa0/11 (PC5), SW5 Fa0/12 (PC8) |
| MAD | 50 | INTERNAL_MAD | Empleados | SW4 Fa0/12 (PC6), SW5 Fa0/11 (PC7) |
| MAD | 60 | SRV_PRN_MAD | Impresoras y gestión de switches | SW4 Fa0/10 (Printer2), SW5 Fa0/20 (Printer3) |
| MAD | 98 | NATIVE_MAD | Nativa de los trunks (sin uso) | — |
| DMZ | 70 | DMZ | Servidores Web, DNS y Tracker | SW_DMZ Fa0/1–3 |
