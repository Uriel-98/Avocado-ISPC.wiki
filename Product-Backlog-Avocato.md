- Registro de Usuarios: Permite a los usuarios crear cuentas para acceder a todas las funciones y guardar sus datos de forma segura.
- Agregar Recetas: Ofrece la posibilidad de agregar recetas manualmente, incluyendo detalles como ingredientes, pasos de preparación, tiempo de cocción, nivel de dificultad, categoría, etc.
- Búsqueda y Filtrado: Proporciona funciones de búsqueda y filtrado para que los usuarios puedan encontrar recetas específicas según el nombre, ingredientes o categorías ( Se puede filtrar por varias categorías) (Búsqueda: por nombre, ingrediente o categoría, de forma textual)
- Guardar Recetas Favoritas: Permite a los usuarios guardar recetas en su perfil para acceder fácilmente en el futuro.
- Categorización de Recetas: Permite a los usuarios organizar recetas en categorías como desayuno, almuerzo, cena, postres, etc.

## User Storys
### HU01 - Documentación

Como miembro del equipo de trabajo quiero poder acceder a la documentación de la aplicación(el documento IEEE830, el README, la sección Wiki del repositorio) para poder dejar debidamente documentado el proceso y el proyecto.

Criterios de aceptación:
- Tener una carpeta documentación en el repositorio la cual contenga el IEEE830.
- Readme con la explicación del proyecto, funcionalidades, miembros del grupo, tecnologías, herramientas y metodología de trabajo.
- Wiki con una página de bienvenida que explique el proyecto,una página para el Product Backlog una página para cada ceremonia Scrum Sprint Planning, Review Restrospective y Sprint Review,  daily de cada integrante, página para dejar avisos.


### HU02 - Configuración inicial

Como miembro del equipo de desarrollo quiero establecer una configuración inicial del proyecto y sus dependencias para establecer un ambiente de desarrollo.

Criterios de aceptación:
- Crear repositorio de Github con sus respectivos colaboradores y restricciones a las ramas.
- Crear estructura inicial del proyecto en Android Studio.
- Configurar dependencias básicas.
- Incluir configuraciones de Gradle y un archivo build.gradle con las dependencias necesarias.
- Incluir archivo .gitignore. Agregar carpeta node_modules.
- Agregar archivos de configuración de backend y scripts de bases  de datos de ser necesario.


### HU03 - Pantalla de Inicio

Como usuario de Avocado quiero poder ver la página de inicio de la aplicación al iniciarla para poder comenzar a utilizarla.

Criterios de aceptación:
- la página deberá contener el nombre o logo de la aplicación
- un botón o un ancla que contenga la leyenda Iniciar Sesión que redirija al formulario de iniciar sesión 
- un botón o un ancla que contenga la leyenda Registrarse que redirija al formulario de registrarse.


### HU04 - Filtrar

Como usuario de Avocado, quiero poder filtrar las recetas en mi feed según mis preferencias culinarias para encontrar rápidamente las opciones que me interesan.

Criterios de aceptación:

- En la página de inicio de mi feed de recetas, debo tener acceso a una sección de filtros mediante un botón que llevará a elegir los filtros (fijarse si hacemos un botón desplegable o un modal)
- Los filtros deben incluir categorías como Desayuno, Almuerzo, Cena, Entradas, Aperitivos, Snacks, Ensaladas, Platos principales, Guarniciones, Sopas y caldos, Postres, Panadería, Batidos y smoothies, Comida saludable, Comida vegetariana/vegana, Comida sin gluten, Tradicional, Internacionales, Dulces y Eventos.
- Puedo seleccionar múltiples categorías de filtro al mismo tiempo.
- Después de aplicar los filtros, el feed de recetas se actualizará automáticamente para mostrar solo las recetas que coincidan con las categorías seleccionadas.
- Puedo quitar los filtros y volver al feed completo en cualquier momento, mediante un botón que restablece la selección de filtros.


### HU05 - Iniciar sesión

Como usuario quiero iniciar sesión para acceder a las funcionalidades de la aplicación.

Criterios de aceptación:
- La vista debe contener el título “Iniciar sesión” y un formulario con campos para ingresar correo electrónico y contraseña. Además, debe contar con un - botón de submit que diga “Ingresar”.
- Debajo del formulario debe haber un texto que diga “¿No tienes cuenta? Registrate”, donde “Registrate” sea un anchor a la vista de registro de usuarios.
- Ambos campos deben ser obligatorios.
- Validar que el email tenga un formato válido.
- Validar que la contraseña tenga entre 8 y 12 caracteres, una mayúscula, una minúscula, un número y un caracter especial.
- Al hacer un submit, comprobar que el usuario exista. En caso de no existir, mostrar el mensaje de error “El usuario no existe ¿No tienes cuenta?”
- Al comprobar las credenciales, en caso de ser correctas mostrar el mensaje de éxito “Inicio de sesión exitoso” y redirigir al usuario a la vista de Feed. De lo contrario, mostrar el mensaje de error “Email o contraseña incorrectos”

