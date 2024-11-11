F01-Acceder al blog con contraseña: Permite agregar un nivel de seguridad adicional protegiendo el sitio con contraseña.

* F01-E1-Escenario positivo - Configurar contraseña: En este caso de prueba se configura la contraseña para proteger un sitio. El resultado esperado es que se configure correctamente la contraseña del sitio, es decir, que el contenido por defecto se encuentre bloqueado.
* F01-E2-Escenario positivo - Acceder al sitio con contraseña correcta: Luego de establecer la contraseña, se dirige a la página del sitio y se ingresa con esta. El comportamiento esperado es que una vez ingresada la contraseña, se desbloquee el contenido del sitio.
* F01-E3-Escenario Negativo - Acceder al sitio con contraseña incorrecta: Luego de establecer la contraseña, se dirige a la página del sitio y se ingresa con un valor erróneo. El comportamiento esperado es que una vez ingresada esta contraseña, el sitio permanece bloqueado y muestre un error indicando que e ingreso una contraseña incorrecta.

F02-Crear tags internos: Permite crear tags internos para vincularlos en las publicaciones.

* F02-E1-Escenario positivo - Crear tag interno con datos completos: En este caso de prueba se crea un tag interno con datos correctos para ser usado posteriormente en las publicaciones. El resultado esperado es que se persista la información del tag creado.
* F02-E2-Escenario negativo - Crear tag interno con datos incompletos: En este caso de prueba se crea un tag interno con datos incompletos para ser usado posteriormente en las publicaciones. El resultado esperado es que no se almacene el tag debido que los datos están incompletos.
* F02-E3-Escenario negativo - Consultar tags internos creados: Luego de crear un tag interno, este debe poder ser visualizado desde la pestaña de tags internos, en donde se puede acceder para modificarlo o eliminarlo.

F03-Gestión de usuarios: Permite a los administradores gestionar roles y permisos de diferentes usuarios que colaboran en el contenido (editores, escritores, administradores). 
 
F04-Configuración Menú: Permite a los administradores y colaboradores acceder al panel de control de Ghost con su correo electrónico y contraseña para gestionar el contenido y las configuraciones del sitio

F05-Gestionar Publicaciones: Permite a los usuarios crear, editar y publicar entradas de blog con contenido personalizado, imágenes, y etiquetas. 

F06-Importar / Exportar: Facilita la exportación de contenido como respaldo y la importación de datos en caso de restauración o migración de información
