# Requerimientos Funcionales - JC URBAN

## Requerimientos del Cliente

| Código | Descripción |
| :--- | :--- |
| **RF-01** | El sistema debe permitir a nuevos usuarios registrarse ingresando sus datos personales (nombre, apellido, cédula, correo, contraseña, teléfono, dirección, barrio y ciudad). |
| **RF-02** | El sistema debe permitir a los usuarios registrados iniciar sesión mediante correo electrónico y contraseña. |
| **RF-03** | El sistema debe ofrecer la opción de inicio de sesión rápido utilizando una cuenta de Google. |
| **RF-04** | El sistema debe proveer una opción segura para cerrar la sesión activa de cualquier usuario. |
| **RF-05** | El usuario (cliente) podrá visualizar su información personal (nombre, apellido, correo, cédula, teléfono) en su perfil, pero solo tendrá permiso para editar sus datos de envío (dirección, ciudad y barrio). |
| **RF-06** | El sistema debe mostrar el catálogo organizado por categorías principales: Relojes, Perfumes y Accesorios. |
| **RF-07** | El sistema debe permitir al usuario filtrar los productos mediante subcategorías (ej. Alta gama, Réplicas, Hombre/Mujer, Gorras, Billeteras). |
| **RF-08** | El sistema debe permitir a los usuarios visualizar los detalles específicos de un producto mostrando nombre, precio, descripción, marca, stock e imagen. |
| **RF-09** | El sistema debe desplegar una sección de "También te puede gustar" o productos recomendados dentro del carrito y/o catálogo. |
| **RF-10** | El cliente debe poder agregar productos al carrito de compras desde el catálogo o desde el detalle del producto. |
| **RF-11** | El sistema debe conservar temporalmente los productos seleccionados utilizando almacenamiento local (LocalStorage). |
| **RF-12** | El cliente debe poder incrementar o decrementar la cantidad de un producto en el carrito, sujeto a stock disponible. |
| **RF-13** | El cliente debe poder remover productos individualmente del carrito de compras. |
| **RF-14** | El sistema debe calcular y actualizar automáticamente el costo total de los productos en el carrito cada vez que haya una modificación. |
| **RF-15** | El sistema debe permitir al usuario procesar la compra de los artículos guardados en el carrito. |
| **RF-16** | El sistema debe generar una confirmación de pedido y enviarla automáticamente a la línea de WhatsApp de ventas. |
| **RF-17** | El cliente debe poder consultar en su perfil el estado actual y el historial de sus compras previas. |

## Requerimientos del Administrador

| Código | Descripción |
| :--- | :--- |
| **RF-18** | El sistema debe validar el tipo de rol (id_rol) del usuario. Los administradores tendrán acceso al panel de control, mientras que los clientes estarán restringidos. |
| **RF-19** | El administrador debe poder ver listados, buscar y filtrar productos, además de crear, leer, actualizar, eliminar y desactivar (ocultar) productos del catálogo. |
| **RF-20** | El administrador debe poder ver listados, buscar y filtrar marcas, además de crear, editar, eliminar y desactivar las marcas y categorías/subcategorías del sistema. |
| **RF-21** | El administrador debe visualizar una lista detallada de pedidos, con la capacidad de buscar (por código de pedido) y filtrar por fecha, incluyendo los datos de envío y contacto. |
| **RF-22** | El administrador debe poder cambiar el estado de un pedido específico (Pendiente, Empacado, Enviado, Recibido, Entregado). |
| **RF-23** | El administrador debe poder consultar el listado de usuarios registrados en la plataforma y realizar búsquedas de clientes por nombre. |
| **RF-24** | El sistema debe usar alertas para notificar al usuario sobre eventos exitosos o errores. |
| **RF-25** | Toda la plataforma debe adaptarse correctamente a dispositivos móviles, tablets y computadoras de escritorio. |

## Requerimientos No Funcionales

| Código | Descripción | Categoría |
| :--- | :--- | :--- |
| **RNF-01** | **Arquitectura:** El código debe estar estructurado estrictamente bajo el patrón MVC (Modelo-Vista-Controlador). | Mantenibilidad |
| **RNF-02** | **Seguridad:** Todas las contraseñas de los usuarios deben ser encriptadas de forma segura (ej. algoritmo Bcrypt) antes de guardarse en la base de datos. | Seguridad |
| **RNF-03** | **Seguridad:** Todas las consultas a la base de datos deben utilizar sentencias preparadas (PDO) para evitar ataques de Inyección SQL. | Seguridad |
| **RNF-04** | **Tecnología:** El frontend de la aplicación debe estar construido utilizando HTML, CSS puro, Vanilla JavaScript, Bootstrap 5 y SweetAlert2, sin depender de frameworks JS pesados (como React o Angular). | Tecnológica |
| **RNF-05** | **Rendimiento:** Las hojas de estilo (CSS) deben implementar un sistema de *cache buster* para garantizar que las actualizaciones visuales impacten a los usuarios sin problemas de caché de navegador. | Rendimiento |
| **RNF-06** | **Diseño y Estética:** La interfaz debe proyectar exclusividad y lujo, utilizando paletas de colores oscuros (`#0a0a0a`) con acentos dorados (`#D4AF37`), y efectos modernos como *Glassmorphism*. | Usabilidad (UI/UX) |
| **RNF-07** | **Tipografía:** Se debe utilizar obligatoriamente la familia tipográfica moderna 'Montserrat' para mantener la identidad premium de la marca. | Usabilidad (UI/UX) |
| **RNF-08** | **Compatibilidad:** La aplicación web debe ser totalmente *responsive* y funcionar correctamente en navegadores modernos (Chrome, Safari, Edge, Firefox) tanto en móviles como en escritorio. | Compatibilidad |
