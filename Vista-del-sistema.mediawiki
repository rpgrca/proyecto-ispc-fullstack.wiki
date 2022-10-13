== Vista del sistema ==

  - Landing page ---+---> Login (www.bidon.com.ar/login) (1)
                    |
                    +---> Registración (2)
                    |
                    +---> Recuperación de clave (3)
                    |
                    +---> Catálogo (4)
                    |
                    +---> Contacto (5)

  - Landing page ---+---> Perfil -------> Grabar cambios (6)
                    |
                    +---> Lotes propios (7)
                    |
                    +---> Catálogo (4)
                    |
                    +---> Contacto (6)

  - Landing page ---+---> Subasta de pujador (9)
                    |
                    +---> Compras (8)
                    |
                    +---> Perfil -------> Grabar cambios (6)
                    |
                    +---> Catálogo (4)
                    |
                    +---> Contacto (6)

  - Landing page ---+---> Perfil -------> Grabar cambios (6)
                    |
                    +---> Subasta de martillero (10)
                    |
                    +---> ABM pujadores ---+---> Alta de usuario (2)
                    |                      |
                    |                      +---> Modificación de usuario -------> Grabar cambios (6)
                    |
                    +---> AMB consignatarios ---+---> Alta de consignatario (11)
                    |                           |
                    |                           +---> Modificación de consignatario -------> Grabar cambios (6)
                    |
                    +---> ABM lotes ---+---> Alta de lote (12)
                    |                  |
                    |                  +---> Baja de lote (13)
                    |                  |
                    |                  +---> Modificación de lote (14)
                    |
                    +---> Publicidad (15)
                    |
                    +---> Catálogo (4)
                    |
                    +---> Contacto (5)


- Qué hay dentro de C(ontroller)
  - API / EP
  1. ingresar al sistema: /api/login (usuario, password) -> ok (guid, uuid)
  2. registrarse al sistema: /api/registrar (usuario, email, password) -> ok, error (ya existe usuario, ya existe mail)
  3. recuperación de credenciales: /api/recuperar (email) -> ok
  4. listado de catálogo: /api/catalogo -> ok
  5. contactar sitio: /api/contacto (nombre, email, asunto, texto) -> ok
  6. actualización de datos: /api/actualizar_perfil (usuario, email, password) -> ok, error (ya existe usuario, ya existe mail)
  7. listado de lotes y ventas por consignatario: /api/lotes (usuario) -> ok
  8. listado de compras por usuario: /api/compras (usuario) -> ok
  9. pujar: /api/pujas, /api/lote, /api/pujar
  10. subastar: /api/pujas, /api/lote, /api/acreditar
  11. ingresar consignatario al sistema: /api/registrar_consignatario
  12. ingresar lote al sistema: /api/crear_lote (título, descripción, usuario, base) -> ok
  13. quitar lote del sistema: /api/borrar_lote -> ok, error (no existe)
  14. modificar información del lote: /api/modificar_lote (título, descripción, usuario, base) -> ok
  15. modificación de publicidad para landing page: /api/publicar (título, imagen, descripción, fecha) -> ok


