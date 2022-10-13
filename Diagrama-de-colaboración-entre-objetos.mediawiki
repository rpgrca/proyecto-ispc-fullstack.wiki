== Definición del modelo del sistema ==

* Usuario: Existen tres tipos de usuarios en el sistema, a saber:
** ''Martillero'' (único en el sistema y que tiene jerarquía de administrador, creado al momento de instalar el sistema)
** ''Consignatario'' (cuyas cuentas son creadas por el usuario ''Martillero'')
** ''Pujador'' (cuyas cuentas son creadas por los pujadores mediante la página de registración).

* Artículo: Un artículo representa un objeto presentado por el consignatario al martillero cuyo estado ha sido verificado, tasado e ingresado al sistema pero que todavía no ha sido puesto en subasta.

* Lote: Es un artículo puesto a la venta en la siguiente subasta.

* Subasta: Es el proceso por el cual una lista de lotes es presentada a los pujadores en un orden predeterminado donde cada uno puede ser vendido a la puja más alta o puede quedar vacante.

* Puja: Es la acción por parte del pujador de aumentar el precio del lote actual a la venta.

* Venta: Es la puja más alta para un determinado lote que ha sido aceptada por el martillero.

== Diagrama de colaboración entre clases ==

* Una puja es la relación entre un pujador y un lote por un monto determinado.
[[https://user-images.githubusercontent.com/15602473/195485815-f2411da6-c4dd-42d4-a362-19d30bb3bbb6.png]]

* Un lote es la relación entre una subasta y un artículo consignado.
[[https://user-images.githubusercontent.com/15602473/195485970-11b9e4be-bfcb-4bf5-8287-39c37dc86024.png]]

* Un artículo es mercadería consignada al martillero por parte del consignatario.
[[https://user-images.githubusercontent.com/15602473/195485250-c7f8f74c-9bc4-4e8d-9208-6c871805c81a.png]]

* Una subasta es la venta de un conjunto de lotes a través de pujas por parte de pujadores.
[[https://user-images.githubusercontent.com/15602473/195485521-64e5d032-7818-4917-a472-3f10aa5bd385.png]]

* Una venta es la puja ganadora de un lote.
[[https://user-images.githubusercontent.com/15602473/195485658-9d7db2c5-0c4e-4303-9954-b5013a9bea94.png]]

* El diagrama completo:
[[https://user-images.githubusercontent.com/15602473/195484511-53dcf55c-1431-4262-a219-af83020e3509.png]]
