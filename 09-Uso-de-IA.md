# 9. Uso de Inteligencia Artificial

## 9.1 Herramienta usada
- **Gemini** (Google), en la aplicación web, con acceso a vistas del computador y a Cisco Packet Tracer
- Modelo configurado en la sesión: `Gemini Flash-Lite`.
- **Claude** (Anthropic), en la aplicación web, para organizar mejor el repositorio y confirmar entregables
- Modelo configurado en la sesión: `Sonnet 5.5`.

## 9.2 Enlace a la conversación
https://share.gemini.google/lSevFgBdrmRw
https://claude.ai/share/9264d704-9d0c-40ef-a297-868304e4be52

Además, en las preferencias personales del usuario estaban configuradas unas reglas de veracidad para Gemini: declarar la incertidumbre y no inventar fuentes, funciones ni citas. También había reglas de formato para las respuestas sobre Packet Tracer.

## 9.4 Para qué se usó la IA
- Analizar el enunciado y listar los entregables.
- Proponer el diseño:
  - valor de X;
  - bloques IPv4/IPv6 y VLSM;
  - VLAN;
  - protocolos de enrutamiento;
  - túneles y VPN.
- Generar las configuraciones CLI con un script (`scripts/gen_configs.py`) 
- Escribir el código Python del Employee Tracker y del bonus web.
- Redactar el borrador de esta Wiki y el guion del video.

## 9.5 Cómo se validó la información
- **Validación en el simulador:** ninguna configuración se dio por buena sin probarla.
  - Cada servicio se probó desde los hosts: navegador, `ping`, MIB Browser e *IP Configuration*.
  - Los resultados están en las páginas 3, 4 y 5. Cuando una prueba falló, se buscó la causa y se corrigió. Los casos están en [Retos](06-Retos).
- **Comandos IOS rechazados:** cuando el simulador devolvió `% Invalid input` (por ejemplo, con `snmptrap`), se cambió el comando por una alternativa válida y se volvió a probar.
- **Limitaciones declaradas:** lo que no se pudo verificar quedó escrito como limitación (el agente SNMP del 3650) y no se presentó como un resultado.
- **Referencias:** son estándares públicos (RFC del IETF e IEEE 802.1Q) y pueden consultarse en rfc-editor.org e ieee.org.

 Aclaraciones

Se utilizó Claude (Anthropic, modelo Claude Sonnet 5.5) como herramienta de apoyo para organizar el repositorio en GitHub y asegurar que todo el contenido del proyecto quedara subido correctamente. En concreto, se usó para descomprimir los archivos del proyecto, crear el commit inicial con los tres integrantes como autores y coautores, y orientar la migración de la wiki. Ya que, se había creado un repositorio anterior, sin embargo, se tuvieron conflictos con muchos archivos y dificultad de trazabilidad, por lo que se decidió crear un nuevo repositorio migrando todo lo que ya se había hecho.