# 4. Employee Tracker y análisis del flujo de datos

## 4.1 Arquitectura

```
 Beacon_Employee ──BLE──▶ PC4 Tracker App ──TCP 5000──▶ Tracker_Server ──TCP 5001──▶ PC7 Tracker Dashboard
   (IoT, BOG)             (VLAN 20 BOG)                 Tracker Relay (DMZ)           (VLAN 50 MAD)
                                ◀── ACK / DACK ──            ▲   HTTP 80
                                                             └──────────── Navegador de PC7 (bonus)
```

| Componente | Equipo | Dirección | Código |
|---|---|---|---|
| Beacon BLE simulado | Beacon_Employee (IoT) | Bluetooth | `tracker/beacon_main.py` |
| Tracker App | PC4 (interno BOG) | DHCPv6 en 2001:1200:EA15:20::/64 | `tracker/tracker_app_main.py` |
| Tracker Relay | Tracker_Server (DMZ) | 2001:1200:EC15:1::30 | `tracker/tracker_relay_main.py` |
| Tracker Dashboard | PC7 (interno MAD) | DHCPv6 en 2001:1200:EB25:50::/64 | `tracker/tracker_dashboard_main.py` |

Todo el código está escrito en Python, en la pestaña **Programming** de Packet Tracer, con los módulos `bluetooth`, `tcp`, `http` y `time`. Cada proyecto arranca solo al abrir el archivo .pkt.

## 4.2 Funcionamiento de cada componente

**Beacon:**
- Cada segundo emite `Bluetooth.broadcastBeacon(UUID, "EMP-001;x;y")`.
- La posición (X, Y) está en metros, dentro de una planta de 0–100 m.
- El recorrido es cíclico y avanza 3–6 m por segundo. Incluye una permanencia de unos 75 s en la zona restringida, para poder demostrar la alerta.

**Tracker App (PC4):**
1. Escucha el beacon con `BluetoothService` (PC4 tiene el Bluetooth encendido y el beacon está a su alcance en la vista física).
2. Por cada lectura genera un estado de actividad aleatorio entre "En reposo", "En movimiento" y "Alta actividad". Usa una cadena de Markov sencilla: casi siempre cambia de forma gradual, pero a veces salta de golpe.
3. Cada segundo envía al relay la línea `TRK|seq|EMP-001|x|y|estado|t\n`.
4. Recibe la confirmación del relay (`ACK|seq`) y la del dashboard (`DACK|seq`).
5. Si deja de recibir confirmaciones, se reconecta sola.

**Tracker Relay (Tracker_Server):**
- **TCP 5000:** recibe a las Tracker App y responde `ACK`.
- **TCP 5001:** acepta a los dashboards. Les reenvía cada `TRK`, devuelve los `DACK` a las apps y guarda las alertas (`ALR|...`) que le manda el dashboard.
- **HTTP 80 (bonus):** sirve una página que se refresca cada 2 s, con la tabla de empleados, los contadores de paquetes y las últimas alertas.

**Tracker Dashboard (PC7):**
- Muestra en tiempo real la posición, la actividad y si el empleado está o no en la zona restringida.
- Genera dos tipos de alerta:
  - **Permanencia mayor a 60 s** en la zona restringida "Sala de servidores" (X 70–100, Y 70–100).
  - **Actividad física anormal**: un cambio directo de "En reposo" a "Alta actividad".
- Las alertas se imprimen en la consola de PC7 y también se envían al relay para el tablero web.

## 4.3 Flujo bidireccional — análisis con el simulador

Para el análisis se usó el modo **Simulación** con el filtro **TCP** activado.

**1. Tracker App → Relay (sentido BOG → DMZ):**

El paquete de PC4 llega a R1_BOG por la subinterfaz Fa0/1.20 con encabezado **802.1Q (VLAN 20)**:
- origen: 2001:1200:EA15:20:…:941C (PC4);
- destino: 2001:1200:EC15:1::30 (Tracker_Server).

R1 lo enruta en IPv6 hacia Fa0/0, la interfaz de la DMZ.

