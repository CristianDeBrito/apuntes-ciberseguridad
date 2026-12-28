# HackTheBox - Meow (Starting Point)

- **Dificultad:** Very Easy
- **Sistema operativo:** Linux
- **Qué aprendí:** que un servicio con un usuario de administración sin contraseña es una puerta abierta.

> Writeup de una máquina retirada. No pongo la flag entera.

---

## Reconocimiento

Lo primero, miro si la máquina está viva y qué puertos tiene abiertos con Nmap:

```bash
nmap -sV <IP>
```

Me sale un único puerto abierto: el **23 (Telnet)**. Telnet es un
protocolo antiguo para conectarse a una máquina por consola, y encima no va
cifrado, así que ya me llama la atención que esté ahí.

## Acceso

Como hay Telnet, pruebo a conectarme directamente:

```bash
telnet <IP>
```

Me pide un usuario (login). Pruebo el usuario de administración de Linux más
típico: **root**. Y para mi sorpresa, **entra sin pedir contraseña**. La
máquina estaba configurada para dejar entrar a root sin credenciales.

## Captura de la flag

Ya dentro como root, busco y leo la flag:

```bash
ls
cat flag.txt
```

Flag conseguida. ✅

## Lo que me llevo

Que un servicio deje entrar como **root sin contraseña** es un fallo
gravísimo, y pasa en el mundo real por malas configuraciones o credenciales
por defecto. Además, Telnet no debería usarse hoy: va sin cifrar y cualquiera
que espíe la red ve todo lo que escribes. Para eso está SSH.

---

*Writeup hecho como parte de mi aprendizaje en ciberseguridad.*
