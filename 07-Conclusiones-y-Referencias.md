# 7. Conclusiones, recomendaciones y referencias

## 7.1 Conclusiones
1. **VLSM aprovecha mejor el espacio de direcciones.** Al asignar las subredes de mayor a menor (/27 → /28 → /30), el bloque 172.16.5.0/24 cubrió las dos intranets, el túnel y el enlace R2–MLSW, y quedó libre el rango 172.16.5.168–255 para crecer.
2. **Separar túneles por protocolo resolvió la convivencia de IPv4 e IPv6.** Usar un túnel por protocolo (GRE para IPv4 privado, 6in4 para IPv6) y protegerlos a ambos con una sola política IPsec permitió unir dos intranets de doble pila y una DMZ solo IPv6 a través de una Internet solo IPv4. La captura con `PRO 0x32` confirma que lo que cruza los ISP va cifrado.
3. **Un proceso OSPF interno separa la red corporativa de Internet.** El proceso OSPF corporativo (v2 y v3) sobre los túneles no se mezcla con el EIGRP/OSPF de los proveedores. La redistribución entre EIGRP 55 y OSPF 1 en los ISP de borde garantiza que las IP públicas de R1 y R2 sean alcanzables entre sí.
4. **La ubicación de cada ACL depende de su objetivo.** El filtro web se ubicó cerca del destino (salida hacia la DMZ), porque una sola ACL cubre a las dos sedes. Los filtros SNMP se ubicaron cerca del origen (entrada de cada VLAN), para descartar el tráfico antes de que consuma recursos.
5. **El Employee Tracker demuestra una aplicación real sobre la red.** Sus sockets TCP recorren VLAN, enrutamiento IPv6, túneles y VPN. El esquema de confirmaciones (ACK/DACK) hace el flujo bidireccional de extremo a extremo.

## 7.2 Recomendaciones
- **Probar cada servicio antes de pasar al siguiente** y guardar versiones del archivo .pkt con frecuencia: el simulador puede cerrarse en simulaciones largas.
- **Abrir el .pkt fresco antes de la sustentación** y avanzar el tiempo con *Fast Forward*. Así convergen OSPF, DHCP y la VPN, y arranca el Tracker.
- **En una red real:**
  - Usar SNMPv3 (autenticación y cifrado) en lugar de comunidades v1/v2c.
  - Usar IKEv2 con certificados en lugar de clave precompartida.
  - Usar un servidor DHCP/DNS redundante en cada sede.

## 7.3 Referencias (formato IEEE)

[1] S. Deering and R. Hinden, "Internet Protocol, Version 6 (IPv6) Specification," IETF RFC 8200, Jul. 2017.

[2] R. Hinden and S. Deering, "IP Version 6 Addressing Architecture," IETF RFC 4291, Feb. 2006.

[3] E. Nordmark and R. Gilligan, "Basic Transition Mechanisms for IPv6 Hosts and Routers," IETF RFC 4213, Oct. 2005.

[4] D. Farinacci, T. Li, S. Hanks, D. Meyer, and P. Traina, "Generic Routing Encapsulation (GRE)," IETF RFC 2784, Mar. 2000.

[5] S. Kent and K. Seo, "Security Architecture for the Internet Protocol," IETF RFC 4301, Dec. 2005.

[6] S. Kent, "IP Encapsulating Security Payload (ESP)," IETF RFC 4303, Dec. 2005.

[7] D. Harkins and D. Carrel, "The Internet Key Exchange (IKE)," IETF RFC 2409, Nov. 1998.

[8] J. Moy, "OSPF Version 2," IETF RFC 2328, Apr. 1998.

[9] R. Coltun, D. Ferguson, J. Moy, and A. Lindem, "OSPF for IPv6," IETF RFC 5340, Jul. 2008.

[10] D. Savage, J. Ng, S. Moore, D. Slice, P. Paluch, and R. White, "Cisco's Enhanced Interior Gateway Routing Protocol (EIGRP)," IETF RFC 7868, May 2016.

[11] R. Droms, "Dynamic Host Configuration Protocol," IETF RFC 2131, Mar. 1997.

[12] T. Mrugalski *et al.*, "Dynamic Host Configuration Protocol for IPv6 (DHCPv6)," IETF RFC 8415, Nov. 2018.

[13] S. Thomson, C. Huitema, V. Ksinant, and M. Souissi, "DNS Extensions to Support IP Version 6," IETF RFC 3596, Oct. 2003.

[14] J. Case, M. Fedor, M. Schoffstall, and J. Davin, "A Simple Network Management Protocol (SNMP)," IETF RFC 1157, May 1990.

[15] K. McCloghrie and M. Rose, "Management Information Base for Network Management of TCP/IP-based internets: MIB-II," IETF RFC 1213, Mar. 1991.

[16] W. Eddy, Ed., "Transmission Control Protocol (TCP)," IETF RFC 9293, Aug. 2022.

[17] *IEEE Standard for Local and Metropolitan Area Networks—Bridges and Bridged Networks*, IEEE Std 802.1Q-2018, 2018.

[18] Cisco Systems, "Cisco Packet Tracer," Cisco Networking Academy. [Online]. Available: https://www.netacad.com/cisco-packet-tracer

[19] W. Odom, *CCNA 200-301 Official Cert Guide, Volume 1 and 2*. Indianapolis, IN, USA: Cisco Press, 2019–2020.
