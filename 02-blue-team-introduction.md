# Blue Team Introduction — Roles y estructura

**Plataforma:** TryHackMe — SOC Level 1  
**Estado:** Completado ✅

## Estructura de un equipo de seguridad

La organización funciona por niveles, cada uno con responsabilidades distintas:

**Nivel directivo — CISO (Chief Information Security Officer)**  
No hace trabajo técnico. Se encarga de la estrategia, el presupuesto, la responsabilidad legal ante una brecha y la comunicación pública del incidente.

**Líderes de equipo**  
Coordinan los dos grandes frentes: Blue Team (defensa) y Red Team (ataque simulado).

**Analistas y especialistas**  
El rol depende del equipo al que pertenecen:
- Red Team → pentesters, buscan vulnerabilidades antes que los atacantes reales.
- Blue Team → analistas SOC L1 y L2, defienden y monitorean.

**CSIRT / CERT — Computer Security Incident Response Team**  
Equipo altamente especializado que entra cuando el incidente supera la capacidad del SOC. Conocen a fondo las amenazas y saben cómo contenerlas o eliminarlas. Funcionan como los bomberos del área: se activan en emergencias mayores.

## Roles identificados en el ejercicio práctico

| Escenario | Rol correcto | Por qué |
|---|---|---|
| Triage de alerta del SIEM (fuerza bruta en firewall) | Analista SOC L1 | Primera revisión y clasificación de alertas |
| Análisis profundo de malware por phishing | Analista SOC L2 | Investigación detallada tras el triage |
| Ransomware activo en oficina de Francia | Líder de CERT | Emergencia en curso que requiere respuesta inmediata |
| Auditoría PCI DSS de servidores con tarjetas | Auditor GRC | Governance, Risk and Compliance — normas y cumplimiento |
| Buscar vulnerabilidades en nueva versión web | Pentester | Red Team, identifica fallas antes que el atacante |
| SIEM caído por límite de almacenamiento | Ingeniero SOC | Mantiene la infraestructura, no analiza amenazas |
| Analizar tácticas del grupo FIN7 | Investigador de amenazas | Threat Intelligence, estudia al adversario |

## Patrón para identificar el rol correcto

- *Triage* → L1
- *Deep analysis / investigate* → L2
- Emergencia activa → CERT / CSIRT
- Herramienta rota → Ingeniero SOC
- Norma o auditoría → GRC
- Buscar fallas → Pentester
- Estudiar al atacante → Threat Intelligence

## Próximo módulo

Cyber Defence Frameworks — MITRE ATT&CK.
