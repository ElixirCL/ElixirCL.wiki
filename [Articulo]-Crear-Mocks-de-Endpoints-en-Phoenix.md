Una forma de hacer pruebas es realizando _Mocks_, lo cual es crear respuestas prefabricadas
para estandarizar y simplificar el ambiente de _test_.

Si leemos el [siguiente artículo de flatiron](https://medium.com/flatiron-labs/rolling-your-own-mock-server-for-testing-in-elixir-2cdb5ccdd1a0)
nos entrega una solución que permite desacoplar la forma de hacer pruebas para los endpoints.

Si por ejemplo deseamos realizar llamadas a la [PokeAPI](https://pokeapi.co/), podríamos
utilizar la [biblioteca Mock](https://hexdocs.pm/mock/Mock.html) y "simular" las llamadas
a los endpoints con sus respuestas. El inconveniente es que si por ejemplo usamos
_HTTPoison_ y luego lo cambiamos por _Req_, todas nuestras pruebas deberán ser refactorizadas. Lo cual
no debería ser ya que nuestra aplicación no debería estar acoplada a la biblioteca HTTP usada.

Para evitar este acoplamiento se puede usar una estrategia que simplemente es crear un endpoint falso
que devuelva las respuestas que esperamos. 


## Configurar config/test.exs

Activamos el servidor de pruebas `server: true`.

```elixir
config :practice, PracticeWeb.Endpoint,
  http: [ip: {127, 0, 0, 1}, port: 4002],
  secret_key_base: "KCHiW/R8a/r9E1r1+zQJmHFD470cIv1Muf5x79+r0DAIyYfK98NRDKnpZkA83A3V",
  server: true
```

## Configurar los ambientes en config/*

En el ambiente _testing_ la url será `http://localhost:4002/mocks/pokeapi`
en cambio en los otros ambientes puede ser la url real.

```elixir
# config/test.exs
use Mix.Config
config :pokeapi_client, api_base_url: "http://localhost:4002/mocks/pokeapi"

# config/dev.exs
use Mix.Config
config :pokeapi_client, api_base_url: "https://pokeapi.co/api/v2"

# config/prod.exs
use Mix.Config
config :pokeapi_client, api_base_url: "https://pokeapi.co/api/v2"
```



## Configurar router.ex

Ahora añadimos nuestras rutas que solamente estarán disponibles 
en el ambiente _test_.

```elixir
if Mix.env() == :test do
    scope "/mocks", PracticeWeb do
      pipe_through :api
      get "/pokeapi", Mocks.PokeAPI, :index
    end
end
```

### Importante
El drama de usar `Mix.test()` es que no estará disponible al momento de hacer un release, 
solo nos servirá para hacer pruebas.

Para poder detectar el ambiente en producción se puede realizar el siguiente cambio.

1. Agregar la constante `@env Mix.env()` al inicio de `mix.exs`.

```elixir
defmodule PracticeWeb.Router do
  use PracticeWeb, :router
  @env Mix.env()
...
```

2. Usar la constante en el `if` anterior.

```elixir
if @env == :test do
    scope "/mocks", PracticeWeb do
      pipe_through :api
      scope "/pokeapi" do
        get "/pokemon", Mocks.PokeAPI.Pokemon, :index
      end
    end
end
```

## Crear nuestro controlador de mock

El siguiente controlador devolverá las respuestas
necesarias para realizar nuestras pruebas en el ambiente de _testing_.

```elixir
defmodule PracticeWeb.Mocks.PokeAPI do
    use PracticeWeb, :controller

    def index(conn, params) do
      IO.inspect params
      json(conn, Jason.decode!("""
      {
          "count": 1281,
          "next": "https://pokeapi.co/api/v2/pokemon?offset=5&limit=5",
          "previous": null,
          "results": [
              {
              "name": "bulbasaur",
              "url": "https://pokeapi.co/api/v2/pokemon/1/"
              },
              {
              "name": "ivysaur",
              "url": "https://pokeapi.co/api/v2/pokemon/2/"
              },
              {
              "name": "venusaur",
              "url": "https://pokeapi.co/api/v2/pokemon/3/"
              },
              {
              "name": "charmander",
              "url": "https://pokeapi.co/api/v2/pokemon/4/"
              },
              {
              "name": "charmeleon",
              "url": "https://pokeapi.co/api/v2/pokemon/5/"
              }
          ]
          }
      """))
    end
end
```

## Configurar nuestro cliente

Finalmente tenemos que asegurar que nuestro cliente esté bien configurado
para usar la url asignada según el ambiente.

```elixir
defmodule PokeAPIClient do
  @base_url Application.get_env(:pokeapi_client, :api_base_url)
  ...
end
```
