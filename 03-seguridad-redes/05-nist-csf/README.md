# Incident response using the NIST Cybersecurity Framework / Gestión de incidentes mediante NIST CSF

**Course 3 · Fictional multimedia company · NIST CSF five-function course structure**

## Executive summary (EN)

A multimedia company suffered a distributed denial-of-service (DDoS) incident involving an ICMP flood admitted through an inadequately configured firewall. Internal network resources and services became unavailable for two hours. The incident team blocked incoming ICMP, suspended non-critical services and restored critical services. The scenario reports resolution; it provides no evidence of data theft or alteration. Subsequently, the team implemented rate limiting, source IP validation, network monitoring and IDS/IPS.

## Five-function analysis

| Function | Analysis and improvement plan |
|---|---|
| **Identify** | Recognize the ICMP flood, inadequate firewall configuration and affected internal network services. Assess recurrence and business impact; maintain asset inventories and perform periodic risk assessments and authorized reviews. |
| **Protect** | Rate-limit selected incoming ICMP; validate source IPs; configure IPS and preserve necessary legitimate ICMP. Recommend upstream DDoS mitigation and segmentation (which does not alone prevent shared-link saturation). Verify control effectiveness and legitimate traffic. |
| **Detect** | Monitor ICMP packet rates, bandwidth, latency and loss against a normal baseline; correlate network, firewall and IDS/IPS logs and captures. Use severity-based alerts and test detection delay, alert delivery and false positives/negatives. |
| **Respond** | Confirm scope, activate incident plan, notify responders, preserve evidence and contain malicious traffic. Record timestamps, log integrity and chain of custody. Escalate to ISP if local mitigation is insufficient; communicate to management and affected clients as appropriate. Coordinate recovery when attack is contained and metrics approach the baseline. |
| **Recover** | Restore network foundations, critical services and then non-critical services. Remove temporary restrictions gradually while keeping permanent safeguards. Confirm connectivity, DNS/application availability, latency and loss; stop recovery if anomalies recur. Propose enhanced monitoring for 24–72 hours, adjustable to risk, and document lessons, owners and deadlines. |

The course uses five NIST CSF functions; [NIST CSF 2.0](https://www.nist.gov/cyberframework) includes Govern as a sixth function. The plan above follows the assigned five-section structure.

## Informe (ES)

### Resumen del incidente

Una empresa multimedia sufrió un ataque DDoS por inundación ICMP. La falta de configuración adecuada del firewall permitió saturar la red interna, interrumpiendo durante dos horas el acceso a recursos y servicios. El equipo bloqueó el ICMP entrante, suspendió servicios no críticos y restableció los críticos. Posteriormente implementó limitación de tasa, validación de IP de origen, monitoreo e IDS/IPS. No se aporta evidencia de pérdida o modificación de datos.

### Identificar

La amenaza fue un ICMP Flood que afectó principalmente la disponibilidad. Se deben evaluar riesgos de recurrencia, pérdidas económicas, incumplimientos contractuales y daño reputacional. Mantener inventarios de activos, realizar evaluaciones periódicas de riesgos, escaneos y pruebas autorizadas, y revisar configuraciones, versiones y privilegios de acceso tras cambios o incidentes. Investigar actividad concurrente sin presumirla.

### Proteger

Los controles implementados limitan tráfico ICMP, verifican IP de origen y emplean IDS/IPS. Recomiendo protección anti-DDoS con el proveedor y segmentación de recursos críticos, preservando comunicaciones legítimas. Comprobar eficacia mediante pruebas controladas, revisión de reglas y registros y comparación de indicadores con la línea base.

### Detectar

Monitorear paquetes ICMP por segundo, ancho de banda, latencia y pérdida. Correlacionar registros de firewall, routers e IDS/IPS con capturas de tráfico. Establecer umbrales según una línea base y alertas clasificadas por gravedad. Evaluar tiempo de detección, entrega de notificaciones, falsos positivos y falsos negativos mediante simulaciones autorizadas.

### Responder

Validar el incidente, determinar su alcance, activar el plan, preservar evidencia y contener el tráfico malicioso. Conservar registros, capturas, configuraciones, marcas temporales e información de activos, garantizando integridad y cadena de custodia. Coordinar responsables, dirección y proveedor de Internet con canales alternativos; informar a clientes afectados cuando corresponda. Solicitar filtrado aguas arriba si el firewall local no basta. Iniciar recuperación cuando el ataque esté controlado y los indicadores se aproximen a la línea base.

### Recuperar

Restablecer primero los componentes esenciales de red, después los servicios críticos y finalmente los no críticos. Retirar restricciones temporales gradualmente, mantener controles permanentes y comprobar conectividad, aplicaciones, latencia, pérdida de paquetes y disponibilidad. Si reaparecen anomalías, detener la recuperación y reevaluar contención. Se propone monitoreo reforzado entre 24 y 72 horas, ajustable al riesgo. Comunicar el estado de servicios y documentar lecciones aprendidas, responsables y plazos. Considerar respaldos solo si se identifica daño o pérdida de información.

**Scope / Alcance:** Facts are drawn from the simulated case; control tests, metrics and monitoring periods are recommendations, not observed results. / Los hechos corresponden al caso simulado; las pruebas, métricas y plazos son propuestas, no resultados ejecutados.

[Course index](../README.md) | [Portfolio home](../../README.md)
