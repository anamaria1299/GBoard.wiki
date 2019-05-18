
***
# Escenarios de calidad
***
## Funcionalidad
### _Idoneidad para lineas del tablero_
* Fuente: Usuario
* Estímulo: Realizar una linea sobre el tablero
* Entorno: Existirán varios usuarios a la vez realizando modificaciones en el tablero y visualizandolas.
* Respuesta: La linea se refleja en todos los usuarios que están conectados a una misma sala.
* Artefacto: modulo del tablero
* Métrica de respuesta: Tiempo máximo de 1s en el que se carga el tablero.

### _Idoneidad para figuras del tablero_
* Fuente: Usuario
* Estímulo: Realizar una figura sobre el tablero
* Entorno: Existirán varios usuarios a la vez realizando modificaciones en el tablero y visualizandolas.
* Respuesta: La figura realizada se refleja en todos los usuarios que están conectados a una misma sala.
* Artefacto: modulo del tablero
* Métrica de respuesta: Tiempo máximo de 1s en el que se carga el tablero.

### _Idoneidad para cargar un tablero_
* Fuente: Usuario
* Estímulo: Cargar un archivo del tablero
* Entorno: Existirán varios usuarios a la vez realizando modificaciones en el tablero y visualizandolas.
* Respuesta: El tablero cargadó se refleja en todos los usuarios que están conectados a una misma sala.
* Artefacto: modulo del tablero
* Métrica de respuesta: Tiempo máximo de 1s en el que se carga el tablero.

### _Idoneidad para el inicio de sesión_
* Fuente: Usuario
* Estímulo: Enviar la información del inicio de  sesión por medio del botón enviar del formulario.
* Entorno: Un usuario no autenticado intenta iniciar sesión dentro de la aplicación.
* Respuesta: Se da acceso a la pagina principal con el usuario autenticado.
* Artefacto: modulo de usuario/ inicio de sesión.
* Métrica de respuesta:Tiempo en el que se recibe el mensaje y es presentado al usuario máximo 1,5s.

### _Idoneidad para el registro de una cuenta_
* Fuente: Usuario
* Estímulo: Enviar la información de una nueva cuenta por medio del botón enviar del formulario.
* Entorno: Un usuario no registrado intenta registrarse dentro de la aplicación.
* Respuesta: Se da acceso a la pagina principal con la cuenta creada y el usuario autenticado.
* Artefacto: modulo de usuario/ registro de cuenta.
* Métrica de respuesta:Tiempo en el que se recibe el mensaje y es presentado al usuario máximo 1,5s.

### _Idoneidad para cerrar de sesión_
* Fuente: Usuario
* Estímulo: Enviar la petición de cerrar sesión de una cuenta por medio del botón Cerrar Sesión del formulario.
* Entorno: Un usuario autenticado intenta cerra su sesión dentro de la aplicación.
* Respuesta: Se da acceso a la pagina principal de la aplicación sin ninguna cuenta iniciada.
* Artefacto: modulo de usuario/ finalizar sesión.
* Métrica de respuesta:Tiempo en el que se recibe el mensaje y es presentado al usuario máximo 1,5s.

### _Idoneidad para la búsqueda de una sala_
* Fuente: Usuario
* Estímulo: Enviar el nombre de la sala por medio del botón buscar de la pagina de búsqueda.
* Entorno: Un usuario autenticado, busca una sala ya creada para acceder a esta.
* Respuesta: Se da acceso a la pagina de la sala a la cual no se ha asociado.
* Artefacto: modulo de sala / busqueda.
* Métrica de respuesta:Tiempo en el que se recibe el mensaje y es presentado al usuario máximo 1,5s.

### _Idoneidad para la creación de una sala_
* Fuente: Usuario
* Estímulo: Enviar el nombre de la sala a crear por medio del botón crear de la pagina de búsqueda.
* Entorno: Un usuario autenticado, crea una sala no existente en base a su nombre.
* Respuesta: Se genera la sala la cual solicito el usuario.
* Artefacto: modulo de sala / creación.
* Métrica de respuesta:Tiempo en el que se recibe el mensaje y es presentado al usuario máximo 1,5s.
***
## Seguridad
* Fuente: Usuario
* Estímulo: Intentar acceder por una URL a una sala especifica.
* Entorno: Aplicación finalizada.
* Respuesta: Se le presenta al usuario una pagina acorde al nivel de autorización que posee en ese momento.
* Artefacto: modulo del usuario.
* Métrica de respuesta: Se le debe permitir o denegar el acceso al usuario según corresponda.

## Seguridad
* Fuente: Usuario
* Estímulo: Intentar acceder por una URL a un usuario escpecífico.
* Entorno: Aplicación finalizada.
* Respuesta: se presenta al usuario una página con el perfil que esta consultando, si este no es el dueño del perfil que se esta consultando, solo tendrá autorización para visualizar el perfil; pero si se encuentra en la sesión del perfil que le corresponde entonces podrá realizar modificaciones sobre este.
* Artefacto: modulo del usuario.
* Métrica de respuesta: Se le debe permitir o denegar el acceso al usuario según corresponda.
***
