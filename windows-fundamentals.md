# Windows Fundamentals

Apuntes del módulo **Windows Fundamentals** (HTB Academy). Comandos y conceptos clave para manejar y enumerar sistemas Windows.

---

## Conexión remota (RDP)

RDP = Escritorio Remoto. Puerto **3389**. Desde Kali se usa `xfreerdp`:

```bash
xfreerdp /v:<IP> /u:usuario /p:'password' /cert:ignore /sec:nla /clipboard
```

- `/cert:ignore` → salta el aviso del certificado
- `/sec:nla` → fuerza seguridad NLA (evita que se cuelgue en Kerberos)
- `/clipboard` → copiar/pegar entre Kali y Windows (Ctrl+C / Ctrl+V)

---

## Estructura y sistema de archivos

- **Sistema de archivos por defecto: NTFS** (permisos granulares, cifrado, journaling). Otros: FAT32, exFAT (sin permisos).
- Carpetas raíz típicas de `C:\`:
  - `Windows` → el sistema operativo (`System32` dentro = binarios clave)
  - `Program Files` / `Program Files (x86)` → programas (64 y 32 bits)
  - `ProgramData` → datos de apps comunes a todos los usuarios
  - `Users` → perfiles de usuario
  - `PerfLogs` → logs de rendimiento
- Ver versión del sistema:
  ```powershell
  Get-WmiObject -Class Win32_OperatingSystem | select Version,BuildNumber
  ```

---

## Línea de comandos: CMD vs PowerShell

### CMD (cmd.exe)
```cmd
help              :: lista de comandos
comando /?        :: ayuda de un comando (ej. ipconfig /?)
ipconfig          :: config de red
whoami            :: usuario actual
net user          :: usuarios locales
systeminfo        :: info del sistema
```

### PowerShell (la potente)
Trabaja con **objetos**, no con texto. El corazón es la tubería `|`.

```powershell
Get-Command            # busca qué comando hace algo
Get-Help <cmdlet>      # ayuda de un cmdlet
Get-Alias              # ver atajos (ls, gci = Get-ChildItem; cd = Set-Location)

Get-ChildItem -Recurse # listar (ls) recursivo
Get-Content archivo    # leer archivo (cat)
Get-Process            # procesos
Get-Service            # servicios
Get-LocalUser          # usuarios locales
Get-LocalGroup         # grupos locales

