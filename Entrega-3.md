# Casos de uso
<<SUBIR CASOS DE USO>>

## Nuevos

- Como _espectador_ quiero _tener un equipo favorito_ para _saber ser notificado de sus nuevos partidos y acceder rápidamente a sus partidos_
  - El espectador entra al buscador.
  - El espectador busca un equipo.
  - El sistema muestra resultados.
  - El espectador clickea sobre el nombre de un equipo.
  - El sistema le muestra los detalles del equipo en un modal, con la opción de marcarlo como favorito.
  - El espectador clickea sobre dicha opción.
  - El sistema, guarda a ese equipo como favorito del espectador.
  - El espectador visualiza en su home los partidos de su equipo favorito.
  - El sistema notificará vía correo al espectador ante la carga de nuevos partidos de dicho equipo.

- Como _administrador_ quiero _ver la asistencia de partidos_ para _tener un control sobre los espectadores en los partidos_
  - El adminisitrador entra al buscador.
  - 
  - 
- Como _administrador_ quiero _poder crear equipos_ para _administrar mejor los partidos_
  - El administrador clickea en 'escudo con +' sobre la navegación.
  - El sistema muestra formulario para crear equipo.
  - El administrador lo completa y clickea en el botón 'crear equipo'.
  - El sistema guarda el equipo creado.

- Como _escaneador_ quiero _elegir un partido_ para _sólo validar entradas que pertenezcan al mismo_
  - El escaneador se loguea en el sistema.
  - El sistema muestra los partidos que se juegan ese día.
  - El escaneador elige un partido.
  - El sistema carga la pantalla con el scanner de QR y la opción de poder cambiar el partido seleccionado.

## Modificados

- Como _espectador_ quiero _poder buscar próximos partidos de un equipo_ para _saber sus próximos encuentros_
  - El espectador clickea sobre la lupa en la navegación.
  - El sistema muestra pantalla con buscador.
  - El espectador tipea el nombre del equipo.
  - [Modificado] El sistema le muestra los partidos que matchean con lo tipeado _y se muestra si tiene reservada una entrada para ese partido_.

- Como _escaneador_ quiero _validar entradas_ para _que el espectador sepa si puede o no ingresar al partido_
  - Un espectador muestra su entrada en formato QR.
  - [Modificado] El sistema _chequea que la entrada pertenezca al partido seleccionado_ , valida la entrada y muestra el resultado.