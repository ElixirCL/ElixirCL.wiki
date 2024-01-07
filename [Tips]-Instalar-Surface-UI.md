[Surface UI](https://surface-ui.org/) es una extensión a LiveView que permite tener convenciones
de frameworks como React y Vue.js en LiveView.

- https://surface-ui.org/

## Instalación

Debido a que requiere una versión específica de Phoenix y LiveView puede que no sea compatible
con las últimas versiones de LiveView.

La última versión (hasta el momento de escribir este texto) es la `0.11.1` que necesita de LiveView `0.19`

https://github.com/surface-ui/surface/blob/v0.11.1/mix.exs#L36

En la instalación de Phoenix nos recomiendan el siguiente comando

```shell
$ mix archive.install hex phx_new
```

Sin embargo esto no nos permite seleccionar la versión de Phoenix apropiada para la compatibilidad con Surface.

Para asegurar la compatibilidad con Surface debemos instalar la versión específica que sea compatible.

En el caso de la versión 0.11 es la phx_new 1.7.7

Para saber que versión tenemos, debemos usar el parámetro `-v`

```shell
$ mix phx.new -v
```

Si no tenemos una versión compatible debemos desinstalar el comando phx.new 

```shell
$ mix archive.uninstall phx_new
```

Luego instalar el comando, pero esta vez pasando la versión que necesitamos

Ejemplo

```shell
$ mix archive.install hex phx_new VERSION
```

```shell
$ mix archive.install hex phx_new 1.7.7
```

De esta forma tendremos una versión compatible de Phoenix con Surface.
Ahora solo quedaría la instalación tradicional de surface añadiéndolo al `mix.exs` y ejecutando `mix surface.init --catalogue`

## Solución de Problemas

Si al momento de ejecutar el comando inicial da muchos mensajes de error. Lo ideal es tener las bases de datos y migraciones funcionando 
(si es que se uso una base de datos).

Antes de usar `mix surface.init` verificar que se haya realizado `mix ecto.setup` antes y se pueda ejecutar sin problemas el comando `mix phx.server`

## Tabla de Versiones
|Surface|LiveView|phx.new|Elixir (Recomendado)|OTP (Recomendado)|
|---|---|---|---|---|
|main|0.20|1.7.10|1.15|25|
|0.11.x|0.19|1.7.7|1.14.5|24|