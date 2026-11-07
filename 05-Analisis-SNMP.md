# 5. Análisis del flujo SNMP (get / set)

## 5.1 Elementos
- **Gestores (NMS):** los PCs internos, PC2 (Bogotá) y PC7 (Madrid), con la herramienta *Desktop > MIB Browser*.
- **Agentes:** R1_BOG (Bogotá) y R2_ESP (Madrid).
- **Versión:** SNMPv1. Comunidades `RCD_RO` (get) y `RCD_RW` (set).
- **Variables MIB elegidas** (grupo *system* de MIB-II):

| Variable | OID | Acceso | Operación |
|---|---|---|---|
| `sysName` | `.1.3.6.1.2.1.1.5.0` | lectura | get |
| `sysLocation` | `.1.3.6.1.2.1.1.6.0` | lectura/escritura | set |

## 5.2 Get — PC2 → R1_BOG (modo Simulación, filtros SNMP + ACL)

**Petición: GetRequest.** PC2 (172.16.5.43, VLAN 20) envía un datagrama **UDP 161 → 161** a 172.16.5.33, la subinterfaz Fa0/1.20 de R1. La PDU lleva:
- `Version: 1`;
- `Community: RCD_RO`;
- el *Request Identifier*;
- el *varbind* con el OID de `sysName`.

En R1, la ACL `SNMP-INT-BOG` (entrada en Fa0/1.20) **permite** el paquete porque el destino está dentro de la intranet propia (`permit udp any 172.16.5.0 0.0.0.63 eq snmp`). R1 lo desencapsula hasta la capa 7, sin capas de salida porque el agente es el propio router:

![GetRequest en R1](https://raw.githubusercontent.com/SamuelBlanco-65/Proyecto-Final-RCD-Equipo5/main/capturas/sim_snmp_get_request_r1_osi.jpg)
![PDU GetRequest](https://raw.githubusercontent.com/SamuelBlanco-65/Proyecto-Final-RCD-Equipo5/main/capturas/sim_snmp_get_request_pdu.jpg)

**Respuesta: GetResponse.** El agente responde con UDP 161 a PC2. La longitud UDP crece de 0x26 a **0x2c** bytes porque ahora el varbind lleva el valor `R1_BOG`. En SW2 el frame pasa de **802.1Q (VLAN 20)** en el trunk a **Ethernet sin etiqueta** en Fa0/12, el puerto de acceso de PC2:

![GetResponse en SW2](https://raw.githubusercontent.com/SamuelBlanco-65/Proyecto-Final-RCD-Equipo5/main/capturas/sim_snmp_get_response_sw2.jpg)
![PDU GetResponse](https://raw.githubusercontent.com/SamuelBlanco-65/Proyecto-Final-RCD-Equipo5/main/capturas/sim_snmp_get_response_pdu.jpg)

Lista de eventos del intercambio:

![Eventos SNMP](https://raw.githubusercontent.com/SamuelBlanco-65/Proyecto-Final-RCD-Equipo5/main/capturas/sim_snmp_eventlist.jpg)

Resultado en el MIB Browser:

![Get PC2](https://raw.githubusercontent.com/SamuelBlanco-65/Proyecto-Final-RCD-Equipo5/main/capturas/snmp_get_pc2_r1.jpg)

## 5.3 Set — PC2 → R1_BOG
El flujo es igual al del get, pero con dos diferencias:
- la PDU es **SetRequest**;
- la comunidad es **`RCD_RW`** y lleva el nuevo valor (`OctetString "Bogota-COL"`).

R1 aplica el cambio en `sysLocation` y devuelve un **GetResponse** con el valor escrito y *error-status = 0* (noError). Por eso el MIB Browser muestra el nuevo valor:

![Set PC2](https://raw.githubusercontent.com/SamuelBlanco-65/Proyecto-Final-RCD-Equipo5/main/capturas/snmp_set_pc2_r1.jpg)

## 5.4 Intranet Madrid — PC7 → R2_ESP

| Operación | Resultado |
|---|---|
| Get `sysName` | `R2_ESP` |
| Set `sysLocation` | `Madrid-ESP` |

La petición sale de PC7 (VLAN 50) y pasa por SW5, el MLSW_MAD (la ACL `SNMP-INT-MAD` la permite) y el enlace enrutado hasta R2. **No cruza Internet.**

![Get PC7](https://raw.githubusercontent.com/SamuelBlanco-65/Proyecto-Final-RCD-Equipo5/main/capturas/snmp_get_pc7_r2.jpg)
![Set PC7](https://raw.githubusercontent.com/SamuelBlanco-65/Proyecto-Final-RCD-Equipo5/main/capturas/snmp_set_pc7_r2.jpg)

## 5.5 Tráfico SNMP denegado

| Intento | Dónde se descarta | Evidencia |
|---|---|---|
| PC1 (invitado, VLAN 10) → R1 | R1 Fa0/1.10, ACL `SNMP-BLOCK` (`deny udp any any eq snmp`) | *timed out*; contador `1 match` |
| PC7 (MAD) → R1 (otra intranet) | MLSW Vlan50, ACL `SNMP-INT-MAD` (`deny udp any any eq snmp`): el destino 172.16.5.33 no es de Madrid | *timed out* |

![Invitado bloqueado](https://raw.githubusercontent.com/SamuelBlanco-65/Proyecto-Final-RCD-Equipo5/main/capturas/snmp_pc1_invitado_bloqueado.jpg)
![PC7 a R1 bloqueado](https://raw.githubusercontent.com/SamuelBlanco-65/Proyecto-Final-RCD-Equipo5/main/capturas/snmp_pc7_a_r1_bloqueado.jpg)
![Contadores ACL](https://raw.githubusercontent.com/SamuelBlanco-65/Proyecto-Final-RCD-Equipo5/main/capturas/snmp_acl_contadores_r1.jpg)

**Conclusión:** el flujo SNMP es de tipo petición/respuesta sobre UDP. El gestor usa un puerto efímero (Packet Tracer usa el 161), el agente escucha en el 161 y las *traps* irían al 162. Ninguna operación tiene confirmación de transporte, por eso el gestor depende de su temporizador: una petición filtrada por la ACL se ve como *request timed out* y no como un rechazo explícito.
