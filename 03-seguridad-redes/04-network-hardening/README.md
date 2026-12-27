# Network hardening — Security risk assessment / Evaluación de riesgos de seguridad

**Course 3 · Fictional social media company · Documentary assessment**

## Risk assessment (EN)

A data breach exposed customers' personal information. Four vulnerabilities were identified, but the case does not establish which one caused the breach.

| Vulnerability / Vulnerabilidad | Risk / Riesgo | Proposed control / Control propuesto |
|---|---|---|
| Shared employee passwords / Contraseñas compartidas | Unauthorized access; weak traceability / Acceso indebido; poca trazabilidad | Unique individual accounts; password policy / Cuentas individuales; política de contraseñas |
| Default database administrator password / Contraseña administrativa predeterminada | Privileged access via known or guessed credentials / Acceso privilegiado con credenciales conocidas | Immediate replacement; robust credentials; MFA where supported / Sustitución inmediata; credenciales robustas; MFA |
| No firewall filtering rules / Firewall sin reglas | Unnecessary exposure and potentially unrestricted egress / Exposición innecesaria y tráfico saliente no controlado | Authorized ingress/egress rules and review / Reglas autorizadas de entrada y salida |
| No MFA / Sin MFA | Compromised passwords may permit access / Contraseñas comprometidas permiten acceso | MFA, prioritizing privileged accounts and phishing-resistant factors / MFA, con prioridad privilegiada y factores resistentes al phishing |

The default administrative credential deserves urgent treatment because it combines easy discovery with high privileges. This is a prioritization judgment, not evidence of attack origin.

### Recommendations and verification

**1. MFA:** enforce distinct authentication factors at sign-in and reauthentication when warranted. Review configuration, exceptions and enrolled factors quarterly and after incidents or device loss. In authorized tests, verify access is denied and logged without a valid additional factor. Proposed target: 100% privileged-account MFA coverage.

**2. Password policy:** replace default credentials immediately, prohibit sharing, require long and unique passwords, reject commonly used or compromised passwords and rate-limit failed attempts. Review policy annually or after an incident; apply it whenever credentials are created or changed. Avoid arbitrary periodic rotation; require changes when compromise is evidenced, consistent with [NIST SP 800-63B-4, section 3.1.1.2](https://pages.nist.gov/800-63-4/sp800-63b.html). Test rejection of weak/default credentials and failed-attempt limits in a controlled setting.

**Firewall maintenance:** implement least-necessary inbound/outbound filtering continuously; review rules on a schedule and after changes. Test permitted and prohibited communications using authorized test traffic and review event logs.

## Resumen y recomendaciones (ES)

El incidente afectó principalmente la confidencialidad de datos de clientes. Se identificaron cuatro vulnerabilidades, pero no se determinó cuál originó la filtración. Los tres controles seleccionados fueron mantenimiento del firewall, MFA y políticas de contraseñas. Se prioriza sustituir la contraseña administrativa predeterminada por sus privilegios asociados.

Se recomienda exigir MFA y revisar su configuración y excepciones trimestralmente o tras incidentes; meta propuesta del 100 % de cuentas privilegiadas. Las políticas de contraseñas deben prohibir compartirlas, exigir credenciales largas y únicas, rechazar contraseñas débiles o comprometidas y limitar intentos fallidos. Se aplican al crear o cambiar credenciales, con revisión anual o posterior a incidentes. Los firewalls filtrarán continuamente y sus reglas se revisarán de manera programada.

La verificación propuesta comprende pruebas autorizadas de acceso sin MFA, rechazo de credenciales débiles, límites de intentos, revisión de reglas y comprobación de tráfico permitido/bloqueado. No se han medido los resultados de estas recomendaciones.

[Course index](../README.md) | [Portfolio home](../../README.md)
