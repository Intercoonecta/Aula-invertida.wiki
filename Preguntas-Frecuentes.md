Bienvenidos y bienvenidas a la wiki del Aula-invertida!

Esta página enumera algunas de las preguntas más frecuentes que han surgido desde el lanzamiento del Aula Invertida. Esto incluye preguntas sobre conda, Jupyter, github, R y python. 

### Conda

### Jupyter

### Github

### R

### Python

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


  There are different use cases. First, there is in Parcels the built-in possibility to (re-)release the initially-created particles of a particle set anew. This is controlled by the . This method is an unconditional release, purely based on a periodic timer, and releases *all* particles initially created again. A tutorial is found on the [oceanparcels website](https://oceansparcels.org) for [delayed particle release](https://nbviewer.org/github/OceanParcels/parcels/blob/master/parcels/examples/tutorial_delaystart.ipynb).

  In order to steer the release of particles, one needs to perform the time integration and release of particles outside the `Particles.execute(...)` loop. A [code example](https://github.com/OceanParcels/parcels_contributions/blob/master/Examples/example_conditional_new_particles.ipynb) on it is provided by Victor Onink in the parcels_contributions repository.

  </details>

### Kernels

* <details>
  <summary> How can I add uniform diffusion (simple Brownian motion) to any Parcels simulation ? </summary>
  <p>
  Parcels has a built-in `DiffusionUniformKh` kernel for this. To use it, you must first add the uniform horizontal diffusivities to your fieldset:


  Make sure to set `mesh` to `"flat"` or `"spherical"` depending on your setup. The value should be given in m^2/s, as Parcels automatically takes care of unit conversion. In practice, `Kh_meridional` and `Kh_zonal` are often equal, but they are passed separately as this is not always the case.

  You can add the `DiffusionUniformKh` on top of one of the advection kernels, such as `AdvectionRK4` by chaining the kernels together using the `+` operator.

  Parcels also supports spatially varying diffusivities. In that case, more complicated Kernels should be used. See the [diffusion tutorial](https://nbviewer.org/github/OceanParcels/parcels/blob/master/parcels/examples/tutorial_diffusion.ipynb) for more information.
  </p>
  </details>

* <details>
  <summary> How do I set up spatially varying diffusion ? </summary>
  <p>

  In the case that you have spatially varying diffusivities as model output, you can use advection-diffusion kernels that take this into account. We support the Euler-Maruyama and first order Milstein (Milstein-1) advection-diffusion schemes. Information on how to use these is found in the [diffusion tutorial](https://nbviewer.org/github/OceanParcels/parcels/blob/master/parcels/examples/tutorial_diffusion.ipynb).
  
  In brief, you can load in your diffusivity fields as regular parcels `Field`s, and use the `AdvectionDiffusionEM` and `AdvectionDiffusionM1` kernels. These kernels include both (Euler-like) advection and diffusion. Gradients in the diffusivity field are taken into account.
  </p>
  </details>
