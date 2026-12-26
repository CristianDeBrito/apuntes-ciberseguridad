# Permisos y propietarios en Linux

Cómo se controla quién puede leer, escribir o ejecutar un archivo, y de
quién es.

---

## Leer los permisos (`ls -l`)

Al hacer `ls -l` ves algo así:

```
-rwxr-xr-- 1 root root 123 Dec 26 10:17 shell
```

Los primeros 10 caracteres son los permisos:

```
-   rwx   r-x   r--
│    │     │     └── otros (el resto de usuarios)
│    │     └──────── grupo
│    └────────────── dueño
└─────────────────── tipo (- archivo, d carpeta)
```

Cada bloque de 3: `r` leer, `w` escribir, `x` ejecutar. Un `-` = no tiene ese permiso.

## Cambiar permisos con `chmod`

### Con letras

```bash
chmod a+r archivo    # añade lectura a TODOS
chmod u+x archivo    # añade ejecución solo al dueño
chmod o-w archivo    # quita escritura a otros
```

- `u` dueño · `g` grupo · `o` otros · `a` todos
- `+` añadir · `-` quitar
- `r` leer · `w` escribir · `x` ejecutar

### Con números (octal)

Cada permiso vale un número y se suman:

- `r` = 4 · `w` = 2 · `x` = 1 · sin permiso = 0

Tres cifras: dueño, grupo, otros.

```bash
chmod 754 archivo
# 7 (4+2+1) dueño  = rwx
# 5 (4+0+1) grupo  = r-x
# 4 (4+0+0) otros  = r--
```

Los más comunes:

| Número | Significa |
|---|---|
| 644 | dueño lee/escribe, los demás solo leen (archivos) |
| 755 | dueño todo, los demás leen/ejecutan (programas, carpetas) |
| 777 | todos pueden todo (¡peligroso!) |

## Cambiar el propietario con `chown`

```bash
chown root:root archivo   # dueño:grupo
chown cristian archivo     # solo el dueño
```

- Formato: `dueño:grupo`
- Normalmente requiere ser root.

## Diferencia clave

- `chmod` → cambia **qué se puede hacer** con el archivo.
- `chown` → cambia **de quién es** el archivo.

## Por qué importa en seguridad

Un archivo con permisos de más (que pueda modificar quien no debe), o uno
que pertenece a root pero es editable por un usuario normal, es una vía
clásica para escalar privilegios.
