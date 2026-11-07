# Proyecto Final RCD 2026-2 — Diseño e Implementación de una Red Empresarial

**Asignatura:** Redes y Comunicación de Datos (RCD) — periodo 2026-2
**Equipo 5** (X = 5) · Dominio corporativo: **`sslmjp.net`**

| Integrante | Iniciales usadas en el dominio |
|---|---|
| Samuel Santiago Blanco Galeano | S, S |
| Lizeth Marianyi Zamora Gomez | L, M |
| Juan Pablo Mora Silva | J, P |

## Resumen

La red corporativa tiene cuatro zonas, simuladas en Cisco Packet Tracer 9.0.1:

| Zona | Tecnología | Equipos principales |
|---|---|---|
| Intranet Bogotá (BOG) | Doble pila IPv4/IPv6, VLAN 10/20/30, router-on-a-stick | R1_BOG (2811), SW1–SW3 (2960), DHCP_Server, PC1–PC4, Printer0–1 |
| DMZ | **Solo IPv6** | SW_DMZ (2960), Web_Server, DNS_Server, Tracker_Server |
| Internet | **Solo IPv4**, EIGRP AS 55 + OSPFv2 área 0 con redistribución | ISP_BOG, ISP_NET, ISP_FL, ISP_ESP (2811) |
| Intranet Madrid (MAD) | Doble pila, VLAN 40/50/60, switch multicapa | R2_ESP (2811), MLSW_MAD (3650), SW4–SW5 (2960), PC5–PC8, Printer2–3 |

Las dos intranets se unen por Internet con dos túneles: **GRE** para IPv4 y **6in4 (IPv6-in-IPv4)** para IPv6. Ambos van protegidos por una **VPN IPsec** (IKE fase 1 AES-256/SHA/DH5, ESP AES-256 + SHA-HMAC).

Sobre esta red funciona la solución **Employee Tracker**, que intercambia datos por sockets TCP:
- un beacon BLE envía la posición del empleado a la **Tracker App** de PC4 (BOG);
- la Tracker App reenvía los datos al **Tracker Relay** (Tracker_Server, DMZ);
- el relay los entrega al **Tracker Dashboard** de PC7 (MAD).

Como bonus, el mismo tablero puede consultarse desde el navegador de PC7 en `http://tracker.sslmjp.net`.

## Contenido de la Wiki

1. [Metodología](01-Metodologia)
2. [Diseño del direccionamiento IPv4/IPv6 (preguntas guía y tablas)](02-Direccionamiento)
3. [Montaje, configuración y verificación (respuestas del Procedimiento)](03-Configuracion-y-Verificacion)
4. [Employee Tracker y análisis del flujo de datos](04-Employee-Tracker)
5. [Análisis del flujo SNMP (get / set)](05-Analisis-SNMP)
6. [Retos y cómo se resolvieron](06-Retos)
7. [Conclusiones, recomendaciones y referencias (IEEE)](07-Conclusiones-y-Referencias)
8. [Roles y contribuciones del equipo](08-Roles)
9. [Uso de Inteligencia Artificial](09-Uso-de-IA)

## Archivos del repositorio

| Carpeta | Contenido |
|---|---|
| `packet-tracer/` | `ProyectoFinal_RCD_Equipo5_final.pkt` (topología final) |
| `running-config/` | `show running-config` exportado de los 13 routers y switches (.txt) |
| `configs-diseno/` | Scripts de configuración CLI que se aplicaron a cada equipo |
| `tracker/` | Código Python de Beacon, Tracker App, Tracker Relay y Tracker Dashboard |
| `web/` | Página web personalizada del Web_Server |
| `capturas/` | Evidencias (modo Realtime y modo Simulación) |
| `scripts/` | Scripts auxiliares de generación y verificación de configuraciones |

> Las contraseñas que aparecen en los archivos (`RcdClass2026`, `RcdLine2026`, comunidades `RCD_RO`/`RCD_RW` y la clave de la VPN) son solo de laboratorio.
