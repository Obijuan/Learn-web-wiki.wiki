# Log

Mis notas sobre experimentos web y con la wiki

# 2025-04-23

Las wikis siempre me han gustado. Llevo muchísimos años usándolas. En los últimos 10 años he estado usando las wikis de Github. Sin embargo me he enterado hace poco que NO SON VISIBLES POR LOS BUSCADORES. Y estoy es una pena porque entonces la información de la wiki queda oculata a la gente. Yo suelo usar el propio buscador (google) para acceder cualquier información, incluso mía, pero la información contenida en las wikis NO está. Sí que aparecen los enlaces a los repositorios, pero nada más...

Voy a probar a usar páginas estáticas, pero en vez de hacerlas en html, quiero que estén en markdown. La idea es subirlas a github pages... No sé si me terminará de convercer. Para eso he creado este repo. Quiero hacer pruebas

Lo primero que voy a hacer es transformar el repo en una github-page. Hace mucho que no lo hago. Me imagino que habrán cambiado muchas cosas

OK. Ya tengo este repo operativo como github page: https://obijuan.github.io/Learn-web-wiki/
Lo he configurado para que se los ficheros html los lea del directorio /docs
Al principio no funcionaba, porque había seleccionado la carpeta /docs y ahí no había todavía ningún fichero html ni .md

## Jekyll

Voy a hacer algunas pruebas con Jekyll. No me termina de convencer, pero lo voy a probar... Voy a probar con este tema de github: https://github.com/just-the-docs/just-the-docs

Así es como queda: https://just-the-docs.com/

No me gusta que sea un tema "light". Prefiero los Dark... no obstante voy a aprovechar para probar... Quiero aprender el flujo de trabajo

Voy a seguir las instrucción de aquí: https://github.com/just-the-docs/just-the-docs-template

Voy a trabajar directamente con ese template, y luego me lo llevo a Learn-web-wiki....

Me clono el repo en local:

```bash
obijuan@JANEL:~/Develop$ git clone https://github.com/just-the-docs/just-the-docs-template.git
```

Entramos en repo y ejecutamos estos comandos:

```bash
obijuan@JANEL:~/Develop/just-the-docs-template$ sudo bundle install
[sudo] password for obijuan: 
Don't run Bundler as root. Installing your bundle as root will break this application for all non-root users on this machine.
Bundler 2.6.8 is running, but your lockfile was generated with 2.5.9. Installing Bundler 2.5.9 and restarting using that version.
Fetching gem metadata from https://rubygems.org/.
Fetching bundler 2.5.9
Installing bundler 2.5.9
Don't run Bundler as root. Installing your bundle as root will break this application for all non-root users on this machine.
Fetching gem metadata from https://rubygems.org/..........
Fetching csv 3.3.2
Fetching google-protobuf 4.29.3 (x86_64-linux)
Fetching json 2.9.1
Fetching rexml 3.4.0
Fetching ffi 1.17.1 (x86_64-linux-gnu)
Installing csv 3.3.2
Installing json 2.9.1 with native extensions
Installing rexml 3.4.0
Installing google-protobuf 4.29.3 (x86_64-linux)
Installing ffi 1.17.1 (x86_64-linux-gnu)
Fetching sass-embedded 1.83.4 (x86_64-linux-gnu)
Installing sass-embedded 1.83.4 (x86_64-linux-gnu)
Fetching jekyll-sass-converter 3.0.0
Installing jekyll-sass-converter 3.0.0
Fetching jekyll-include-cache 0.2.1
Installing jekyll-include-cache 0.2.1
Fetching just-the-docs 0.10.1
Installing just-the-docs 0.10.1
Bundle complete! 2 Gemfile dependencies, 38 gems now installed.
Use `bundle info [gemname]` to see where a bundled gem is installed.
obijuan@JANEL:~/Develop/just-the-docs-template$ 
```

Lo ejecuto como root porque sino da un error de permisos... seguramente tenga algo mal intalado con el bundle este... Seguimos

```bash
obijuan@JANEL:~/Develop/just-the-docs-template$ bundle exec jekyll serve
Configuration file: /home/obijuan/Develop/just-the-docs-template/_config.yml
            Source: /home/obijuan/Develop/just-the-docs-template
       Destination: /home/obijuan/Develop/just-the-docs-template/_site
 Incremental build: disabled. Enable with --incremental
      Generating... 
[...]
Run in verbose mode to see all warnings.
                    done in 0.244 seconds.
 Auto-regeneration: enabled for '/home/obijuan/Develop/just-the-docs-template'
    Server address: http://127.0.0.1:4000
  Server running... press ctrl-c to stop.
```

