# Estructura de la base de datos.  

**Nombre de la base de datos:** buenavista  
**Tablas:** users, customers, invoices.  

**Tabla users:**  
Esta tabla contendrá él o los usuarios que pueden acceder al sistema.  

**id:** campo para control interno del Framework.  
**username:** Nombre del usuario.  
**password:** Contraseña del usuario.  
**role:** Rol que desempeña el usuario, para la versión 0.1 se establecerán dos roles, administrador y operador.  
**created:** Se utiliza para establecer la fecha de creación del usuario.  
**modified:** Se utiliza para establecer la fecha de modificación del usuario.  

**Tabla customers:**  
Esta tabla contendrá los Clientes registrados.  

**id:** campo para control interno del Framework.  
**name:** Nombre del cliente.  
**lastname:** Apellido del cliente.  
**identification:** Número de identificación personal del Cliente.  
**email:** Correo electrónico del Cliente.  
**package:** Tipo de plan de Internet al que está suscrito el cliente.  
**price:** Precio del plan de Internet.  
**device:** Dispositivo que usa el cliente para conectarse a Internet.  
**cell_phone:** Número de celular del Cliente.  
**address:** Dirección del Cliente.  
**mac_address:** Dirección Física del Dispositivo que usa el Cliente para conectarse a Internet.  
**observation:** Utilizado para apuntar alguna nota del Cliente.  
**created:** Se utiliza para establer la fecha de creación del Cliente.  
**modified:** Se utiliza para establecer la fecha de modificación del usuario.  

**Tabla invoices:**  
Esta tabla contendrá los pagos que los clientes realizarán.  

**id:** campo para control interno del Framework.  
**customers_id:** Usado para vincular el Cliente a la tabla invoices.  
**invoice_no:** Establece el número de factura.  
**invoice_date:** Usado para colocar la fecha de facturación.  
**amount:** Monto a pagar.  
**pay_method:** Método de pago, el cual puede ser Efectivo, Depósito o Transferencia Bancaria.  
**pay_reference:** Referencia del Depósito o Transferencia.  
**status_id:** Status de la factura, donde usaremos los términos "Pagado" o "Pendiente".  