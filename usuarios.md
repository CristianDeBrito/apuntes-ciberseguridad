# Gestión de usuarios en Linux

Comandos para crear, modificar y cambiar de usuario.

---

## Crear un usuario (`useradd`)

```bash
useradd -m nombre_usuario
```

- `-m` → crea también su carpeta personal (`/home/usuario`). Sin esta
  opción, el usuario se crea pero sin su directorio home.

## Modificar un usuario (`usermod`)

```bash
usermod --lock usuario     # bloquea la cuenta (no puede entrar)
usermod --unlock usuario   # la desbloquea
```

- `--lock` (corto `-L`) → bloquea poniendo un `!` delante de la contraseña.
- `--unlock` (corto `-U`) → lo revierte.

## Cambiar de usuario (`su`)

```bash
su usuario                      # cambia a ese usuario (abre sesión)
su --command="whoami" usuario   # ejecuta UN comando como ese usuario
```

- `--command` (corto `-c`) → ejecuta un solo comando como el otro usuario
  y vuelve, sin abrir una sesión completa.

## Dónde se guardan los usuarios

El archivo `/etc/passwd` lista todos los usuarios del sistema:

```bash
grep nombre_usuario /etc/passwd
```

Cada línea muestra el usuario, su carpeta personal y su shell (ej.
`/bin/bash`).

## Variables útiles de la sesión

```bash
echo $HOME    # carpeta personal
echo $SHELL   # shell actual
echo $MAIL    # ruta del correo local
```

## Por qué importa en seguridad

Saber crear, bloquear y cambiar de usuario es básico para administrar un
sistema. En seguridad, moverse entre usuarios (`su`) y entender sus
permisos es parte de la escalada de privilegios.