Se lanza el servidor. Lo vemos con un navegador:

Esto es lo que obtenemos:

![](https://github.com/Obijuan/Learn-web-wiki/blob/main/wiki/Log/Images/2025-04-23_Initial.png)   

El tema es claro, pero la cosa no está mal... Voy a ver cómo puedo hacer para añadir y modificar cosas

Edito el fichero **index.md**, y escribo markdown normal. Parece la que la cosa funciona

![](https://github.com/Obijuan/Learn-web-wiki/blob/main/wiki/Log/Images/2025-04-23_Ej02-Home-modificado.png)  

He probado a poner una imagen. Todo bien, al menos en local... En el markdown no meto la url, sino directametne el fichero con la imagen

```md
[...]
![](Obijuan.png)
[...]
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-web-wiki/blob/main/wiki/Log/Images/2025-04-23_Ej03-Home-obijuan.png)  

Estoy leyendo esta documentación para aprender a manejar Just-the-docs: https://just-the-docs.github.io/just-the-docs/  
Reconozco que cada vez me está gustando más...

¡Vaaamos!! He encontrado cómo cambiar a modo **DARK**!!! Es más... en la demo se puede poner un botón para cambiar el tema a light..

![](https://github.com/Obijuan/Learn-web-wiki/blob/main/wiki/Log/Images/2025-04-23_Ej04-Home-dark.png)  

Esto se consigue cambiando el fichero _config.yml:

```yml
title: Learn-web-wiki
description: Probando Jekyll y el tema just-the-docs-template
theme: just-the-docs

url: https://obijuan.github.io/Learn-web-wiki/

# Quitar/poner el buscador true/false
search_enabled: false

# Poner una nota a pie de página
footer_content: "By Obijuan. Probando..."

# CAMBIAR EL COLOR DEL TEMA!!!! light/dark
color_scheme: dark
```

Bueno... me gusta... me lo quedo... Voy a ir probándolo poco a poco. El siguiente paso es probarlo en Remoto. Hasta ahora lo he probado directamente desde el repo clonaro (el template) en local... Voy a seguir las instrucciones para hacer que se vea en remoto. A ver qué pasa...

Lo voy a meter en el repo de esta wiki: Learn-web-wiki

# 2025-04-24

Es el momento de subir de meter just-the-docs en este repo. Sigo las instrucciónes del Readme de aquí: https://github.com/just-the-docs/just-the-docs-template?tab=readme-ov-file#hosting-your-docs-from-an-existing-project-repo

* Añado el fichero `.github/workflows/pages.yml`  
* Copio los ficheros en `docs`

Así es como tengo la estructura:

```bash
obijuan@JANEL:~/Develop/Learn-web-wiki$ tree
.
├── docs
│   ├── _config.yml
│   ├── Gemfile
│   ├── Gemfile.lock
│   ├── test.html
│   ├── index.md
│   ├── Obijuan.png
│   └── pagina.md
├── README.md
└── wiki
    └── Log
        └── Images
            ├── 2025-04-23_Ej02-Home-modificado.png
            ├── 2025-04-23_Ej03-Home-obijuan.png
            ├── 2025-04-23_Ej04-Home-dark.png
            └── 2025-04-23_Initial.png

5 directories, 12 files
obijuan@JANEL:~/Develop/Learn-web-wiki$
```

Ahora ejecutamos: `bundle exec jekyll serve`. Se lanza el servidor y vemos perfectamente la página en el navegador
Ahora modifico `.github/workflows/pages.yml` según lo que indican en la documentación, para que la página se genere en el directorio docs y luego se suba

Parece que está todo listo... pues nada... vamos a subirlo todo... a ver qué pasa...
Se está ejecutando el workflow... se supone que está generando la web...
Ha terminado con éxito. Esta es la action en cuestión:

![](https://github.com/Obijuan/Learn-web-wiki/blob/main/wiki/Log/Images/2025-04-24_Ej01-github-actions.png) 

Ahora me conecto a la página nueva: https://obijuan.github.io/Learn-web-wiki/

Siiiiii!!!! ya está operativa!!! Vaaaamos!!!!!

![](https://github.com/Obijuan/Learn-web-wiki/blob/main/wiki/Log/Images/2025-04-24_Ej02-web.png)  

Me gusta!!!! Ahora voy a hacer pruebas, primero en local y luego subo
Listo... ya tengo el flujo de trabajo más o menos controlado

## obijuan.github.io

Es el momento de llevarlo a mi página principal
Lo primero que hago es crear el directorio doc, y mover lo que tengo ahora a esa página
Ahora me muevo el template de just-the-docs... 
Al hacer el commit sale un error! Voy a hacer cambios en la web para que todo se estabilice... y hacer más pruebas

Joder... sigue petando....

```
Error:  Logging at level: debug Configuration file: /github/workspace/./docs/_config.yml Theme: just-the-docs github-pages 232 | Error: The just-the-docs theme could not be found. 
```
Por algún extraño motivo el workflow que se ejecuta es diferentes! ¿Qué está pasando?

He encontrado un bug... como el repo es antiguo, la rama principal es master... y en el workflow está especificado main
Lo he cambiado pero sigue sin funcionar... pero yo creo que los tiros van por ahí...
He cambiado la rama a **main**. He hecho un cambio a ver qué pasa...

Siiiiiiiiiiiiiii!!! Joder... ya funciona!!!!!!

Me conecto a https://obijuan.github.io/ y sale la página nueva, la misma que tenía en Learn-web-wiki... Ahora ya la puedo cambiar, pero en markdown!!

Cada vez que hago un push en el repo, se activan dos workflow... el de just-doc y el de jekyll (que falla)... pero la web funciona... No tengo claro cuál es el problema, pero de momento todo funciona

# 2026-08-25

Para hacer tutoriales como si fuesen wikis voy a probar otra herramienta: Docsify. Voy a seguir las instrucciones que se indican aquí:
https://docsify.js.org/#/?id=docsify

Voy a crear un repositorio nuevo, llamado **Tutorial-Siliwiz**. Voy a hacer pruebas, y si me convence pongo ahí el markdown del tutorial actual

Estoy siguiendo las instrucciones del quick start: https://docsify.js.org/#/quickstart. Indican que se instale docsify a través de npm... pero no me apetece ahora actualizar npm... Voy a intentar hacer "a pelo", que según indican en la documentación, es posible 

Joder... pues es verdad que ha sido muy muy fácil!! Ya lo tengo! https://obijuan.github.io/Tutorial-Siliwiz

La solución en principio está bien... y la página me convence... PERO claro, tiene un problema. Se renderiza en el navegador. Los bots no leen la información... sólo el html que invoca programas javascript... Hay que buscar otra solución...

## mdbook

Voy a probar mdbook:

https://rust-lang.github.io/mdBook/index.html

Listo! Ya lo tengo:  https://obijuan.github.io/Tutorial-Siliwiz

La verdad es que no está nada mal... es sencillo de utilizar y queda bastante bien. Me gusta mucho, además, que esté hecho con rust

# Jueves, 27-Agosto-2026

Me convence mucho mdbook!!. Voy a migrar el tutorial de Magic desde su Log hasta la nueva wiki, y voy a aprovechar para documentar el flujo de trabajo para hacerlo cada vez más rápido

* Log original: https://github.com/Obijuan/Learn-open-silicon/wiki/Log
* Tutorial de destino: Tutorial de Magic, en github

Voy a recopilar los pasos

1. Tener instalado mdbook. https://rust-lang.github.io/mdBook/index.html
2. Crear el repositorio donde estará el tutorial: Tutorial de Magic
3. Clonar el repositorio localmente
4. Inicializar mdbook: `mdbook init`
```
obijuan@JANEL:~/Develop/Tutorial-Magic$ mdbook init
```
5. Lanzar el servidor y abrilo en el navegador: `mdbook serve --open`
6. Modificar SUMMARY.md para incorporar la introducción
```md
# Summary

[Introduccion](01-intro.md)

```
8. Configurar github pages
9. En la configuracion seleccionar configuracion de mdbook
  Esto crea el fichero de las github actions para mdbook
10. Añadir la URL en la página de github

Con todo esto ya tenemos una página básica para empezar la documentación!


