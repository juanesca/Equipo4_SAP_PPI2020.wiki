# Recapito


## Diagrama de modelo relacional
![](https://github.com/juanesca/Equipo4_SAP_PPI2020/blob/master/Wiki_Images/Punto%233%20BD%20RECAPITO.jpg)
## Servicios backend

<table>
  <tr>
    <th colspan="4">Nombre: Inicio</th>
  </tr>
  <tr>
    <td colspan="4">Objetivo: un usuario se encontrara con la primera pantalla, la cual contiene el título y el
logo del proyecto, y podrá acceder a visualizar nuestras tiendas.</td>
  </tr>
  <tr>
    <td>Método</td>
    <td>Url</td>
    <td>Parámetros</td>
    <td>Datos</td>
  </tr>
  <tr>
    <td>
   GET
</td>
<td>
    /Inicio
</td>
<td>
{

“body”:

}
</td>
<td>
</td>
  </tr>
</table>
<table>
  <tr>
    <th colspan="4">Nombre: Bienvenida</th>
  </tr>
  <tr>
    <td colspan="4">Objetivo: el usuario ingresa usuario y crea una contraseña para poder autenticarse y
acceder a las funcionalidades de la aplicación, o puede registrase con Google o con
Facebook.</td>
  </tr>
  <tr>
    <td>Método</td>
    <td>Url</td>
    <td>Parámetros</td>
    <td>Datos</td>
  </tr>
  <tr>
    <td>
   POST
</td>
<td>
    /Login
</td>
<td>

{

&quot;email&quot; : string,
<br/>
&quot;password&quot; : string

}

</td>
<td>
{

 "auth": boolean,
<br/>
 "status": string,
<br/>
 "token": string

}

</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="4">Nombre: Perfil de usuario</th>
  </tr>
  <tr>
    <td colspan="4">Objetivo: el usuario tiene derecho, a cambiar su foto de perfil, ver sus favoritos, agregar su dirección y teléfono, observar sus cupones, sus más comprados y sus recibos de compra.</td>
  </tr>
  <tr>
    <td>Método</td>
    <td>Url</td>
    <td>Parámetros</td>
    <td>Datos</td>
  </tr>
  <tr>
    <td>
   POST
</td>
<td>
    /Perfil
</td>
<td>
{

“button”:
<br/>
“text”: string,
<br/>
"submit":

}


</td>
<td>
</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="4">Nombre: Categorías </th>
  </tr>
  <tr>
    <td colspan="4">Objetivo: el usuario le dará en el menú desplegable, para ver nuestras categorías, el podrá hacer su elección y dirigirse a tiendas tecnología, o a tiendas comidas.</td>
  </tr>
  <tr>
    <td>Método</td>
    <td>Url</td>
    <td>Parámetros</td>
    <td>Datos</td>
  </tr>
  <tr>
    <td>
  GET
</td>
<td>
    /Categorias
</td>
<td>

{

"search":
<br/>
"navbar-toggler-icon":

}

</td>
<td>
</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="4">Nombre: Tiendas </th>
  </tr>
  <tr>
    <td colspan="4">Objetivo: el usuario registrado podrá escoger la tienda que le interese.</td>
  </tr>
  <tr>
    <td>Método</td>
    <td>Url</td>
    <td>Parámetros</td>
    <td>Datos</td>
  </tr>
  <tr>
    <td>
 GET
</td>
<td>
    /TiendaC
<br/>
/TiendaT

</td>
<td>

</td>
<td>
</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="4">Nombre: Productos</th>
  </tr>
  <tr>
    <td colspan="4">Objetivo: el usuario registrado podrá ver con libertad los productos que contiene cada tienda, y a su vez ver lo que contiene cada producto.</td>
  </tr>
  <tr>
    <td>Método</td>
    <td>Url</td>
    <td>Parámetros</td>
    <td>Datos</td>
  </tr>
  <tr>
    <td>
   POST
</td>
<td>
    /tiendatecnologia
<br/>
/TiendaComidas

</td>
<td>

{

}




</td>
<td>
</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="4">Nombre: Características del producto</th>
  </tr>
  <tr>
    <td colspan="4">Objetivo: el usuario registrado podrá visualizar las características, ver el costo del producto, tener derecho a un chat, y poder hacer un pedido.</td>
  </tr>
  <tr>
    <td>Método</td>
    <td>Url</td>
    <td>Parámetros</td>
    <td>Datos</td>
  </tr>
  <tr>
    <td>
   POST
</td>
<td>
    /DatosProducto
<br/>
/Pedidot

</td>
<td>

{

“button”:

}




</td>
<td>
</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="4">Nombre: Pedido</th>
  </tr>
  <tr>
    <td colspan="4">Objetivo:  el usuario registrado puede reconocer su medio de pago, conocer su costo final, ver su producto, y depositar sus datos.</td>
  </tr>
  <tr>
    <td>Método</td>
    <td>Url</td>
    <td>Parámetros</td>
    <td>Datos</td>
  </tr>
  <tr>
    <td>
   POST
</td>
<td>
    /Primercuad
<br/>
/

</td>
<td>

{

“text”: string
<br/>
“button”: 

}



</td>
<td>
</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="4">Nombre: Compra</th>
  </tr>
  <tr>
    <td colspan="4">Objetivo: el usuario registrado podrá darse cuenta de que su compra fue realizada con éxito.</td>
  </tr>
  <tr>
    <td>Método</td>
    <td>Url</td>
    <td>Parámetros</td>
    <td>Datos</td>
  </tr>
  <tr>
    <td>
  GET
</td>
<td>
    /FnCompra
</td>
<td>

{

 "submit":

}




</td>
<td>
</td>
  </tr>
</table>
