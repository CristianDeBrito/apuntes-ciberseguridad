# HackTheBox - Fawn (Starting Point)

- **Dificultad:** Very Easy
- **Sistema operativo:** Linux
- **Qué aprendí:** que un FTP con acceso anónimo activado deja ver y descargar archivos sin credenciales.

> Writeup de una máquina retirada. No pongo la flag entera.

---

## Reconocimiento

Escaneo la máquina con Nmap para ver qué tiene abierto:

```bash
nmap -sV <IP>
```

Aparece el puerto **21 (FTP)**. FTP es un protocolo para transferir
archivos, y muchas veces está mal configurado permitiendo el acceso
"anónimo", o sea, entrar sin tener una cuenta real.

## Acceso

Me conecto al FTP y pruebo el acceso anónimo. El usuario para esto es
**anonymous**, y normalmente la contraseña se deja en blanco:

```bash
ftp <IP>
# usuario: anonymous
# contraseña: (vacía, Enter)
```

Entra sin problema. El servidor tenía el acceso anónimo activado.

## Captura de la flag

Una vez dentro, listo los archivos que hay en el FTP y descargo la flag:

```bash
ls
get flag.txt
```

Con `get` me traigo el archivo a mi máquina, y luego lo leo:

```bash
cat flag.txt
```

Flag conseguida. ✅

## Lo que me llevo

El acceso anónimo en un FTP es cómodo pero peligroso: si está activado sin
control, cualquiera puede entrar y ver (o descargar) lo que haya ahí. En un
caso real, eso puede exponer archivos sensibles sin que nadie se dé cuenta.
Y como FTP tampoco va cifrado, lo que viaja se puede espiar.

---

*Writeup hecho como parte de mi aprendizaje en ciberseguridad.*
