# UNFORGIVEN · Registro y consulta de usuarios

[Probar la demo](https://rociosdelgado.github.io/LaboratorioFinalDev/)

Laboratorio de desarrollo web inspirado en la identidad visual de LE SSERAFIM. El proyecto conecta una portada de campaña con un formulario de alta y una vista de consulta. La interacción central consiste en registrar un usuario, comprobar que aparece en la tabla y resolver un intento de alta con el mismo correo.

## Prueba el recorrido

1. Pulsa **Registrarse → Rellenar ejemplo → Suscribirse**.
2. En **Consultar registros**, busca «Noa». La tabla conserva el número de registro y muestra los datos del perfil.
3. Pulsa **Nueva alta** y repite el ejemplo. La aplicación detectará el correo duplicado y te permitirá corregirlo sin volver a escribir el resto de los campos.
4. En **Consulta**, pulsa **Restaurar ejemplos** para volver al estado inicial.

## Del formulario al registro

En el ejercicio original, JavaScript mostraba y ocultaba el formulario en la portada. El navegador comprobaba los campos antes de enviar la petición mediante POST. PHP validaba los datos recibidos y consultaba la tabla `USUARIA` de MySQL mediante MySQLi. Si el correo ya existía, devolvía un aviso. En caso contrario, insertaba el registro. Una segunda página PHP recuperaba las filas y generaba una tabla HTML.

La separación entre validar un campo y comprobar una regla del negocio se ve al repetir el ejemplo. El correo sigue teniendo un formato válido, pero ya está asociado a otro registro.

## Adaptación a GitHub Pages

| Función | Ejercicio original | Demo de porfolio |
| --- | --- | --- |
| Interfaz | HTML, CSS y JavaScript | Portada y fondos originales con una composición adaptable |
| Alta | Formulario enviado a PHP | Validación en el navegador con nombres acentuados y correos de prueba |
| Duplicados | Consulta SQL por correo | Comparación de correos sin distinguir mayúsculas |
| Consulta | Tabla generada por PHP | Tabla con búsqueda y recuento de resultados |
| Persistencia | MySQL | sessionStorage de la pestaña actual |

La demo utiliza perfiles ficticios, solo admite direcciones de `example.com` y muestra una clave simulada que no se almacena. No crea cuentas reales ni envía registros a un servidor. Los cambios se mantienen al recargar la misma pestaña y se pueden restablecer desde la consulta.

## Ejecución

Abre [docs/index.html](docs/index.html) o ejecuta `python -m http.server 8000 --directory docs` desde la raíz y visita http://localhost:8000/. No requiere instalación de dependencias.

- [Estructura y formulario](docs/index.html)
- [Estilos adaptables](docs/estilos.css)
- [Validación, consulta y datos de sesión](docs/demo.js)

El ejercicio PHP tiene fines formativos. Para utilizarlo con cuentas reales habría que sustituir las consultas construidas con datos del formulario por sentencias preparadas, aplicar hash a las contraseñas y restringir el acceso al listado de usuarios.

Proyecto educativo independiente. Las fotografías, marcas y logotipos pertenecen a sus respectivos titulares.