![PC4 hacia el relay en R1](https://raw.githubusercontent.com/SamuelBlanco-65/Proyecto-Final-RCD-Equipo5/main/capturas/sim_trackerapp_pc4_r1_osi.jpg)

En el detalle de la PDU se ve el segmento **TCP** con **puerto destino 5000** y las banderas PSH+ACK (`0b00011000`). Es un segmento de datos dentro de una conexión ya establecida:

![TCP 5000](https://raw.githubusercontent.com/SamuelBlanco-65/Proyecto-Final-RCD-Equipo5/main/capturas/sim_trackerapp_tcp5000.jpg)

**2. Relay → Dashboard (sentido DMZ → MAD):**

R1_BOG recibe por Fa0/0 un paquete IPv6 del relay (2001:1200:EC15:1::30) dirigido a PC7 (2001:1200:EB25:50:…). Como el destino se aprendió por OSPFv3 a través de Tunnel1, R1 lo **encapsula en IPv4** (86.106.81.2 → 86.106.81.26) y lo sale por Serial0/0/0:

![6in4](https://raw.githubusercontent.com/SamuelBlanco-65/Proyecto-Final-RCD-Equipo5/main/capturas/sim_tracker_r1_6in4.jpg)

La PDU de salida tiene el protocolo IPv4 **0x32 = ESP**. Es decir, el crypto map cifra la carga útil antes de que entre a Internet:

![ESP](https://raw.githubusercontent.com/SamuelBlanco-65/Proyecto-Final-RCD-Equipo5/main/capturas/sim_tracker_r1_esp.jpg)

En R2_ESP ocurre el proceso inverso:
1. Se descifra el ESP.
2. Se desencapsula el 6in4.
3. El paquete IPv6 se reenvía al MLSW_MAD.
4. El MLSW lo entrega por la VLAN 50 (trunk con SW5) a PC7.

En la lista de eventos se ve el recorrido completo PC7 ⇄ SW5 ⇄ MLSW_MAD ⇄ R2_ESP ⇄ ISP_ESP ⇄ ISP_NET ⇄ ISP_BOG ⇄ R1_BOG ⇄ SW_DMZ ⇄ Tracker_Server:

![Lista de eventos](https://raw.githubusercontent.com/SamuelBlanco-65/Proyecto-Final-RCD-Equipo5/main/capturas/sim_tracker_eventlist.jpg)

**3. Confirmaciones (sentido inverso):**
- El relay responde `ACK|seq` a la app.
- El dashboard responde `DACK|seq` al relay, que lo reenvía a la app.

Así cada lectura del beacon recorre la cadena completa de ida y vuelta, y la app sabe que su dato llegó al dashboard. Además, cada segmento TCP lleva su propio ACK de transporte, lo que hace la comunicación bidireccional también en la capa 4.

| Tramo | Origen → destino | Puerto | Encapsulación en Internet |
|---|---|---|---|
| App → Relay | PC4 → Tracker_Server | TCP 5000 | Ninguna (BOG y DMZ están detrás del mismo R1) |
| Relay → Dashboard | Tracker_Server → PC7 | TCP 5001 | IPv6 en IPv4 (6in4) + ESP |
| Dashboard → Relay (DACK, ALR) | PC7 → Tracker_Server | TCP 5001 | 6in4 + ESP |
| Relay → App (ACK, DACK) | Tracker_Server → PC4 | TCP 5000 | Ninguna |
| Navegador → Relay (bonus) | PC7 → Tracker_Server | TCP 80 (HTTP) | 6in4 + ESP |

**Contadores observados en el tablero web:**
- Paquetes de la Tracker App: 232.
- Reenviados al Dashboard: 218.
- Confirmaciones del Dashboard: 218.

Todos los paquetes reenviados fueron confirmados. La diferencia con los recibidos corresponde a los segundos iniciales, cuando el dashboard todavía no había abierto su conexión.

## 4.4 Alertas y bonus web

El tablero web se abrió desde el **navegador de PC7** en `http://tracker.sslmjp.net`, nombre que resuelve el DNS al AAAA del Tracker_Server. Se ven:
- el empleado en tiempo real;
- la alerta de permanencia mayor a 60 s en la zona restringida;
- varias alertas de cambio de "En reposo" a "Alta actividad".

![Bonus web en PC7](https://raw.githubusercontent.com/SamuelBlanco-65/Proyecto-Final-RCD-Equipo5/main/capturas/bonus_web_pc7_alertas_completas.jpg)

Tablero visto desde el propio Tracker_Server, con la alerta de zona:

![Alerta de zona](https://raw.githubusercontent.com/SamuelBlanco-65/Proyecto-Final-RCD-Equipo5/main/capturas/tracker_web_alerta_zona60s.jpg)

## 4.5 Cómo ejecutarlo
1. Abrir `ProyectoFinal_RCD_Equipo5_final.pkt` y presionar *Fast Forward Time* 2–3 veces para que converjan OSPF, la VPN y DHCP.
2. Los cuatro programas arrancan solos. Se puede ver la salida en *PC7 > Programming*, o en *Tracker_Server > Programming*, que imprime un resumen cada 10 s.
3. En *PC7 > Desktop > Web Browser* ir a `http://tracker.sslmjp.net` y presionar **Go** para refrescar.
4. La alerta de zona aparece unos 60 s después de que el empleado entra a la zona (X e Y mayores que 70).
