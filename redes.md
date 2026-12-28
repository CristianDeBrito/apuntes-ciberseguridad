# Redes - Conceptos básicos

Apuntes de fundamentos de redes, la base de toda la ciberseguridad.

---

## Direcciones y puertos

- **IP** → la dirección de un dispositivo en la red (ej. 192.168.1.10).
- **Puerto** → una "puerta" numerada por la que entra/sale un servicio
  (ej. 80 = web, 22 = SSH).
- **MAC** → identificador físico único de cada tarjeta de red.
- **0.0.0.0** → todas las interfaces (accesible desde la red).
- **127.0.0.1** (localhost) → solo accesible desde la propia máquina.

## TCP vs UDP

- **TCP** → fiable, con confirmación ("apretón de manos" SYN/SYN-ACK/ACK).
  Para web, correo, SSH... donde no se puede perder nada.
- **UDP** → rápido, sin confirmación. Para videollamadas, streaming, DNS...
  donde importa más la velocidad que perder algún paquete.

## Servicios y puertos comunes

| Puerto | Servicio | Para qué |
|---|---|---|
| 21 | FTP | transferencia de archivos |
| 22 | SSH | acceso remoto cifrado |
| 23 | Telnet | acceso remoto SIN cifrar (inseguro) |
| 25 | SMTP | envío de correo |
| 53 | DNS | traduce nombres a IPs |
| 80 | HTTP | webs |
| 443 | HTTPS | webs cifradas |
| 445 | SMB | compartir archivos (Windows) |

## VLANs

Dividen lógicamente una red en redes más pequeñas y separadas usando un
mismo switch. Sirven para organizar (por departamentos), mejorar la
seguridad (una VLAN no ve el tráfico de otra) y el rendimiento.

- Cada VLAN tiene un **ID** (1-4094) y su propia subred.
- **Puerto de acceso** → lleva una sola VLAN.
- **Puerto troncal (trunk)** → lleva varias VLANs a la vez; conecta switches.
- **802.1Q** → estándar que "etiqueta" los paquetes con su VLAN.

## Ataques a VLAN

- **VLAN Hopping** → un atacante hace que su equipo se haga pasar por un
  switch (abusando del protocolo DTP) para ver tráfico de otras VLANs.
- **Doble etiquetado** → mete una etiqueta VLAN oculta dentro de otra para
  saltar a una VLAN que no debería.
- Herramientas: Yersinia, Scapy.

## Otros conceptos

- **VXLAN** → versión ampliada de VLAN para centros de datos enormes
  (hasta 16 millones de segmentos).
- **CDP** → protocolo de Cisco que descubre otros equipos Cisco conectados
  (útil para mapear la red).
- **STP** → evita bucles en redes con varios switches.

## Analizar tráfico VLAN en Wireshark

```
vlan            # muestra tráfico etiquetado con VLAN
vlan.id == 10   # solo la VLAN 10
```

## Por qué importa

Entender redes es la base de todo: escanear, conectarse, atacar y defender
pasa siempre por la red. Y las VLANs, bien o mal configuradas, marcan la
diferencia entre una red segura y una donde un atacante salta de un sitio a
otro.