### HU06 - Feed

Como usuario de Avocado, quiero tener un feed de recetas personalizadas para descubrir y explorar recetas de cocina que se adapten a mis intereses culinarios.

Criterios de aceptación:

- Al iniciar sesión en la aplicación, seré dirigido automáticamente a mi feed de recetas personalizadas.
- El feed de recetas debe mostrar una lista de tarjetas de recetas, cada una con una imagen atractiva, el título de la receta y una breve descripción.
- Las recetas en el feed deben estar organizadas en orden cronológico inverso, mostrando primero las más recientes.
- La cantidad de recetas mostradas en el feed debe ser configurable para un desplazamiento continuo.
- La tarjeta de receta debe incluir un botón para añadir a favoritos.
- Cada tarjeta de receta debe tener un botón o enlace para acceder a los detalles completos de la receta.
- Si no hay recetas disponibles en el momento, se debe mostrar un mensaje apropiado, indicando que no hay recetas por el momento.
- Opcional: Si no estoy satisfecho con las recomendaciones actuales, debería tener la opción de recargar o actualizar el feed para obtener nuevas recetas.

### HU07 - Eliminar cuenta de usuario

Como usuario de Avocado, quiero tener la opción de eliminar mi cuenta en caso de que ya no desee utilizar la aplicación para borrar los datos de mi cuenta.

Criterios de aceptación:
- En la vista del perfil, habrá una opción claramente etiquetada como "Eliminar cuenta".
- Al seleccionar la opción de "Eliminar cuenta", la aplicación debe mostrar una confirmación para asegurarse de que el usuario realmente desea continuar con la acción.
- La confirmación debe incluir un mensaje claro que indique las consecuencias de eliminar la cuenta, como la pérdida permanente de datos y la imposibilidad de recuperar la cuenta o la información asociada.
- Si el usuario confirma su decisión de eliminar la cuenta, la aplicación debe solicitar una confirmación adicional, por ejemplo, ingresando la contraseña de la cuenta.
- Si la contraseña ingresada es correcta y se confirma la eliminación de la cuenta, todos los datos asociados con la cuenta (recetas guardadas, preferencias, actividad, etc.) deben ser eliminados de manera segura y permanente de la base de datos.
- Después de eliminar la cuenta, la aplicación debe mostrar un mensaje de despedida o de confirmación de eliminación exitosa, y luego dirigir al usuario a la vista de inicio.
- Si el usuario decide cancelar la eliminación de la cuenta en cualquiera de los pasos anteriores, la aplicación debe volver a la vista anterior sin realizar ninguna acción.

### HU08 - Gestión de Favoritos

Como usuario quiero poder guardar y acceder a mis recetas favoritas para tener un acceso rápido a las recetas que más me gustan.

Criterios de aceptación:
- En la página de detalles de una receta, debe haber un botón o icono visible para agregar la receta a la lista de favoritos.
- Al hacer clic en el botón de favoritos, la receta actual se agrega a la lista de favoritos del usuario.
- Debe haber una pestaña identificada como "Favoritos" en la barra de navegación de la aplicación.
- Al hacer clic en la pestaña "Favoritos", se debe mostrar una lista de todas las recetas que el usuario ha marcado como favoritas.
- Cada receta en la lista de favoritos debe tener una imagen, el nombre de la receta y, opcionalmente, algún detalle breve.
- Al hacer clic en una receta de la lista de favoritos, el usuario debe ser redirigido a la página de detalles de esa receta.
- El botón o icono de favorito debe cambiar cuando se elimine una receta de la lista de favoritos, ya sea mediante un botón o deslizando el elemento de la lista.
- La lista de favoritos debe mantenerse incluso después de cerrar y volver a abrir la aplicación.
- En caso de que el usuario no tenga recetas marcadas como favoritas, se debe mostrar un mensaje indicando que la lista está vacía y proporcionar sugerencias para marcar recetas como favoritas.

### HU09 - Búsqueda de Recetas
 
Como usuario, quiero poder buscar recetas específicas para encontrar aquellas que se ajusten a mis preferencias y necesidades.

Criterios de aceptación:
- En el feed, debe haber un campo de búsqueda claramente visible donde los usuarios puedan ingresar palabras clave relacionadas con las recetas que desean encontrar.
- El campo de búsqueda debe tener un botón de búsqueda que permita a los usuarios iniciar la búsqueda.
- Los usuarios deben poder buscar recetas por nombre.
- La aplicación debe mostrar resultados de búsqueda relevantes y coincidentes tan pronto como el usuario comienza a escribir en el campo de búsqueda.
- Los resultados de búsqueda deben mostrarse en una lista clara y organizada
- Al hacer clic en una receta de la lista de resultados, el usuario debe ser redirigido a la página de detalles de esa receta.
- Debe haber un botón o icono que permita al usuario borrar el contenido del campo de búsqueda y restablecer los resultados a su estado original.
- Si no se encuentran resultados para una búsqueda en particular, se debe mostrar un mensaje indicando que no hay coincidencias y sugerencias sobre cómo ajustar la búsqueda para obtener mejores resultados.

