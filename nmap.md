# Nmap - Escaneo de redes

Nmap es la herramienta para descubrir hosts, puertos y servicios en una red.
Es el primer paso de cualquier auditoría: el reconocimiento.

---

## Escaneo básico

```bash
nmap <IP>                 # escaneo rápido de puertos comunes
nmap -sV <IP>             # detecta la VERSIÓN de los servicios
nmap -sC <IP>             # lanza los scripts por defecto (NSE)
nmap -sV -sC <IP>         # versiones + scripts (muy usado)
nmap -A <IP>              # agresivo: versión + scripts + SO + traceroute
```

## Elegir qué puertos

```bash
nmap -p 80,443 <IP>       # puertos concretos
nmap -p- <IP>             # TODOS los puertos (1-65535)
nmap -F <IP>              # rápido: solo los 100 más comunes
nmap --top-ports 20 <IP>  # los 20 más habituales
```

## Tipos de escaneo

```bash
nmap -sS <IP>             # SYN scan (TCP sigiloso, el más común)
nmap -sU <IP>             # UDP scan (más lento, pero no te lo saltes)
nmap -sn <IP>             # solo descubrir hosts vivos (sin escanear puertos)
```

## Opciones útiles

```bash
nmap -Pn <IP>             # no hacer ping (si la máquina bloquea ICMP)
nmap -T4 <IP>             # más rápido (T0 lento ... T5 muy rápido)
nmap --min-rate 1000 <IP> # fuerza un mínimo de paquetes por segundo
nmap -O <IP>              # detección de sistema operativo
nmap -oA salida <IP>      # guarda el resultado en varios formatos
```

## Combinación típica de reconocimiento

```bash
# 1. Escaneo completo y rápido para ver qué puertos hay
sudo nmap -p- -Pn --min-rate 1000 -T4 <IP>

# 2. Análisis a fondo solo de los puertos abiertos encontrados
sudo nmap -p 22,80,443 -sV -sC <IP>
```

## Scripts NSE

Nmap trae scripts para tareas concretas:

```bash
nmap --script vuln <IP>              # busca vulnerabilidades conocidas
nmap --script smb-os-discovery <IP>  # saca el hostname/SO por SMB
```

## Leer los resultados

- **open** → puerto abierto, hay un servicio escuchando.
- **closed** → el puerto existe pero no hay nada escuchando.
- **filtered** → un firewall descarta los paquetes (no responde).

## Truco: adivinar el SO por el TTL

En la respuesta de un ping o escaneo, el valor `ttl` da una pista:
- `ttl=64`  → Linux / Unix
- `ttl=128` → Windows
- `ttl=255` → equipos de red (routers, switches)

## Por qué importa

El escaneo es el primer paso de todo: antes de atacar o defender, hay que
saber qué hay en la red y qué servicios expone cada máquina.
