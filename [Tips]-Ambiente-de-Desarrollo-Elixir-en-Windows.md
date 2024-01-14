Instalación de Elixir y Erlang en Windows (10 o superior) además de otras herramientas de apoyo para la elaboración de software.

Elixir se puede utilizar con _WSL_ (Entorno de Linux en Windows), pero esto nos limita solo a compilar aplicaciones para entornos Linux. Al utilizar Scoop y Msys2 podemos compilar para ambientes Windows.

Para esto utilizaremos las siguientes herramientas:

- Scoop: https://scoop.sh/ (Instalación de Software, similar Homebrew de MacOS o Linux)
- Msys2: https://www.msys2.org/ (Entorno de herramientas Unix para Windows)
- Git: https://git-scm.com/ (Gestión de Versiones)
- Vscode: https://code.visualstudio.com/ (Editor de Código)
- Dbeaver: https://dbeaver.io/ (Gestión de Base de Datos)
- PostgreSQL: https://www.postgresql.org/ (Base de Datos Recomendada)
- NodeJS: https://nodejs.org/en (Javascript en servidor. Algunas herramientas lo requieren)

## Instalación de Scoop y Herramientas

Primero debemos instalar Scoop utilizando _Powershell_ 5.1 o superior (Nivel usuario).
Ejecutar los siguientes comandos:

    Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
    Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression


Para esto instalamos primero _Erlang_ y luego _Elixir_.
Nos Aseguramos de instalar una versión específica para evitar
posibles conflictos, ya que siempre instalará la última versión disponible, 
pero muchas bibliotecas todavía no estarán probadas y adaptadas para esa versión.

En este caso instalamos Elixir 1.14 y Erlang OTP 24

Para elegir la versión pueden revisar:

- Versiones de Erlang: https://erlang.org/download/otp_versions_tree_app_vsns.html
- Versiones de Elixir: https://repo.hex.pm/builds/elixir/builds.txt

```powershell
scoop install erlang@24.3.4.15
scoop install elixir@1.14.5-otp-24
```
- https://elixirforum.com/t/consistent-elixir-error-when-installing-v1-14-3-with-erlang-v24-or-v25/53564/6

Luego instalamos las herramientas adicionales

```powershell
scoop bucket add extras
scoop install git
scoop install msys2
scoop install dbeaver
scoop install postgresql
scoop install vscode
scoop install nodejs
```

## Configuración de Msys2

Al iniciar msys2 nos creará una configuración inicial, 
debemos luego modificar el archivo `.bashrc`.

El archivo estará en la siguiente ruta:

```text
C:\Users\<Usuario>\scoop\apps\msys2\current\home\<Usuario>
```

El siguiente contenido fue escrito al final del archivo **.bashrc**, 
(Reemplazar `<User>` por el Nombre del Usuario).

```sh
DOCUMENTS="/c/Users/<User>/"
DEV="/c/Users/<User>/Developer"

alias dev="cd $DEV"
alias docs="cd $DOCUMENTS"

# Scoop + Elixir + VsCode
PATH="/c/Users/<User>/scoop/shims":"/c/Users/<User>/scoop/apps/elixir/current/bin":"/c/Users/<User>/scoop/apps/vscode/current/bin":$PATH
```

### Instalación de Herramientas Adicionales

Las siguientes herramientas son opcionales, pero recomendadas si se quiere compilar aplicaciones de escritorio con Elixir Desktop para Windows.

Abrir una terminal de Msys2 y ejecutar los siguientes comandos:

```sh
pacman -Syu
pacman -S --noconfirm pacman-mirrors pkg-config
pacman -S --noconfirm --needed base-devel autoconf automake make libtool mingw-w64-x86_64-toolchain mingw-w64-x86_64-openssl mingw-w64-x86_64-libtool
```
- https://github.com/elixir-desktop/desktop/blob/main/guides/getting_started.md

### Configuración en Variables de Entorno de Windows

Para poder acceder a las herramientas instaladas por Msys2 se puede configurar la variable de entorno _PATH_
de Windows, con el directorio bin de msys2.

