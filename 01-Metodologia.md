# 1. Metodología

El trabajo siguió un ciclo **diseñar → montar → configurar → verificar → documentar**. Cada fase tuvo su propio criterio para darse por terminada.

## 1.1 Análisis de requerimientos
Primero se leyó el enunciado (secciones 2, 3 y 4) y se separaron los requerimientos en cuatro grupos.

**Topología:**
- Routers 2811, switches 2960 y el multicapa 3650 en Madrid.

**Direccionamiento:**
- IPv4 e IPv6 con VLSM, según el valor X = 5 del equipo.
- La DMZ es solo IPv6 y la Internet es solo IPv4.

**Servicios:**
- DHCP/DHCPv6 y DNS con el dominio `sslmjp.net`.
- Web personalizada.
- ACL de acceso web por puerto.
- Túneles con VPN IPsec.
- SNMP restringido.

**Aplicación:**
- Employee Tracker con sockets TCP, más el bonus web.

## 1.2 Diseño
- Se definieron las VLAN por función en cada intranet: invitados, internos y servidores/impresoras, más una VLAN nativa sin uso.
- Se dimensionaron las subredes con VLSM (ver [Direccionamiento](02-Direccionamiento)).
- Se decidió el enrutamiento:
  - **Internet:** EIGRP AS 55 entre ISP_BOG, ISP_NET e ISP_ESP, y OSPFv2 área 0 entre ISP_BOG, ISP_FL e ISP_ESP. ISP_BOG e ISP_ESP hacen la redistribución mutua.
  - **Clientes (R1_BOG, R2_ESP):** ruta por defecto hacia su ISP. Las intranets no se anuncian a Internet.
  - **Red corporativa:** OSPFv2 proceso 10 y OSPFv3 proceso 10 sobre los túneles. Así las dos intranets y la DMZ se aprenden mutuamente sin exponer direcciones privadas a Internet.

## 1.3 Montaje
- Se montó la topología de la Figura 1 en Packet Tracer 9.0.1.
- Se instalaron módulos **HWIC-2T** con el router apagado para tener los enlaces seriales.
- Los cables se eligieron así:
  - **Serial DCE/DTE** entre routers. El *clock rate* va solo en el lado DCE.
  - **Directo** entre equipos de capas distintas: PC–switch, switch–router y servidor–switch.
  - **Cruzado** entre switches (trunks).

## 1.4 Configuración
- La configuración CLI de los 13 equipos de red se generó con un script (`scripts/gen_configs.py`), que actuó como **fuente única de verdad** del diseño. Así se evitaron inconsistencias entre la tabla de direccionamiento y la CLI. Las configuraciones resultantes están en `configs-diseno/`.
- Los hosts se configuraron desde la interfaz gráfica: servidores, impresoras, PCs y el código Python de la pestaña *Programming*.

## 1.5 Verificación
Cada servicio se validó con comandos `show` y con pruebas desde los hosts. Las tablas de resultados están en [Configuración y verificación](03-Configuracion-y-Verificacion).

| Qué se verificó | Cómo |
|---|---|
| Configuración aplicada | `show running-config` de cada equipo, comparado automáticamente (`scripts/verify.py`) contra la configuración de diseño |
| Enrutamiento | `show ip route`, `show ip ospf neighbor`, `show ipv6 ospf neighbor`, `show ip eigrp neighbors` |
| VPN | `show crypto isakmp sa` y `show crypto ipsec sa` (contadores de paquetes cifrados) |
| Servicios | `ipconfig /all` (DHCP/DHCPv6), `ping` por nombre (DNS), navegador (HTTP/HTTPS) y MIB Browser (SNMP) |
| Flujos | Modo **Simulación** con filtros por protocolo (TCP, SNMP, ACL) para ver los encabezados capa por capa |

## 1.6 Documentación
- Se exportaron los `show running-config` a .txt.
- Se tomaron capturas de cada prueba.
- Se redactó esta Wiki.

Las herramientas de IA usadas se declaran en [Uso de IA](09-Uso-de-IA).
