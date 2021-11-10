# Casos de uso
![casos_de_uso_entrega_3](https://github.com/FeNixCrew/MiEntradita-doc/blob/main/imagenes/Casos%20de%20uso/casos_de_uso_entrega_3.png?raw=true)

## Nuevos

- Como _espectador_ quiero _tener equipo favorito_ para _ser notificado de sus nuevos partidos y poder acceder rápidamente a sus encuentros_
  - El espectador clickea sobre la opción de buscar partidos por equipo en la navegación.
  - El espectador busca un equipo.
  - El sistema muestra resultados.
  - El espectador clickea sobre el nombre de un equipo.
  - El sistema le muestra los detalles del equipo en un modal, con la opción de marcarlo como favorito.
  - El espectador clickea sobre dicha opción.
  - El sistema guarda a ese equipo como favorito del espectador.
  - El espectador visualiza en su home los partidos de su equipo favorito.
  - El sistema notificará vía correo al espectador ante la carga de nuevos partidos de dicho equipo.

- Como _administrador_ quiero _gestionar la asistencia de partidos_ para _tener un control, búsqueda y descarga de la información_
  - El adminisitrador entra al buscador y busca un partido por equipo.
  - El sistema muestra los resultados.
  - El administrador clickea sobre la opción de asistencias sobre el partido deseado.
  - El sistema carga la asistencia de espectadores de dicho partido paginadas y con la opción de descargar la información de asistencia.
  - El administrador puede filtrar a los espectadores escribiendo un DNI buscado.
  - El sistema filtra los resultados correspondientemente.
  - El administrador clickea en la opción de exportar.
  - El sistema muestra un modal con las distintas opciones para exportar toda la información.
  - El administrador elige la opción más conveniente para descargarla.

## Modificados

- Como _administrador_ quiero _poder crear equipos_ para _administrar mejor los partidos_
  - El administrador clickea sobre la opción de crear equipo en la navegación.
  - **[Modificado]** El sistema muestra formulario para crear equipo, _con un campo para indicar la capacidad máxima del estadio del equipo_.
  - El administrador lo completa y lo envía.
  - El sistema guarda el equipo creado.

- Como _espectador_ quiero _poder buscar próximos partidos de un equipo_ para _saber sus próximos encuentros_
  - El espectador clickea sobre opción de búsqueda en la navegación.
  - El sistema muestra pantalla con buscador.
  - El espectador tipea el nombre del equipo.
  - **[Modificado]** El sistema le muestra los partidos que matchean con lo tipeado _y sus correspondientes disponibilidades de entradas_.

- Como _administrador_ quiero _poder crear partidos_ para _cargar un partido próximo en la aplicación_
  - El administrador clickea sobre la opción de crear partidos en la navegación.
  - **[Modificado]** El sistema muestra formulario para crear partido _con un campo para indicar el porcentaje de aforo para limitar las entradas disponibles_.
  - El administrador lo completa y lo envía.
  - El sistema guarda el partido creado.

- Como _administrador_ quiero _poder buscar partidos de un equipo_ para _saber los encuentros que posee_
  - El administrador se loguea.
  - **[Modificado]** El sistema muestra pantalla con buscador de partidos por equipo en el home, _con la opción de filtrarlos por terminados o no_.
  - **[Modificado]** El administrador _busca según su necesidad_.
  - **[Modificado]** El sistema muestra los partidos _que cumplieron los criterios, indicando el estado de cada partido_.
