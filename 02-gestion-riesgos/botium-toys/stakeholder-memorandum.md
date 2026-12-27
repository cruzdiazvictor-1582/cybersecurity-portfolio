# Stakeholder memorandum / Memorando para partes interesadas

## Executive memorandum (English)

**To:** IT manager and stakeholders  
**Subject:** Findings and recommendations from the Botium Toys internal IT security audit  
**Scope:** fictional educational case; documentary assessment only.

The case identifies a high overall risk rating of 8/10. I recommend prioritizing a coordinated risk treatment plan covering asset ownership, access management, payment and personal-data safeguards, operational continuity, monitoring and physical security.

| Priority | Finding or evidence gap | Recommended next step |
|---|---|---|
| High | Incomplete asset management | Maintain an inventory, map dependencies and assign owners. |
| High | Access and privilege management | Review roles, enforce least privilege and document the account lifecycle. |
| High | Sensitive data and payment operations | Map data flows; verify encryption and applicable payment and privacy requirements. |
| High | Continuity and recovery readiness | Validate backup integrity; define business-driven RTO/RPO and test restoration. |
| High | Threat detection and response | Review existing firewall, IDS, SIEM, endpoint and legacy-system controls; document procedures. |
| High | Physical security | Verify access locks, network cabinets and fire protection. |
| Scheduled / conditional | Lighting, CCTV, alarm signs, safe and third-party assurance | Prioritize based on actual exposures and contractual requirements. |

Management should assign owners, resources, deadlines and measurable follow-up. Residual risk should be reviewed after control validation. This exercise does not establish that proposed controls are missing or implemented, and does not certify legal compliance.

## Versión original en español

**Auditoría interna de seguridad de TI — Botium Toys (caso académico)**

> **Alcance de la evidencia:** evaluación documental de una empresa ficticia; no constituye auditoría técnica real ni certificación de cumplimiento.

**PARA:** Gerente de TI y partes interesadas  
**DE:** Víctor Alfonso Cruz Díaz  
**FECHA:** 2 de diciembre de 2026  
**ASUNTO:** Resultados y recomendaciones de la auditoría interna de TI

Estimadas partes interesadas:

Se presentan el alcance, los objetivos, los hallazgos y las recomendaciones derivados del análisis de seguridad del caso académico de Botium Toys. Los resultados proceden de materiales proporcionados para la actividad; no se efectuaron pruebas técnicas ni inspecciones reales.

### 1. Alcance

1. Evaluar el programa integral de seguridad de Botium Toys, incluidos sus activos tecnológicos, sistemas de información, procesos y procedimientos internos.
2. Examinar sistemas de contabilidad, detección de puntos de conexión, cortafuegos, detección de intrusiones (IDS) y gestión de eventos e información de seguridad (SIEM).
3. Revisar permisos de usuario, controles de seguridad y procedimientos asociados a los sistemas incluidos en la auditoría.
4. Comprobar el registro y la gestión de equipos, activos tecnológicos y accesos a los sistemas.
5. Evaluar la alineación de los controles y protocolos con los requisitos de cumplimiento normativo y estándares pertinentes.

### 2. Objetivos

1. Evaluar el estado actual de la seguridad y sus riesgos, promoviendo la alineación con el Marco de Ciberseguridad del NIST.
2. Identificar oportunidades para fortalecer los controles administrativos, técnicos y físicos y proteger activos críticos.
3. Mejorar los procesos de revisión, seguimiento y cumplimiento de los sistemas.
4. Promover el principio de mínimo privilegio mediante una administración adecuada de credenciales, cuentas y permisos.
5. Establecer o actualizar políticas, procedimientos y documentación de seguridad y continuidad operativa.
6. Evaluar requisitos normativos y estándares aplicables y recomendar acciones para abordar posibles brechas de cumplimiento.

### 3. Hallazgos críticos — atención prioritaria

