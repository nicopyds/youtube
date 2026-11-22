----

Hola amigos, ¿que tal todo?

Bienvenidos a un nuevo video.

En el vídeo de hoy vamos a hablar sobre `uv`: la herramienta escrita en Rust que te permite
gestionar tus proyectos de Python.

Empecemos.

----

Lo primero que vas a hacer es ir a la página de astral e instalar la herramienta de uv.

Hay muchas formas de hacerlo dependiendo del sistema operativo que tienes. 

Yo tengo un mac y uso homebrew por este motivo el comando que tengo que ejecutar es:

```bash
brew install uv
```

Si no quieres ejecutar esto, mira el comando que te ofrece astral.

Una vez que lo hemos instalado, compbrobamos la versión que tenemos: 

```bash
uv --version
```

Ahora que tenemos uv, podemos empezar a utilizarlo para configurar un proyecto de Python.

El siguiente comando permite crear un nuevo proyecto en uv y de paso instalar la versión
de `Python 3.15` para este proyecto en concreto.

```bash
uv init <python_test> --python 3.15
```

Además, podemos ver como `uv` ha creado todo una estructura de ficheros y carpetas para
nuestro proyecto, en los cuales tenemos un src/ donde vivirá nuestra aplicación.

```text
nicolaepopescul@MacBook-Pro-M1-Pro-de-Nico code_013_uv % tree -all python_test
python_test
├── .python-version
├── pyproject.toml
├── README.md
└── src
    └── python_test
        └── __init__.py

3 directories, 4 files
```

Otros dos ficheros importantes son .python-version donde se especifica por uv la versión
de Python que vamos a usar en el proyecto y también vamos a tener el fichero 
`pyproject.toml` que es la forma estándar para gestionar metadatos del proyecto.

`pyproject.toml` como vimos en el último vídeo, ayuda a configurar las herramientas como
`ruff`, `black` y en general nos ayuda con nuestro proceso de build
 
```text
[project]
name = "python-test"
version = "0.1.0"
description = "Add your description here"
readme = "README.md"
authors = [
    { name = "nicopyds", email = "nicopyds@gmail.com" }
]
requires-python = ">=3.15"
dependencies = []

[project.scripts]
python-test = "python_test:main"

[build-system]
requires = ["uv_build>=0.13.9,<0.14.0"]
build-backend = "uv_build"
```

----

Ahora veamos como podemos empezar a instalar librerías y gestionar nuestras dependencias
con `uv`.

Usamos el comando de:

```bash
uv add pandas==2.3
```

Si lo ejecutamos esto por primera vez, `uv` va a crear un entorno virtual dentro del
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

----

Otro fichero que aparece una vez que declaramos nuestra primera dependencia es el fichero
`uv.lock` que contiene toda la información sobre las versiones instaladas, 
así como el hash y el tamaño de los archivos. Esto ayuda mucho a uv de cara a la 
reproducibilidad.

Otra comando muy relevante en `uv lock` que permite resolver dependencias 

```bash
uv lock
```

Uv lock se encarga de resolver dependencias y de actualizar los ficheros `.lock` si 
hiciera falta.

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

