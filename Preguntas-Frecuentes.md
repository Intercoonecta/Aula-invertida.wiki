Bienvenidos y bienvenidas a la wiki del Aula-invertida!

Esta página enumera algunas de las preguntas más frecuentes que han surgido desde el lanzamiento del Aula Invertida. Esto incluye preguntas sobre conda, Jupyter, github, R y python. 

### Conda

### Jupyter

* <details>
  <summary> Pregunta ? </summary>
  <p>
  Respuesta
  
  [Fuente](https://intercoonectaaulavirtual.aecid.es/mod/forum/discuss.php?d=16710) 
  </p>
  </details>

* <details>
  <summary> Pregunta ? </summary>
  <p>
  Respuesta
  
  [Fuente](https://intercoonectaaulavirtual.aecid.es/mod/forum/discuss.php?d=16616) 
  </p>
  </details>

* 
Aclarado todo entonces, tal vez se me confunde un poco la relación entre todas las aplicaciones y programas (JupyterLab, jupyter notebook, CONDA, miniconda, anaconda) por no haberlo trabajado antes. La instalación del Jupyter lab la hice según lo que está cargado aquí https://github.com/Intercoonecta/Aula-invertida/blob/main/Intro%20a%20Jupyter/instalacion-jlab-conda.md , aunque en la sección "Crear entorno conda para JupyterLab" que dice "En la terminal donde instalaste miniconnda, corre este comando de conda create para crear el entorno: conda create --yes -n jupyterlab -c conda-forge python=3.10 jupyterlab jupyterlab-language-pack-es-ES nb_conda_kernels pandas matplotlib-base", puse ese comando en la ventana de "Anaconda Powershell Prompt", calculo que esa era la terminal que se mencionaba antes.
Imagen de Denisse Fierro Arcos
En respuesta a Jesica Paz
Re: dudas plataforma y activación de librería
de [Denisse Fierro Arcos](https://intercoonectaaulavirtual.aecid.es/user/view.php?id=14997&course=727) - jueves, 1 de diciembre de 2022, 03:18
Abajo incluyo algo de información sobre la relación de las aplicaciones que usamos aquí:
- Conda: es un administrador de librerías de Python y otros lenguajes de programación. Tiene más de 7000 librerías disponibles. También ayuda a crear y administrar entornos de trabajo (algo similar a una carpeta que contiene todos los archivos relacionados a un proyecto en específicos, desde los paquetes usados, el código que desarrollas y cualquier archivo producido por tu código).
- Anaconda: es una manera de distribuir Python y R, así como librerías enfocadas en análisis de datos y machine learning. Anaconda viene con aproximadamente 150 librerías e incluye a Conda (administrador de paquetes).
- Miniconda: es una versión más pequeña de Anaconda. Viene con Python o R, Conda, pero con menos librerías que Anaconda.
- Jupyter Notebook: es una plataforma que permite desarrollar código de manera interactiva. Pemite no solo incluir código, pero también texto que explique cada sección de código.
- JupyterLab: es una versión mejorada de Jupyter Notebook porque te permite usar varios lenguajes de programación, incluyendo Python, R y Julia.
Espero que esta explicación corta ayuda a entender mejor la relación entre todas las herramientas que estamos utilizando en este taller.

https://intercoonectaaulavirtual.aecid.es/mod/forum/discuss.php?d=16615

### R

* <details>
  <summary> En la sección 8 de Análisis de datos, al escribir el comando para guardar el gráfico no me lo permite, y me devuelve un error que dice: "can only copy from 'windows' devices”. El comando que estoy usando es el siguiente: `savePlot(filename="Figura_1.png", type="png")` </summary>
  <p>

  Generar la figura en una ventana independiente (de RStudio). Esto se puede hacer con window() o X11() en windows (quartz() en MACOS) antes de enviar el código para crear la figura. Ahí debe funcionar `savePlot()`.

  [Fuente](https://intercoonectaaulavirtual.aecid.es/mod/forum/discuss.php?d=16687) 
  </p>
  </details>

* <details>
  <summary> Pregunta ? </summary>
  <p>
  Respuesta
  
  [Fuente](https://intercoonectaaulavirtual.aecid.es/mod/forum/discuss.php?d=16684) 
  </p>
  </details>

* <details>
  <summary> Pregunta ? </summary>
  <p>
  Respuesta
  
  [Fuente](https://intercoonectaaulavirtual.aecid.es/mod/forum/discuss.php?d=16598) 
  </p>
  </details>

* <details>
  <summary> Pregunta ? </summary>
  <p>
  Respuesta
  
  [Fuente](https://intercoonectaaulavirtual.aecid.es/mod/forum/discuss.php?d=16599) 
  </p>
  </details>

### Python

* <details>
  <summary> Donde puedo encontrar el archivo ERA5_Coarse.nc? </summary>
  <p>
  
  El archivo de netcdf ERA5_Coarse.nc ya ha sido agregado al [repositorio Github](https://github.com/Intercoonecta/Aula-invertida/tree/main/Intro-a-Python).  Se puede bajar directamente en este [enlace](https://github.com/Intercoonecta/Aula-invertida/raw/main/Intro-a-Python/ERA5_Coarse.nc).  El archivo ahora disponible en el repositorio es muchísimo más ligero que el original de 784 MB. Es apenas de 20 MB. Luego de bajarlo, pónganlo en la misma carpeta "Intro a Python" del tutorial de Python, junto a los notebooks.

  [Fuente 1](https://intercoonectaaulavirtual.aecid.es/mod/forum/discuss.php?d=16617) 
  [Fuente 2](https://intercoonectaaulavirtual.aecid.es/mod/forum/discuss.php?d=16615) 
  </p>
  </details>

* <details>
  <summary> Cómo agregar la libreria netCDF4? </summary>
  <p>
  
  Si se instaló miniconda, se pueden seguir estos pasos: 
  * Se hace click en Anaconda. 
  * En el menú principal se selecciona "Environments" 
  * En "Search Packages" se busca netCDF4 y se selecciona para instalar
  * Después de eso se reinicia Jupyter y listo. 
  
  <br>
  Así se puede instalar cualquier librería que no este instalada en miniconda. Anaconda es mucho más pesado pero ya están estas librerías instaladas automáticamente.

  [Fuente](https://intercoonectaaulavirtual.aecid.es/mod/forum/discuss.php?d=16615)

  </p>
  </details>

### Github

* <details>
  <summary> Pregunta ? </summary>
  <p>
  Respuesta
  
  _Ejemplos introducir codigo en respuestas_  
  
  `releasedt` parameter in `Fieldset.execute(...)`

  ```python
  fieldset.add_constant_field("Kh_zonal", 1, mesh="flat")
  fieldset.add_constant_field("Kh_meridional", 1, mesh="flat")
  ```
  Aquí pueden encontrar un [ejemplo](https://github.com/) 
  </p>
  </details>