# Filtrar y ordenar:
Get-Process | Where-Object {$_.CPU -gt 100}
Get-Service | Select-Object Name,Status | Sort-Object Name
```

### Execution Policy (candado "de mentira")
Limita ejecutar scripts, pero se salta fácil:
```powershell
Get-ExecutionPolicy -List              # ver política por ámbito
Set-ExecutionPolicy Bypass -Scope Process   # saltarla en esta sesión
```
> No es seguridad real. Las de verdad: AppLocker/WDAC, AMSI, logging, mínimo privilegio.

---

## Registro de Windows (reg.exe)

Base de datos de configuración. Hives principales:
- **HKCU** (HKEY_CURRENT_USER) → usuario actual (editable sin admin)
- **HKLM** (HKEY_LOCAL_MACHINE) → toda la máquina (necesita admin)

```cmd
reg query "HKCU\Software\Ruta"                          :: ver una clave
reg query "HKCU\Software\Ruta" /v NombreValor           :: ver un valor
reg add "HKCU\Software\Ruta" /v Nombre /t REG_SZ /d "dato" /f   :: crear/modificar
reg delete "HKCU\Software\Ruta" /f                      :: borrar (cuidado con /f)
```

Tipos de valor comunes: `REG_SZ` (texto), `REG_DWORD` (nº 32 bits, 1/0), `REG_MULTI_SZ` (varias cadenas).

### UAC (EnableLUA)
1 = activado, 0 = desactivado:
```cmd
reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v EnableLUA
reg add   "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v EnableLUA /t REG_DWORD /d 0 /f
```

### Claves Run / RunOnce (PERSISTENCIA)
Programas que arrancan al iniciar sesión → los atacantes los usan para persistir:
```
HKLM\Software\Microsoft\Windows\CurrentVersion\Run
HKCU\Software\Microsoft\Windows\CurrentVersion\Run
HKLM\Software\Microsoft\Windows\CurrentVersion\RunOnce
HKCU\Software\Microsoft\Windows\CurrentVersion\RunOnce
```
Startup activado/desactivado (02 = activado, 03 = desactivado):
```cmd
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved\Run"
```

---

## Permisos: NTFS vs Recurso compartido (Share)

- **Share** → solo aplican al entrar por red (SMB). Simples: Control total, Cambiar, Leer.
- **NTFS** → aplican siempre (local y red). Granulares.
- **Regla de oro:** al entrar por red se aplican los dos → **gana el más restrictivo**.
- Los permisos se **heredan** del padre (C:\ es el padre de todo). Se puede deshabilitar la herencia.

### Shares administrativos ocultos (por defecto)
```
C$        -> todo el disco C:
ADMIN$    -> C:\Windows
IPC$      -> comunicación entre procesos
```
El `$` los hace ocultos. Requieren credenciales de admin. Ver shares:
```cmd
net share
```

### Montar un share desde Kali
```bash
smbclient -L <IP> -U usuario                    # listar shares
smbclient '\\<IP>\Company Data' -U usuario       # conectar
sudo mount -t cifs -o username=user,password=pass //IP/"Company Data" /mnt/punto
```

---

## Servicios

Procesos en segundo plano. Corren con cuentas como **LocalSystem** (máximo privilegio).
Vector de ataque: si el .exe o su carpeta tienen permisos débiles → se reemplaza por uno malicioso (escalada).

```cmd
sc qc <servicio>            :: ver config (ruta del .exe, con qué cuenta corre)
sc query <servicio>         :: estado
sc stop / start <servicio>  :: parar/arrancar (necesita admin)
sc sdshow <servicio>        :: permisos (formato SDDL)
```

Con PowerShell:
```powershell
Get-Service
Get-CimInstance win32_service | Where-Object {$_.Name -like "*update*"} | Select Name,State,PathName | Format-List
Get-Acl -Path HKLM:\System\CurrentControlSet\Services\<servicio> | Format-List   # permisos legibles
```

---

## WMI (Windows Management Instrumentation)

Gestionar/monitorizar Windows, local y **remoto**. Útil para enumeración y **movimiento lateral**. Nativo = sigiloso.

```cmd
wmic os list brief                 :: info del SO (WMIC está deprecado)
wmic computersystem get name       :: nombre del equipo
```
```powershell
Get-WmiObject -Class Win32_OperatingSystem | select Version,BuildNumber
Invoke-WmiMethod ...               # ejecutar métodos (ReturnValue 0 = ok)
```

---

## Otros conceptos

- **WSL** (Subsistema de Windows para Linux): ejecuta Linux dentro de Windows. Accede al disco por `/mnt/c`. Los AV/EDR lo vigilan peor → sigiloso. Arranca con `bash`.
- **Server Core**: Windows Server **sin GUI**, menos superficie de ataque, todo por comandos. Config inicial con `Sconfig`.

---

## Procesos y tareas programadas

```cmd
tasklist                 :: listar procesos (CMD)
taskkill /PID <id> /F    :: matar un proceso por PID
```
```powershell
Get-Process              # listar procesos
Stop-Process -Id <id>    # matar proceso
```

Tareas programadas (otro sitio de persistencia):
```cmd
schtasks /query /fo LIST /v        :: ver tareas programadas
schtasks /create ...               :: crear una (necesita permisos)
```

---

## Usuarios y grupos

```cmd
net user                       :: listar usuarios locales
net user <usuario>             :: detalles de un usuario
net localgroup                 :: listar grupos
net localgroup Administrators  :: ver miembros de un grupo
```
```powershell
Get-LocalUser
Get-LocalGroup
Get-LocalGroupMember Administrators
```
Grupos importantes: **Administrators** (control total), **Users**, **Remote Desktop Users** (pueden entrar por RDP).

---

## Variables de entorno

Guardan rutas y config del sistema. La más importante: `%PATH%` (dónde busca Windows los ejecutables).
```cmd
set              :: ver todas (CMD)
echo %PATH%      :: ver una concreta
```
```powershell
Get-ChildItem Env:     # ver todas (PowerShell)
$env:PATH              # ver una concreta
```

---

## Seguridad de Windows

- **SID**: identificador único de cada usuario/grupo (`S-1-5-21-...-RID`). El **RID** final identifica: **500 = Administrador**, 1000+ = usuarios normales.
  ```powershell
  whoami /user                                  # SID del usuario actual
  Get-LocalUser -Name "usuario" | Select Name,SID
  Get-LocalGroup -Name "grupo" | Select SID
  ```
- **ACL/ACE**: listas de permisos. **DACL** = controla acceso; **SACL** = audita.
- **AppLocker / WDAC**: lista blanca de aplicaciones (solo se ejecuta lo aprobado). Candado real.
- **Windows Defender**: AV integrado. Detecta payloads típicos (Metasploit, Mimikatz sin modificar).
  ```powershell
  Get-MpComputerStatus | findstr "True"    # ver qué protecciones están activas
  ```
  Para pentest: hay que ofuscar herramientas o usar exclusiones de carpeta.

---

*Apuntes propios — módulo Windows Fundamentals (HTB Academy).*
