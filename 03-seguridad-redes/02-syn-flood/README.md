# TCP SYN flood analysis / Análisis de ataque SYN Flood

**Course 3 · Fictional incident · Supplied Wireshark TCP/HTTP log**

## Incident analysis (EN)

A travel agency's website experienced connection timeouts. I examined the supplied log and compared normal connection establishment with repeated SYN traffic targeting the web server.

### Evidence and diagnosis

| Observation | Interpretation |
|---|---|
| Server 192.0.2.1, destination TCP port 443 | Web service endpoint in the lab |
| Records 47–51: SYN, SYN-ACK, ACK, HTTP GET and 200 OK | Successful connection and application-level response |
| From record 52: repeated SYN segments from apparent source 203.0.113.0 | Abnormal concentration of connection attempts |
| 138 SYN segments from that source to the server among 173 data rows (79.8%) | Strong concentration in the supplied worksheet; count excludes header |
| TCP RST-ACK and HTTP 504 response during anomalous traffic | Connection failures; a gateway did not receive a timely upstream response |

The worksheet contains repeated record identifiers; the count treats each data row as one observation and is not a deduplicated packet count. The volume of SYN segments and the missing expected progression of connections support a **probable denial of service (DoS) through a SYN flood**. A single apparent source does not establish the number or identity of originators because IP addresses can be spoofed; DDoS is not confirmed by the extract alone.

A TCP client starts with SYN, the server responds SYN-ACK, and the client completes the handshake with ACK. Large numbers of incomplete handshakes may exhaust pending-connection state and other resources, degrading availability for legitimate users.

### Response and prevention

According to the case, the analyst temporarily disconnected the server and blocked the suspect address at the firewall. These were containment measures, not a permanent fix. I recommend reviewing SYN cookies and upstream anti-DDoS protection, monitoring connection rates and service availability, and validating controls in an authorized environment. A 504 is not by itself proof of a flood or a specific root cause.

## Análisis (ES)

En el registro suministrado se identificó tráfico SYN repetitivo desde la IP de origen aparente 203.0.113.0 hacia 192.0.2.1:443. Las filas 47–51 muestran una conexión normal y una respuesta HTTP 200; desde la fila 52 predominan solicitudes SYN anómalas. Se verificaron 138 segmentos SYN de la fuente sospechosa en 173 filas de datos, excluyendo el encabezado. Hay identificadores de registro repetidos, por lo que el cálculo corresponde a filas, no a paquetes deduplicados.

El patrón es compatible con un probable DoS mediante SYN Flood: las conexiones incompletas pueden agotar recursos del servidor y afectar la disponibilidad. Los segmentos RST-ACK y la respuesta HTTP 504 muestran fallos de comunicación; no prueban por sí solos el mecanismo de ataque. Una IP aparente no permite confirmar una única fuente real ni un DDoS.

El escenario registra la desconexión temporal del servidor y el bloqueo de la IP sospechosa. Como controles adicionales se recomiendan SYN cookies, mitigación anti-DDoS con el proveedor y monitoreo de conexiones y disponibilidad.

**Scope / Alcance:** No live traffic was generated. No attribution or real deployment is claimed. / No se generó tráfico ni se atribuyó el ataque a una identidad real; las mitigaciones son propuestas.

[Course index](../README.md) | [Portfolio home](../../README.md)
