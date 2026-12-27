# OS hardening — Web compromise / Endurecimiento de sistemas operativos

**Course 3 · Fictional incident · Supplied tcpdump DNS/HTTP log and case facts**

## Evidence and incident analysis (EN)

A recipe e-commerce website prompted visitors to download a supposed browser update. In the case's sandbox investigation, executing the file led to a lookalike website. Customers reported changed URLs and slow devices, and the owner could not access administration.

| Evidence | Interpretation |
|---|---|
| DNS A response for original site: 203.0.113.22 | Name resolution succeeded |
| DNS A response for lookalike site: 192.0.2.17 | A distinct domain and destination were resolved |
| UDP/53 DNS and TCP/80 HTTP | Application protocols DNS/HTTP, transport protocols UDP/TCP |
| Client TCP ports 36086 and 56378; SYN, SYN-ACK, ACK; HTTP GET | Separate completed web connections; this differs from the SYN flood case |
| Case's code and file analysis | Confirmed unauthorized JavaScript and malicious redirection |

The packet extract alone does not prove brute force, identify the malicious file or establish the reason for redirected navigation. The scenario's security investigation identified initial access through brute force of a default administrative password without repeated-attempt safeguards. Unauthorized code and a malicious executable caused redirection, enabling exposure of paid recipes. The case affects confidentiality of commercial content, integrity of source code and legitimate service access. No customer personal-data theft, total outage or precise cause of slow devices was established.

### Recommended hardening

Require two-factor authentication for administrators, preferably phishing-resistant security keys (FIDO2/WebAuthn). Replace default credentials, introduce rate limits on failed login attempts and monitor access events. 2FA helps prevent an attacker with a guessed password from signing in, but does not prevent attempts themselves. Validate changes using authorized test accounts and record whether access is denied without the additional factor.

## Análisis (ES)

Los registros DNS y HTTP muestran resolución satisfactoria de los dominios original (203.0.113.22) y falso (192.0.2.17), así como conexiones TCP completas al puerto 80, con puertos de origen diferentes. Los registros son compatibles con una navegación posterior hacia otro dominio, pero no demuestran por sí solos el ataque inicial ni su causa.

Según el escenario, el acceso administrativo se obtuvo mediante fuerza bruta contra una contraseña predeterminada. La investigación en sandbox, el análisis del código fuente y del archivo descargado confirmaron la modificación no autorizada y la redirección maliciosa. Se comprometieron el contenido comercial, la integridad del sitio y el acceso legítimo; no se confirmó robo de datos personales ni caída total del servidor.

Se recomienda aplicar 2FA en cuentas administrativas, preferiblemente mediante llaves resistentes al phishing, sustituir credenciales predeterminadas, limitar intentos fallidos y monitorear accesos. Verificar la denegación de acceso sin un segundo factor válido en pruebas autorizadas.

**Scope / Alcance:** The sandbox activity was described in the scenario. No malware was executed or real systems tested by the author. / La actividad en sandbox es un hecho del escenario, no una prueba real ejecutada por el autor.

[Course index](../README.md) | [Portfolio home](../../README.md)
