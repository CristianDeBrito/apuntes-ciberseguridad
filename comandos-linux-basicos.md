# Comandos básicos de Linux para reconocimiento

Chuleta personal de comandos que uso para moverme por un sistema Linux y
sacar información. Hecha mientras aprendo ciberseguridad.

---

## Información del sistema

| Comando | Qué hace |
|---|---|
| `uname -m` | Muestra la arquitectura del procesador (ej. `x86_64`) |
| `uname -r` | Muestra la versión del kernel (núcleo de Linux) |
| `uname -a` | Muestra toda la información del sistema de golpe |

## Saber dónde estoy y qué hay

| Comando | Qué hace |
|---|---|
| `pwd` | Dice en qué carpeta estoy ahora mismo |
| `ls` | Lista los archivos de la carpeta |
| `ls -l` | Los lista con detalle (permisos, tamaño, fecha) |
| `ls -a` | Muestra también los archivos ocultos (los que empiezan por `.`) |
| `ls -la` | Combina los dos: detalle + ocultos |
| `ls -i` | Muestra el número de inodo (identificador único de cada archivo) |

## Buscar archivos con `find`

Busca archivos por nombre, tamaño o fecha en todo el sistema.

```bash
# Buscar por nombre (todos los .bak)
find / -type f -name "*.bak" 2>/dev/null

# Buscar por tamaño (entre 25k y 28k) y fecha (modificados después de una fecha)
find / -type f -name "*.conf" -newermt "2020-03-03" -size +25k -size -28k 2>/dev/null
```

- `-type f` → solo archivos (no carpetas)
- `-name "*.ext"` → por extensión
- `-size +25k -size -28k` → mayor de 25k y menor de 28k
- `-newermt "fecha"` → modificado después de esa fecha
- `2>/dev/null` → oculta los errores de permisos

## Contar resultados

```bash
# Cuántos archivos .log hay en el sistema
find / -type f -name "*.log" 2>/dev/null | wc -l
```

- `| wc -l` → cuenta las líneas (una por archivo)
- La barra `|` pasa el resultado de un comando al siguiente

## Ver servicios y procesos

```bash
# Servicios a la escucha (TCP y UDP)
netstat -tulpn

# Servicios TCP que escuchan en todas las interfaces (0.0.0.0)
netstat -tlpn | awk '$4 ~ /^0.0.0.0:/'

# Ver bajo qué usuario corre un servicio
ps aux | grep nombre_servicio
```

- `netstat -tulpn` → t=TCP, u=UDP, l=escuchando, p=programa, n=numérico
- `0.0.0.0` = escucha en toda la red | `127.0.0.1` = solo local
- `ps aux` → lista los procesos; la 1ª columna es el usuario

## Buscar texto con `grep`

```bash
# Buscar una palabra dentro de un archivo
grep htb-student /etc/passwd

# Filtrar la salida de otro comando
ls -la | grep history
```

- `grep` busca líneas que contienen un texto
- `^ii` busca líneas que *empiezan* por "ii" (el `^` = principio de línea)

## Localizar un programa

```bash
which xxd      # ruta del ejecutable (ej. /usr/bin/xxd)
whereis xxd    # ruta + info adicional
```

## Descargar webs con `curl`

```bash
# Descargar el código fuente de una web
curl -s https://ejemplo.com

# Seguir redirecciones y poner límite de tiempo
curl -sL --max-time 10 https://ejemplo.com

# Descargar y extraer todos los enlaces de un dominio
curl -sL https://ejemplo.com | grep -oP 'https?://ejemplo\.com/[^" ]*' | sort -u | wc -l
```

- `-s` → modo silencioso (sin barra de progreso)
- `-L` → sigue las redirecciones
- `--max-time 10` → corta si tarda más de 10 segundos
- `sort -u` → ordena y quita duplicados

## Variables de entorno útiles

```bash
echo $HOME     # mi carpeta personal
echo $SHELL    # mi shell (ej. /bin/bash)
echo $MAIL     # ruta de mi correo local
env            # muestra TODAS las variables de entorno
```