`C:\Users\<Usuario>\scoop\apps\msys2\current\usr\bin`

![Variables de Entorno](https://github.com/ElixirCL/ElixirCL/assets/292738/7b51ee1d-9d84-4a0d-91a1-f3a41344871d)


## PostgreSQL

Se puede crear un script pequeño para iniciar la base de datos y luego crear un acceso directo en el escritorio
para iniciarla facilmente.

Crear un archivo llamado `start.cmd` en el directorio
`C:\Users\<User>\scoop\apps\postgresql\current\bin`

```batch
pg_ctl start
```

## Solución de Symlinks

Al momento de iniciar el comando `mix phx.server` si no tenemos los permisos adecuados nos saldrá un mensaje similar a:


    [warning] Phoenix is unable to create symlinks. Phoenix's code reloader will run considerably faster if 
    symlinks are allowed. On Windows, the lack of symlinks may even cause empty assets to be served. 
    Luckily, you can address this issue by starting your Windows 
    terminal at least once with "Run as Administrator" and then running your Phoenix application.

El comando recomienda iniciar una terminal de `cmd` en modo administrador y correr el comando.

Si bien esto solucionaría el problema temporalmente, no nos da una solución definitiva y que nos
sirva para otras terminales como [msys2](https://www.msys2.org/).

Para tener una solución definitiva debemos dar permisos de creación de symlinks a nuestro usuario.

Primero Debemos Abrir la aplicación "Directiva de Seguridad Local" y añadir nuestro usuario
para tener autorización de crear vínculos simbólicos

![Directiva de Seguridad Local](https://github.com/ElixirCL/ElixirCL/assets/292738/fae98d64-698b-4e97-8c44-7887cb72f534)

Y luego activar el modo desarrollador en Windows para nuestro Usuario.

![Modo Desarollador](https://github.com/ElixirCL/ElixirCL/assets/292738/f8b5e4ee-8b25-4d0d-ab2e-cfafbf4bb813)

Una vez cambiado los permisos podemos refrescar las políticas con el comando


```
gpupdate /force
```

Y reiniciar nuestro equipo para poder ejecutar Phoenix sin problemas.

- https://portal.perforce.com/s/article/3472
- https://gist.github.com/huenisys/1efb64e57c37cfab7054c65702588fce

## Configuración de VSCode

Para ver una configuración recomendada se puede ver la sección
[Configuración de Editores para Elixir](https://github.com/ElixirCL/ElixirCL/wiki/%5BTips%5D-Configurando-tu-Editor-para-Elixir#visual-studio-code).

También sería bueno configurar msys2 como terminal predeterminada

https://gist.github.com/dhkatz/106891324c9624074a84d11e2691144b

**settings.json**

```json
    "terminal.integrated.defaultProfile.windows": "msys2",
    "terminal.integrated.profiles.windows": {
        "msys2": {
            "path": "C:\\Users\\<MiUsuario>\\scoop\\apps\\msys2\\current\\usr\\bin\\bash.exe",
            "args": ["--login", "-i"],
            "env": {
                "MSYSTEM": "MINGW64",
                "CHERE_INVOKING": "1",
                "MSYS2_PATH_TYPE": "inherit"
            }
        }
    }
```

## Configuración de Git

Adicionalmente se recomienda iniciar el ssh-agent al iniciar msys2 para git.
añadir lo siguiente al final del archivo `.bashrc`

```bash
env=~/.ssh/agent.env

agent_load_env () { test -f "$env" && . "$env" >| /dev/null ; }

agent_start () {
    (umask 077; ssh-agent >| "$env")
    . "$env" >| /dev/null ; }

agent_load_env

# agent_run_state: 0=agent running w/ key; 1=agent w/o key; 2=agent not running
agent_run_state=$(ssh-add -l >| /dev/null 2>&1; echo $?)

if [ ! "$SSH_AUTH_SOCK" ] || [ $agent_run_state = 2 ]; then
    agent_start
    ssh-add
elif [ "$SSH_AUTH_SOCK" ] && [ $agent_run_state = 1 ]; then
    ssh-add
fi

unset env
```