### HU10 - Agregar receta

Como usuario de Avocado quiero poder agregar recetas para tenerlas organizadas y poder compartirlas con otros usuarios.

Criterios de aceptación:
- La opción de “Agregar receta” debe aparecer en la pantalla de inicio (feed).
- La vista de “agregar receta” es un formulario.
- Permitir a los usuarios cargar imágenes de las recetas.
- Proporcionar campos para ingresar el título de la receta, una descripción breve y cualquier otra información relevante como: tiempo de cocción, nivel de dificultad.
- Debe tener campos específicos para ingresar los ingredientes. (Debe ser un input donde se escriba el ingrediente, que luego se agrega a un contenedor abajo tipo lista). 
- Cada ingrediente agregado tiene un botón “x” para eliminarlo.
- Poder agregar los pasos de preparación (text area).
- Ofrecer la posibilidad de añadir etiquetas o categorías a la receta.
- Debe tener un botón de “Guardar nueva receta”, que guardará la receta con un mensaje de confirmación que diga “Ñam, nueva receta creada!”, y te redirige al feed.
- Debe tener un botón de “Cancelar”, que cancelará la creación de la receta y redirigirá al feed.

### HU11 - Editar contraseña

Como usuario de Avocado quiero poder editar mi contraseña para mayor seguridad.

Criterios de aceptación:
- La función "Editar contraseña" debe estar ubicada dentro del perfil del usuario.
- Debe solicitar la contraseña actual antes de permitir definir una nueva contraseña.
- La nueva contraseña debe cumplir con los requisitos de una longitud mínima, el uso de caracteres especiales, letras mayúsculas y minúsculas, y números.
- Debe tener un botón que diga “Guardar nueva contraseña”, al hacer click te mostrará la confirmación del cambio de contraseña con un mensaje “Yum, contraseña guardada!”
- Debe tener un botón de “Cancelar”

### HU12 - Registro de Usuario

Como Usuario de Avocado, quiero crear una cuenta para cargar mis recetas y  poder utilizar todas las funcionalidades de la misma.

Criterios de aceptación:
- Al elegir "Registrarse" desde la pantalla de Inicio, se me redirigirá a otra pantalla en la que llenaré los campos con mi nombre, correo y contraseña.
- Si el correo ya existe, se emitirá el siguiente mensaje de error: “El usuario ya existe”.
- Después de registrarme, el sistema me redirigirá a la pantalla de Inicio para Iniciar Sesión.

### HU13 - Modificar Usuario

Como Usuario, quiero poder modificar mi perfil para asegurarme de que mi información personal esté actualizada y sea precisa.

Criterios de aceptación:
- Cuando acceda a la app, debo poder encontrar la opción "Perfil" de manera intuitiva en el menú principal.
- Una vez en la pantalla de perfil, debería poder ver mi información personal actual, como nombre, apellido, nombre de usuario, contraseña, mail y foto de perfil.
- Debo tener la opción de editar la información existente, incluyendo mi nombre, apellido, nombre de usuario, contraseña y foto de perfil.
- Al hacer click en la opción de edición, los campos nombre, apellido, nombre de usuario, contraseña y foto de perfil deben convertirse en campos editables, salvo foto de perfil, los demás son obligatorios.
- Debe haber un botón claro y prominente que diga "Guardar" o "Actualizar" para confirmar los cambios realizados.
- Después de guardar los cambios, la pantalla debe mostrar un mensaje de confirmación indicando que el perfil se ha actualizado correctamente.
Si decido no guardar los cambios debe haber un botón “Cancelar”. Al presionarlo, los cambios no guardados se descartaran.

### HU14 - Eliminar receta 

Como usuario, quiero poder eliminar recetas que haya agregado previamente para deshacerme de recetas que ya no uso o no me interesan. 

Criterios de aceptación: 
- En el apartado de "mis recetas", al acceder a una receta, debe haber un menú desplegable que contenga la opción "Eliminar receta", la cual permite borrarla de dicha sección.
- Al seleccionar esta opción, aparecerá un mensaje de confirmación advirtiendo que la acción no puede ser deshecha y la receta no puede ser recuperada.

### HU15 - Modificar receta

Como usuario, quiero poder modificar recetas que haya agregado con anterioridad para corregir errores o agregar cosas que haya olvidado.

Criterios de aceptación:
- En el apartado que muestre mis recetas, al acceder a una receta, tiene que haber un menú que contenga la opción de modificar dicha receta
- Cuando "Modificar receta" sea seleccionado, será posible cambiar tanto la foto como el texto de la receta (mediante los mismos inputs que la vista de "Crear recetas" pero con el texto de la receta aún presente, con la finalidad de facilitar el proceso de modificación).
- Al haber terminado de modificarla a mi gusto, debe aparecer un mensaje de confirmación, el cual advierta que la modificación no se puede deshacer. Junto a esto, deben estar los botones de Guardar, Modificar y Cancelar.