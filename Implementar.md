# Recapito


## Diagrama de modelo relacional
![](https://github.com/juanesca/Equipo4_SAP_PPI2020/blob/master/Wiki_Images/Punto%233%20BD%20RECAPITO%20(1).jpg)
## Diagrama de modelo entidad relación
![](https://github.com/juanesca/Equipo4_SAP_PPI2020/blob/master/Wiki_Images/Diagrama%20sin%20t%C3%ADtulo%20(1).jpg)
## Servicios backend

<table>
  <tr>
    <th colspan="4">Nombre: Login</th>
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

“dirección”:
<br/>
“teléfono”:
<br/>
"favoritos":
<br/>
"recibos de compra":
<br/>
"más comprados":
<br/>
"foto de perfil":
<br/>
"cupones":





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

"id": 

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
    /Tiendas
<br/>


</td>
<td>

</td>
<td>
{

"array": TiendaT,
<br/>
"array": TiendaC

}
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
  /Productos/tiendatecnologia/TiendaComidas
</td>
<td>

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
   /Caracteristicas/DatosProducto/Pedidot

</td>
<td>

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
    /pedido/Primercuad/

</td>
<td>

{

“text”: string

}



</td>
<td>
{

"name": Nombre,
<br/>
"direction": Dirección,
<br/>
"phone": Teléfono

}
</td>
  </tr>
</table>

