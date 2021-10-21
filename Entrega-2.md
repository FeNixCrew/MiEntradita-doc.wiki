# Casos de uso
![casos_de_uso_entrega_2](https://github.com/FeNixCrew/MiEntradita-doc/blob/main/imagenes/Casos%20de%20uso/casos_de_uso_entrega_2.png)


## Nuevos

- Como _espectador y administrador_ quiero _ver detalles de un equipo_ para _saber más información del mismo_
  - El espectador o administrador busca un partido por equipo.
  - El sistema muestra los partidos.
  - El espectador o administrador clickea sobre el nombre de un equipo.
  - El sistema le muestra los detalles del equipo en un modal.

- Como _espectador_ quiero _reservar entradas_ para _poder asistir a un partido_
  - El espectador busca partidos.
  - El sistema le muestra los partidos.
  - El espectador clickea en el botón 'detalles de partido'.
  - El sistema muestra una ventana modal con los detalles del partido y un botón de 'reservar entrada'.
  - El usuario clickea en 'reservar entrada'.
  - El sistema muestra una ventana modal de confirmación de reserva de entrada.
  - El espectador clickea en 'aceptar'.
  - El sistema muestra cierra las ventanas modales y muestra un snackbar con el resultado de reservar entrada para ese partido.

- Como _administrador_ quiero _poder crear equipos_ para _administrar mejor los partidos_
  - El administrador clickea en 'escudo con +' sobre la navegación.
  - El sistema muestra formulario para crear equipo.
  - El administrador lo completa y clickea en el botón 'crear equipo'.
  - El sistema guarda el partido creado.

- Como _escaneador_ quiero _elegir un partido_ para _sólo validar entradas que pertenezcan al mismo_
  - El escaneador se loguea en el sistema.
  - El sistema muestra los partidos que se juegan ese día.
  - El escaneador elige un partido.
  - El sistema carga la pantalla con el scanner de QR y la opción de poder cambiar el partido seleccionado.

## Modificados
- Como _escaneador_ quiero _validar entradas_ para _que el espectador sepa si puede o no ingresar al partido_
  - Un espectador muestra su entrada en formato QR.
  - [Modificado] El sistema _chequea que la entrada pertenezca al partido seleccionado_ , valida la entrada y muestra el resultado.

- Como _espectador_ quiero _poder buscar próximos partidos de un equipo_ para _saber sus próximos encuentros_
  - El espectador clickea sobre la lupa en la navegación.
  - El sistema muestra pantalla con buscador.
  - El espectador tipea el nombre del equipo.
  - [Modificado] El sistema le muestra los partidos que matchean con lo tipeado _y se muestra si tiene reservada una entrada para ese partido_.
