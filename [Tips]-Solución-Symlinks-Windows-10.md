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