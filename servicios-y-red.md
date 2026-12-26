# Servicios, servidores y conexión remota

Gestionar servicios del sistema, levantar servidores web rápidos y
conectarse a otras máquinas.

---

## Gestionar servicios con `systemctl`

```bash
systemctl list-units --type=service   # lista todos los servicios
systemctl status  servicio            # estado de uno
systemctl start   servicio            # arrancarlo
systemctl stop    servicio            # pararlo
systemctl restart servicio            # reiniciarlo
systemctl enable  servicio            # que arranque solo al encender
```

Ver la configuración de un servicio por dentro:

```bash
systemctl cat servicio                # su archivo de configuración
systemctl show servicio -p Type       # una propiedad concreta
```

## Levantar un servidor web rápido

Con PHP:

```bash
php -S 127.0.0.1:8080     # solo accesible desde la propia máquina
php -S 0.0.0.0:8080       # accesible desde toda la red
```

Con npm:

```bash
http-server -p 8080       # -p indica el puerto
```

- Sirve los archivos de la carpeta donde lo lanzas.
- Se para con `Ctrl + C`.
- Muy usado para transferir archivos entre máquinas.

## Conexión remota con SSH

```bash
ssh usuario@IP                      # conectar por terminal
ssh usuario@IP comando              # ejecutar un comando y salir
ssh -X usuario@IP /usr/bin/firefox  # abrir un programa GRÁFICO remoto
```

- `-X` → reenvía las ventanas gráficas: el programa corre en la máquina
  remota pero la ventana se ve en tu pantalla.

## 0.0.0.0 vs 127.0.0.1 (importante)

- `127.0.0.1` (localhost) → solo accesible desde la propia máquina.
- `0.0.0.0` → escucha en todas las interfaces, accesible desde la red.

En seguridad: un servicio en `0.0.0.0` está expuesto a la red y es lo que
un atacante podría alcanzar; uno en `127.0.0.1` no.

## Por qué importa en seguridad

Ver qué servicios corren en una máquina es parte del reconocimiento.
Levantar servidores sirve para transferir herramientas a la máquina
objetivo. Y SSH es la vía habitual de acceso y administración remota.