1. **Gestión de activos tecnológicos.** La evaluación documental identifica una gestión insuficiente de activos y dificultades para valorar las consecuencias de su pérdida. Se recomienda mantener un inventario, identificar dependencias, clasificar la criticidad y asignar responsables.
2. **Gestión de accesos y privilegios.** Se requiere fortalecer el control de permisos y cuentas para reducir la exposición a accesos indebidos. Se recomienda revisar permisos, aplicar mínimo privilegio y documentar altas, modificaciones, revisiones y bajas de cuentas.
3. **Protección de datos y pagos.** Las operaciones de comercio electrónico requieren verificar la protección de datos personales y de tarjetas. Se recomienda revisar flujos de información, cifrado en tránsito y en reposo, proveedores de pagos y alcance de PCI DSS y RGPD.
4. **Continuidad y recuperación.** Es necesario verificar la eficacia de copias de seguridad y planes de recuperación para reducir interrupciones y pérdidas de información. Se recomienda probar restauraciones, definir procesos esenciales y establecer RTO/RPO a partir del impacto al negocio.
5. **Detección y respuesta a amenazas.** Deben evaluarse las capacidades de monitoreo y gestión de alertas. Se recomienda verificar la configuración de cortafuegos existentes, IDS, SIEM, antivirus y sistemas heredados, así como asignar responsables y documentar procedimientos de respuesta.
6. **Seguridad física de infraestructura.** La protección de equipos y áreas críticas necesita revisión prioritaria. Se recomienda comprobar cerraduras de acceso y gabinetes de red, así como sistemas de detección y prevención de incendios, priorizando la seguridad de las personas.

### 4. Otros hallazgos — atención programada o condicionada

- **Iluminación y videovigilancia.** Evaluar cobertura, puntos ciegos, funcionamiento y resguardo de grabaciones; programar mejoras de acuerdo con los riesgos del lugar.
- **Custodia de bienes físicos.** Confirmar si existen bienes o documentos que justifiquen una caja fuerte con retardo de apertura; no recomendarla sin evaluar antes los activos y amenazas.
- **Señalización del servicio de alarmas.** Considerar carteles disuasivos únicamente si existe un servicio real que los respalde y si su beneficio justifica la medida.
- **Gestión de terceros.** Revisar contratos y riesgos de proveedores; solicitar informes SOC 1, SOC 2 u otras evidencias solo cuando sean pertinentes, sin tratarlos como obligaciones legales universales.

### 5. Resumen y recomendaciones

La evaluación documental de Botium Toys identifica debilidades en su programa de seguridad, con una calificación global de riesgo de 8 sobre 10 que requiere atención prioritaria.
Las necesidades más relevantes se relacionan con la gestión de activos, el control de accesos, la protección de datos y la capacidad de mantener las operaciones ante incidentes.
Se recomienda aprobar un plan de tratamiento de riesgos que identifique activos y procesos críticos y establezca medidas proporcionales a su impacto.
La gerencia debe priorizar la revisión de permisos, la aplicación del mínimo privilegio y la seguridad de los datos y transacciones electrónicas.
También debe verificar el alcance de PCI DSS y del RGPD y asignar responsables para resolver las posibles brechas de cumplimiento.
Es necesario fortalecer y probar los respaldos, los procedimientos de recuperación y la respuesta ante incidentes para reducir interrupciones operativas.
Las capacidades de monitoreo y las medidas físicas de protección de infraestructura deben revisarse, mientras que los controles de prioridad menor deberán programarse según los riesgos comprobados.
Se recomienda designar responsables, recursos, plazos y mecanismos de seguimiento, así como evaluar si se necesita personal adicional de ciberseguridad.
Estas acciones permitirán reducir la exposición de la organización, proteger mejor a clientes y proveedores, favorecer la continuidad del negocio y sostener la mejora continua.

---

**Nota metodológica:** el riesgo 8/10 corresponde a la evaluación global del escenario y no es una puntuación individual de cada hallazgo. Los hallazgos que requieren verificación se presentan como necesidades de evaluación, no como vulnerabilidades técnicamente confirmadas.

**Fuentes del caso:** *Botium Toys: Alcance y objetivos de la auditoría*; *Botium Toys: Gestión de riesgos*; *Evaluación de controles*; *Lista de control de cumplimiento normativo* (material del Certificado Profesional de Ciberseguridad de Google).

**Uso:** documento educativo realizado como parte de un proyecto de portafolio.

[Back to project](README.md)
