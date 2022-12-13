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
  
  _Ejemplos introducir codigo en respuestas_  

  El archivo de netcdf ERA5_Coarse.nc ya ha sido agregado al [repositorio Github](https://github.com/Intercoonecta/Aula-invertida/tree/main/Intro-a-Python).  Se puede bajar directamente en este [enlace](https://github.com/Intercoonecta/Aula-invertida/raw/main/Intro-a-Python/ERA5_Coarse.nc).  El archivo ahora disponible en el repositorio es muchísimo más ligero que el original de 784 MB. Es apenas de 20 MB. Luego de bajarlo, pónganlo en la misma carpeta "Intro a Python" del tutorial de Python, junto a los notebooks.

  [Fuente 1](https://intercoonectaaulavirtual.aecid.es/mod/forum/discuss.php?d=16617) 
  [Fuente 2](https://intercoonectaaulavirtual.aecid.es/mod/forum/discuss.php?d=16615) 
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
