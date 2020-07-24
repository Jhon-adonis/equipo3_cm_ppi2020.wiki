
Historias de usuario:
1.	Como trabajador independiente necesito saber el estado de mis productos para poder ofrecerlos con mayor facilidad
Criterios de aceptación
1.	visualizar los productos agotados con un “agotado” rojo
2.	visualizar los productos disponibles al principio de la lista
Documentar pruebas de aceptación 
Dado que el inventario registra un producto
Y mi cuenta está registrada
Y la cantidad de un producto es cero (0)
Cuando el usuario de la cuenta visualice el inventario 
Entonces El producto se mostrara “agotado”
Y Aparecerá al final de la lista
Y no podrá ser agregado a una factura

Dado que el inventario registra un producto
Y mi cuenta está registrada
Y la cantidad de un producto es mayor que cero (0)
Cuando el usuario de la cuenta visualice el inventario 
Entonces El producto se mostrara “Disponible”
Y Aparecerá al Principio de la lista
Y  podrá ser agregado a una factura

Dado que el inventario registra un producto
Y mi cuenta está registrada
Cuando el usuario de la cuenta visualice el inventario 
Entonces El producto mostrara “precio:”


Historia de usuario
2. Como trabajador independiente quiero modificar mi inventario para manejarlo de acuerdo a mis necesidades.
Criterios de aceptación
1.	permitir añadir productos con las especificaciones requeridas(precio, cantidad, proveedor)
2.	permitir eliminar productos
Documentar pruebas de aceptación 
Dado que el inventario registra un producto
Y mi cuenta está registrada
Y se encuentra en la ventana “inventario”
Cuando el usuario presione “añadir producto”
Entonces Se mostrará un nuevo producto en blanco
Y deberá ser nombrado
Y guardado

Dado que el inventario registra un producto
Y mi cuenta está registrada
Y se encuentra en la ventana “inventario”
Cuando el usuario presione “eliminar producto”
Entonces Se preguntará si “se desea eliminar el producto”
Y El producto será eliminado
Historia de usuario
3.	como trabajador independiente necesito guardar facturas para llevar un control de venta
Criterios de aceptación
1.	permitir generar facturas
2.	permitir guardar facturas
3.	permitir descartar facturas
4.	actualizar cantidad de productos disponibles y vendidos al generar factura
Documentar pruebas de aceptación 
Dado que el inventario registra un producto
Y mi cuenta está registrada
Y se encuentra en la ventana “factura”
Cuando el usuario presione “generar factura”
Entonces se mostrará una plantilla de factura 
Y Permitirá añadir productos disponibles en el inventario
Y guardar la factura
Y se actualizará la cantidad de productos disponibles

Dado que el inventario registra un producto
Y mi cuenta está registrada
Y se encuentra en la ventana “factura”
Cuando el usuario presione “generar factura”
Entonces se mostrará una plantilla de factura 
Y Permitirá añadir productos disponibles en el inventario
Y descartar la factura





Historia de usuario
4. como usuario requiero ser identificado para evitar que alguien más tenga acceso a mis datos
Criterios de aceptación
1.	generar nombre de usuario
2.	generar contraseña
3.	registro por medio de correo
Documentar pruebas de aceptación 
Dado que la aplicación ha sido abierta
Y se encuentra en la pantalla principal
Cuando el usuario seleccione “registro” 
Entonces se pedirán datos personales
Y Los datos serán validados
Y La cuenta será registrada

Dado que la aplicación ha sido abierta
Y se encuentra en la pantalla principal
Cuando el usuario seleccione “iniciar sesión” 
Entonces se pedirán datos de cuenta
Y la cuenta será validada
Y La el usuario podrá ingresar

Historia de usuario
      5. como trabajador independiente necesito enviar las facturas a mis clientes para garantizar la compra
Criterios de aceptación
1.	enviar facturas
2.	opción imprimir facturas
Documentar pruebas de aceptación 
Dado que una factura fue generada
Y guardada
Cuando El usuario presione “enviar”
Entonces Podrá ingresar un correo destinatario
Y La factura será enviada




Historia de usuario
     6. como usuario quiero visualizar el proveedor de mis productos para conocer el origen del producto
Criterios de aceptación
1.	mostrar el nombre del proveedor en el producto
2.	visualizar datos del proveedor como: teléfono - correo - dirección.
Documentar pruebas de aceptación 
Dado que el inventario registra un producto
Y en las especificaciones de esté se especifica un proveedor
Cuando El usuario presione el nombre del proveedor 
Entonces mostrarán datos de este como el correo, número y dirección





















