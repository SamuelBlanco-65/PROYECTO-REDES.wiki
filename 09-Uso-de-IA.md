# 9. Uso de Inteligencia Artificial

## 9.1 Herramienta usada
- **Claude** (Anthropic), en la aplicación de escritorio de Claude, con acceso al computador del equipo y a Cisco Packet Tracer 9.0.1.
- Modelo configurado en la sesión: `claude-opus-5-5`.

## 9.2 Enlace a la conversación
*(Pegar aquí el enlace para compartir la conversación, generado desde la opción **Compartir** de Claude.)*

## 9.3 Instrucciones enviadas a la IA (transcripción exacta)

1. *"Hola, para hacer un proyecto importante de una materia, es mejor que te pase un prompt elaborado o te paso el archivo que nos madaron del proyecto y haces el prompt para que lo apliques tu mismo?"*
2. *(Adjunto: `Statement_Final_Project_RCD_262_v1.docx`)* *"Analiza todo el archivo, evalua los entregables, lo criterios de evaluacion y todo lo que pide el documento. Estamos empezando, no llevamos nada. Necesito que lo hagas todo, antes de nada, dime si tienes alguna duda antes de empezar, no asumas nada."*
3. *"El valor de X lo puedes colocar tu, el valor en ID ## lo puedes colocar tu. Nombres completos: Samuel Santiago Blanco Galeano, Lizeth Marianyi Zamora Gomez, Juan Pablo Mora Silva. 5. El archivo de rubricas no existe. 6. La guia de diseño tampoco existe. 7. Lo que se te resulte mas logico. 8. Usa el mas correcto objetivamente y mejor para trabajar. 9. Nosotros elejimos, elije el mejor. 10. Lo que se pida. 13. Github. 14. Hazlo. 15. Tambien. Ya estas en claude desktop, por lo que tienes acceso a mi computador y puedes acceder al cisco packet para hacer ejecutarlo y hacer todas las pruebas."*
4. *"Continue from where you left off."*
5. *"Lo que estabas haciendo se paro en medio ya que el plan diario llego a su limite, evalua que falta hacer"*
6. *"da igual usar opus o sonnet para todo este trabajo?"*
7. *"ok, me dijiste que llevamos el 60% del trabajo de packet tracer. Terminalo. Tienes acceso al packet tracer que ya esta abierto y a mi computadora"*
8. *"continua con lo que falta , Crea el repositorio tu."*

Además, en las preferencias personales del usuario estaban configuradas unas reglas de veracidad para Claude: declarar la incertidumbre y no inventar fuentes, funciones ni citas. También había reglas de formato para las respuestas sobre Packet Tracer.

## 9.4 Para qué se usó la IA
- Analizar el enunciado y listar los entregables.
- Proponer el diseño:
  - valor de X;
  - bloques IPv4/IPv6 y VLSM;
  - VLAN;
  - protocolos de enrutamiento;
  - túneles y VPN.
- Generar las configuraciones CLI con un script (`scripts/gen_configs.py`) y aplicarlas en Packet Tracer.
- Escribir el código Python del Employee Tracker y del bonus web.
- Ejecutar las pruebas en Packet Tracer y tomar capturas, controlando el computador del equipo.
- Redactar el borrador de esta Wiki y el guion del video.

## 9.5 Cómo se validó la información
- **Validación en el simulador:** ninguna configuración se dio por buena sin probarla.
  - Cada comando aplicado se comparó contra el `show running-config` real de cada equipo (`scripts/verify.py`).
  - Cada servicio se probó desde los hosts: navegador, `ping`, MIB Browser e *IP Configuration*.
  - Los resultados están en las páginas 3, 4 y 5. Cuando una prueba falló, se buscó la causa y se corrigió. Los casos están en [Retos](06-Retos).
- **Comandos IOS rechazados:** cuando el simulador devolvió `% Invalid input` (por ejemplo, con `snmptrap`), se cambió el comando por una alternativa válida y se volvió a probar.
- **Limitaciones declaradas:** lo que no se pudo verificar quedó escrito como limitación (el agente SNMP del 3650 y la prueba pendiente de PC5) y no se presentó como un resultado.
- **Referencias:** son estándares públicos (RFC del IETF e IEEE 802.1Q) y pueden consultarse en rfc-editor.org e ieee.org.
- **Revisión del equipo:** *(completar: qué revisó cada integrante, por ejemplo los cálculos VLSM a mano, las ACL contra el enunciado o el código del Tracker)*.
