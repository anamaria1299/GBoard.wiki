
***
# Escenarios de calidad
***
## Funcionalidad
### _Idoneidad para el tablero_
* Fuente: Usuario
* Estímulo: Realizar una acción sobre el tablero
* Entorno: Existirán varios usuarios a la vez realizando modificaciones en el tablero y visualizandolas.
* Respuesta: La acción realizada se refleja en todos los usuarios que están conectados a una misma sala.
* Métrica de respuesta: Tiempo máximo de 3s en el que se carga el tablero.

### _Idoneidad para el inicio de sesión_
* Fuente: Usuario
* Estímulo: Enviar la información del inicio de  sesión por medio del botón enviar del formulario.
* Entorno: Un usuario no autenticado intenta iniciar sesión dentro de la aplicación.
* Respuesta: Se da acceso a la pagina principal con el usuario autenticado.
* Métrica de respuesta:Tiempo en el que se recibe el mensaje y es presentado al usuario máximo 1,5s.

### _Idoneidad para el registro de una cuenta_
* Fuente: Usuario
* Estímulo: Enviar la información de una nueva cuenta por medio del botón enviar del formulario.
* Entorno: Un usuario no registrado intenta registrarse dentro de la aplicación.
* Respuesta: Se da acceso a la pagina principal con la cuenta creada y el usuario autenticado.
* Métrica de respuesta:Tiempo en el que se recibe el mensaje y es presentado al usuario máximo 1,5s.

### _Idoneidad para cerrar de sesión_
* Fuente: Usuario
* Estímulo: Enviar la petición de cerrar sesión de una cuenta por medio del botón Cerrar Sesión del formulario.
* Entorno: Un usuario autenticado intenta cerra su sesión dentro de la aplicación.
* Respuesta: Se da acceso a la pagina principal de la aplicación sin ninguna cuenta iniciada.
* Métrica de respuesta:Tiempo en el que se recibe el mensaje y es presentado al usuario máximo 1,5s.
***

## Usabilidad
### _Facilidad de aprendizaje_
* Fuente: Usuario 
* Estímulo: Usar y entender la aplicación
* Entorno: Aplicación finalizada
* Respuesta: La aplicación presentará un diseño simple y fácil de usar
* Métrica de respuesta: El usuario debe aprender a usar la aplicación en el menor tiempo posible
### _Atractividad_
* Fuente:Navegador
* Estímulo: Visualización de la aplicación
* Entorno: Aplicación finalizada
* Respuesta: La aplicación presentará un diseño simple y atractivo para el usuario
* Métrica de respuesta: La aplicación debe ser agradable para el usuari
***
## Portabilidad
### _Adaptabilidad_
* Fuente: Equipo electrónico
* Estímulo: Acceso a la aplicación
* Entorno: Aplicación finalizada
* Respuesta: Se visualiza la aplicación desde diferentes navegadores y desde diferentes dispositivos electrónicos
* Métrica de respuesta: Debe estar probado en los diferentes navegadores y dispositivos.