# Findings and lessons learned / Hallazgos y aprendizajes

## EN

- Case-level risk: 8/10; incomplete asset management and possible compliance gaps.
- A recommended safeguard is not evidence of a deployed or tested control.
- The applicability of a regulation or standard must be evaluated against facts, scope and contracts.
- Prioritization should reflect likelihood, business impact and available evidence.
- Physical safeguards also contribute to information availability.
- Request asset inventory, network diagrams, access matrices, incident procedures, recovery test records, payment architecture, vendor contracts and physical security maintenance records.

## ES

### Hallazgos del escenario
- Riesgo global reportado: 8/10.
- Gestión de activos insuficiente y posibles incumplimientos.
- Necesidad de verificar controles existentes y documentar evidencia.

### Decisiones de cumplimiento
| Elemento | Decisión | Fundamento |
|---|---|---|
| FERC-NERC | No seleccionar | Sin actividad eléctrica regulada identificada |
| RGPD | Seleccionar | Actividad relacionada con la UE; verificar alcance territorial |
| PCI DSS | Seleccionar | Aceptación de tarjetas; verificar alcance del entorno de pagos |
| HIPAA | No seleccionar | No hay entidad cubierta ni socio comercial identificado |
| SOC 1 / SOC 2 | Seleccionar condicionalmente | Revisar proveedores y contratos; no obligación legal demostrada |

### Lecciones aprendidas
1. La aplicabilidad de una norma requiere analizar alcance y hechos, no solo el país de la empresa.
2. Un control recomendado no equivale a un control implementado o probado.
3. La prioridad depende del impacto, probabilidad y evidencias disponibles.
4. SOC 1 y SOC 2 son informes de aseguramiento, no leyes universales.
5. Los controles físicos también afectan la disponibilidad de sistemas informáticos.

### Próximas evidencias a solicitar
Inventario de activos; diagrama de red; matriz de accesos; procedimientos de incidentes; pruebas de recuperación; arquitectura de pagos; contratos de terceros; registros de mantenimiento de CCTV, cerraduras y alarmas.

[Back to project](README.md)
