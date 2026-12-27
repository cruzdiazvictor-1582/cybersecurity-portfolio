# DNS and ICMP traffic analysis / Análisis de tráfico DNS e ICMP

**Course 3 · Fictional incident · Supplied tcpdump log**

## Incident analysis (EN)

Clients could not access a recipe website. The supplied log shows three DNS requests sent via UDP to destination port 53, each followed by an ICMP destination-port-unreachable message. DNS name resolution failed, preventing the browser from obtaining the site's IPv4 address.

### Evidence extracted from the log

| Item | Observation |
|---|---|
| Client / ephemeral source port | 192.51.100.15:52444 (as shown in the educational log) |
| DNS destination | 203.0.113.2:53 |
| Query | IPv4 address record (A) for the website domain |
| Transport | UDP |
| Error | ICMP Destination Unreachable — UDP port 53 unreachable |

| DNS query time | ICMP response time | Outcome |
|---|---|---|
| 13:24:32.192571 | 13:24:36.098564 | Port unreachable |
| 13:26:32.192571 | 13:27:15.934126 | Port unreachable |
| 13:28:32.192571 | 13:28:50.022967 | Port unreachable |

The repeated failure persisted over the four-minute query interval. DNS belongs to the application layer, UDP to the transport layer and ICMP to the Internet layer. A port-unreachable message indicates that the UDP destination could not accept the request (or a device rejected it); it does not prove that the entire DNS server was offline.

### Diagnosis and recommended actions

Possible causes include a stopped DNS listener or a firewall actively rejecting UDP/53. The log does not establish malicious activity, a DoS attack, or a web-server failure. The primary affected security principle is availability.

1. Test the configured resolver using authorized DNS queries (e.g., nslookup or dig).
2. Review DNS service status, listening sockets, firewall rules and relevant logs with the engineering team.
3. Determine whether resolution fails for one domain or multiple domains.
4. Restore the affected service or correct verified filtering configuration; retest DNS resolution and website access.

## Análisis (ES)

La captura muestra tres consultas DNS por UDP hacia el puerto 53 del servidor 203.0.113.2 y tres respuestas ICMP de puerto inalcanzable. El cliente 192.51.100.15 utiliza el puerto temporal 52444 y las consultas se repiten cada 120 segundos durante cuatro minutos.

DNS no devuelve la dirección IP requerida, por lo que se afecta la disponibilidad del sitio. La evidencia es compatible con un servicio DNS detenido o un cortafuegos que rechaza la comunicación, pero no demuestra que el servidor completo esté apagado ni que haya ocurrido un ataque.

Se recomienda verificar el servicio y las reglas del firewall, realizar consultas autorizadas mediante nslookup o dig, determinar el alcance de la falla, aplicar la corrección según los resultados y comprobar la resolución y el acceso legítimo al sitio.

**Scope / Alcance:** Analysis of a supplied packet log; suggested diagnostic commands were not executed against real systems. / Análisis de registro suministrado; no se ejecutaron diagnósticos en sistemas reales.

[Course index](../README.md) | [Portfolio home](../../README.md)
