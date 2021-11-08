# Casos de uso
**[[HACER EL DIAGRAMA DE CASOS DE USO]]**

## Nuevos

- Como _espectador_ quiero _tener un equipo favorito_ para _saber ser notificado de sus nuevos partidos y poder acceder rápidamente a sus encuentros_
  - El espectador entra al buscador.
  - El espectador busca un equipo.
  - El sistema muestra resultados.
  - El espectador clickea sobre el nombre de un equipo.
  - El sistema le muestra los detalles del equipo en un modal, con la opción de marcarlo como favorito.
  - El espectador clickea sobre dicha opción.
  - El sistema, guarda a ese equipo como favorito del espectador.
  - El espectador visualiza en su home los partidos de su equipo favorito.
  - El sistema notificará vía correo al espectador ante la carga de nuevos partidos de dicho equipo.

- Como _administrador_ quiero _ver la asistencia de partidos_ para _tener un control sobre los espectadores en los partidos y buscar un espectador en específico_
  - El adminisitrador entra al buscador y busca un partido por equipo.
  - El sistema muestra los resultados.
  - El administrador clickea sobre la opción de asistencias en la tarjeta del partido deseado.
  - El sistema carga la asistencia de espectadores de dicho partido paginadas y con la opción de descargar toda la información de asistencia.
  - El administrador puede escribir un DNI en particular que desee.
  - El sistema filtra los resultados en base al DNI escrito y los muestra.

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
  - **[Modificado]** El sistema le muestra los partidos que matchean con lo tipeado _y se muestra la disponibilidad de entradas de cada partido_.

- Como _administrador_ quiero _poder crear partidos_ para _cargar un partido próximo en la aplicación_
  - El administrador clickea sobre la opción de crear partidos en la navegación.
  - **[Modificado]** El sistema muestra formulario para crear partido _con un campo para indicar el porcentaje de aforo para limitar las entradas disponibles_.
  - El administrador lo completa y lo envía.
  - El sistema guarda el partido creado.

- Como _administrador_ quiero _poder buscar partidos de un equipo_ para _saber los encuentros que posee_
  - El administrador se loguea.
  - **[Modificado]** El sistema muestra pantalla con buscador en su home, _con la posibilidad de poder filtrar los partidos por terminados o no_.
  - **[Modificado]** El administrador tipea el nombre del equipo _y elige el filtro deseado_.
  - **[Modificado]** El sistema le muestra los partidos que matchean con lo tipeado _y filtrado_.
