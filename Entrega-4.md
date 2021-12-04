# Casos de uso
![casos_de_uso_entrega_4](https://github.com/FeNixCrew/MiEntradita-doc/blob/main/imagenes/Casos%20de%20uso/casos_de_uso_entrega_4.png?raw=true)

## Nuevos

- Como _espectador_ quiero _pagar entradas reservadas_ para _poder ingresar a los partidos_
  - El espectador clickea sobre la opción de pagar entradas en la navegación.
  - El sistema le muestra sus entradas pendientes de pago.
  - El espectador clickea sobre la entrada que desea pagar.
  - El sistema lo redirige al formulario de pago.
  - El espectador completa el formulario y lo envia.
  - El sistema redirige al espectador a una pagina de confirmacion de registro de pago.
  - El sistema redirige al espectador al inicio de la aplicación.
  - El espectador visualiza su entrada paga.

- Como _espectador y administrador_ quiero _ver los proximos partidos en un calendario_ para _verlos mejor organizados_
  - El administrador o espectador clickea sobre la opción de calendario en la navegación.
  - El sistema carga los partidos mas proximos a la fecha actual.
  - El administrador o espectador clickea sobre algun partido.
  - El sistema le muestra datos basicos del partido.

## Modificados

- Como _administrador_ quiero _poder crear equipos_ para _administrar mejor los partidos_
  - El administrador clickea sobre la opción de crear equipo en la navegación.
  - **[Modificado]** El sistema muestra formulario para crear equipo, con un campo para indicar la capacidad máxima del estadio del equipo, _y dos campos para indicar la ubicacion geografica del estadio_.
  - El administrador lo completa y lo envía.
  - El sistema guarda el equipo creado.

- Como _administrador y espectador_ quiero _poder ver detalles de un partido_ para _saber más información del mismo_
  - El espectador o administrador busca partidos.
  - El sistema le muestra los partidos.
  - El espectador o administrador clickea en el botón 'detalles de partido'.
  - **[Modificado]** El sistema muestra una ventana modal con los detalles del partido _y la ubicacion geografica del estadio donde ocurrira el evento_.

- Como _administrador_ quiero _ver la asistencia de partidos_ para _tener un control, búsqueda y descarga de la información_
  - El adminisitrador entra al buscador y busca un partido por equipo.
  - El sistema muestra los resultados.
  - El administrador clickea sobre la opción de asistencias sobre el partido deseado.
  - El sistema carga la asistencia de espectadores de dicho partido paginadas y con la opción de descargar la información de asistencia.
  - **[Modificado]** El administrador puede filtrar a los espectadores por DNI _, o bien, por nombre y apellido_.
  - El sistema filtra los resultados correspondientemente.
  - El administrador clickea en la opción de exportar.
  - El sistema muestra un modal con las distintas opciones para exportar toda la información.
  - El administrador elige la opción deseada y la descarga.

- Como _escaneador_ quiero _validar entradas_ para _que el espectador sepa si puede o no ingresar al partido_
  - Un espectador muestra su entrada en formato QR.
  - **[Modificado]** El sistema valida que la entrada pertenezca al partido seleccionado , _que sea legitima, que este paga_ y luego muestra el resultado.

- Como _espectador_ quiero _ver mis entradas reservadas_ para _visualizar la información del partido y poder descargar las entradas_
  - El espectador se loguea.
  - **[Modificado]** _El sistema muestra las entradas que tiene reservadas, con la opcion de pagarla_.
  - **[Nuevo]** El espectador clickea sobre el boton de pagar.
  - **[Nuevo]** El sistema lo redirige al formulario de pago.
  - **[Nuevo]** El espectador completa el formulario y lo envia.
  - **[Nuevo]** El sistema redirige al espectador a una pagina de confirmacion de registro de pago.
  - **[Nuevo]** El sistema redirige al espectador al inicio de la aplicación.
  - **[Nuevo]** El espectador visualiza su entrada paga con la opcion de descargarla en formato QR.