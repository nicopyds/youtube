----

Hola amigos, ¿que tal todo?

Bienvenidos a un nuevo video.

En el vídeo de hoy vamos a hablar sobre `uv`: la herramienta escrita en Rust que te permite
gestionar tus proyectos de Python.

Empecemos.

----
Lo primero que vas a hacer es instalar la herramienta de `uv`.

Hay muchas formas de hacerlo dependiendo del sistema operativo que tienes. 

La forma más fácil es ir a la página de [astral](https://docs.astral.sh/ruff/) y mirar
los tutoriales.

Yo tengo un mac y uso homebrew por este motivo el comando que tengo que ejecutar es:

```bash
brew install uv
```

También lo puedes instalar con `pip` si ya tienes Python en la máquina.

Una vez que lo hemos instalado, comprobamos la versión que tenemos: 

```bash
uv --version
```

Ahora que tenemos uv, podemos empezar a utilizarlo. 

`uv` desde que ha aparecido se ha convertido en una herramienta imprescindible para 
gestionar los proyectos de Python dado que de golpe y porrazo ha resuelto muchos problemas.

Antes de `uv` para gestionar un proyecto de Python tenías que utilizar un montón de 
herramientas diferentes. 

Teníamos:
1. `pip` para instalar los paquetes de python.
2. `venv` para crear los entornos virtuales. 
3. `setup` para crear distribuibles y paquetizar tus aplicaciones.
4. Al mismo tiempo teníamos `poetry` que servía gestionar los paquetes y dependencias. 
5. Luego llegó `conda` y metió más herramientas, porque conda era un gestor de paquetes,
se podían crear entornos virtuales y también instalar binarios a tu sistema.
Pero añadía los `yaml` en medio junto con una resolución de dependencias extremadamente 
lenta. Tampoco ayudó mucho el hecho de que anaconda está muy enfocada al mundo de 
los datos y presentaba problemas en otros proyectos.

Con todo lo de antes, lo que quiero decir es que el ecosistema estaba muy fragmentado.

Pues bien, `uv` busca ser el reemplaza de todas estas herramientas, bueno casi todas.

Vamos a aprender a utilizarlo.

Primero vamos a usar el siguiente comando permite crear un nuevo proyecto.
Para este proyecto vamos a usar `Python 3.15` como la versión base.

Ojo, que si ya tienes python 3.15 instalado en la máquina, uv va a utilizar esta versión
y en caso contrario lo va a instalar.

```bash
uv init <demo> --python 3.15
```

Además, podemos ver como `uv` ha creado todo una estructura de ficheros y carpetas para
nuestro proyecto, entre los cuales tenemos un src/ donde vivirá nuestra aplicación.

```text
nicolaepopescul@MacBook-Pro-M1-Pro-de-Nico code_013_uv % tree -all demo
demo
├── .python-version
├── pyproject.toml
├── README.md
└── src
    └── demo
        └── __init__.py

3 directories, 4 files
```

Otros dos ficheros importantes son `.python-version`, donde especificamos la versión 
de Python que vamos a utilizar en el proyecto, y `pyproject.toml`, que es el estándar 
de Python para gestionar los metadatos y la configuración del proyecto.

Como vimos en el último vídeo, `pyproject.toml` también nos permite configurar 
herramientas como `ruff` o `black` y, en general, centralizar buena parte de la 
configuración relacionada con el desarrollo, el empaquetado y el proceso de build del 
proyecto.
 
```text
[project]
name = "demo"
version = "0.1.0"
description = "Add your description here"
readme = "README.md"
authors = [
    { name = "nicopyds", email = "nicopyds@gmail.com" }
]
requires-python = ">=3.15"
dependencies = []

[project.scripts]
python-test = "demo:main"

[build-system]
requires = ["uv_build>=0.13.9,<0.14.0"]
build-backend = "uv_build"
```

----

Ahora veamos como podemos empezar a instalar librerías y gestionar nuestras dependencias
con `uv`.

Usamos el comando de para instalar pandas en nuestro proyecto.

```bash
uv add pandas==2.3
```

Si lo ejecutamos por primera vez, `uv` va a crear un entorno virtual dentro del
directorio de nuestro proyecto llamado `.venv` y luego instalará nuestras dependencias. 

```text
nicolaepopescul@MacBook-Pro-M1-Pro-de-Nico python_test % uv add pandas==2.3
Using CPython 3.13.8
Creating virtual environment at: .venv
Resolved 6 packages in 244ms
      Built python-test @ file:///Users/nicolaepopescul/code/youtube/code/code_013_uv/python_test
Prepared 3 packages in 552ms
Installed 6 packages in 55ms
 + numpy==2.5.5
 + pandas==2.3.0
 + python-dateutil==4.0.0
 + python-test==0.1.0 (from file:///Users/nicolaepopescul/code/youtube/code/code_013_uv/python_test)
 + pytz==2026.6
 + tzdata==2026.6
```

Una cosa muy interesante de uv, es que añade a nuestro `pyproject.toml` únicamente los
paquetes principales como dependencias. 

Es decir, pandas tiene como dependencia numpy, pero en nuestro .toml únicamente aparece
pandas. Esto hace que el listado de paquetes sea muy corto y ligero. 

Vamos ahora a instalar otro paquete, por ejemplo flask

```bash
uv add flask
```

Si miramos ahora nuestro .toml veremos que tenemos dos principales dependencias.

```text
[project]
name = "demo"
version = "0.1.0"
description = "Add your description here"
readme = "README.md"
authors = [
    { name = "nicopyds", email = "nicopyds@gmail.com" }
]
requires-python = ">=3.15"
dependencies = [
    "fastapi>=0.165.0",
    "pandas>=3.1.1",
]

[project.scripts]
demo = "demo:main"

[build-system]
requires = ["uv_build>=0.13.9,<0.14.0"]
build-backend = "uv_build"
```

Ahora bien, otro comando muy interesante es:

```bash
uv tree
```

Este comando nos muestra el árbol de dependencias que tenemos en nuestro proyecto.
Aquí podemos ver como fastapi y pandas son las principales librerías y el resto son
dependencias y subdependecias.

```text
demo v0.1.0
├── flask v3.1.3
│   ├── blinker v1.9.0
│   ├── click v8.5.1
│   ├── itsdangerous v2.2.0
│   ├── jinja2 v3.1.6
│   │   └── markupsafe v3.0.4
│   ├── markupsafe v3.0.4
│   └── werkzeug v3.1.9
│       └── markupsafe v3.0.4
└── pandas v3.1.1
    ├── numpy v2.5.5
    └── python-dateutil v4.0.0
        └── tzdata v2026.6
```

Si queremos desinstalar algún paquete e instalar otro, podemos hacerlo de la siguiente manera.

```bash
uv remove flask pandas
uv add fastapi polars==1.0 pandas
```

```text
Resolved 17 packages in 8ms
demo v0.1.0
├── fastapi v0.165.0
│   ├── annotated-doc v0.0.7
│   ├── anyio v4.16.0
│   │   └── idna v3.20
│   ├── opentelemetry-api v1.45.2
│   │   └── typing-extensions v4.16.0
│   ├── pydantic v2.14.4
│   │   ├── annotated-types v0.8.0
│   │   ├── pydantic-core v2.50.5
│   │   │   └── typing-extensions v4.16.0
│   │   ├── typing-extensions v4.16.0
│   │   └── typing-inspection v0.4.5
│   │       └── typing-extensions v4.16.0
│   ├── starlette v1.10.0
│   │   └── anyio v4.16.0 (*)
│   ├── typing-extensions v4.16.0
│   └── typing-inspection v0.4.5 (*)
├── pandas v3.1.1
│   ├── numpy v2.5.5
│   └── python-dateutil v4.0.0
│       └── tzdata v2026.6
└── polars v1.0.0
(*) Package tree already displayed
```
----

Otro fichero que aparece una vez que declaramos nuestra primera dependencia es el fichero
`uv.lock` que contiene toda la información sobre las versiones instaladas, 
así como el hash y el tamaño de los archivos. Esto ayuda mucho a uv de cara a la 
reproducibilidad.

```bash
uv lock
```

Uv lock se encarga de resolver dependencias y de actualizar los ficheros `.lock` si 
hiciera falta.

Vamos a añadir otro paquete a nuestra proyecto, en este caso será `flask`.

```bash
uv add flask
```

----

Ahora, vamos a borrar el entorno virtual que teníamos antes y vamos a introducir el
comando de `uv sync`.

```bash
uv sync
```

```text
nicolaepopescul@MacBook-Pro-M1-Pro-de-Nico python_test % uv sync
Using CPython 3.13.8
Creating virtual environment at: .venv
Resolved 7 packages in 9ms
Installed 7 packages in 52ms
 + numpy==2.5.5
 + pandas==2.3.0
 + python-dateutil==4.0.0
 + python-test==0.1.0 (from file:///Users/nicolaepopescul/code/youtube/code/code_013_uv/python_test)
 + pytz==2026.6
 + tinygrad==0.14.0
 + tzdata==2026.6
```

Fijaos como en cuestión de segundos, se ha creado un entorno virtual y se han instalado
todas las librerías necesarias.

Ojo, que si no tuvieramos Python instalado, uv también lo hubiera instalado.

Si queremos lanzar un script o bien lanzar nuestra aplicación, podemos utilizar el 
comando: 

```bash
uv run python-test
```

----

Esto es todo por hoy. Si os ha gustado el vídeo no os olvidéis de suscribirse y darle
al like. Esto ayuda mucho al canal.

Si conocen a alguien que puede encontrar útil este video, compartidlo con ellos.

Si os queda alguna duda o sugerencia, poned un comentario y yo intentaré contestarla
cuanto antes.

Cuidaros mucho y nos vemos pronto.

Ciao.

