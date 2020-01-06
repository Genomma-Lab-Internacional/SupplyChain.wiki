El nombre de la base de datos es **supplychain**, para ver las credenciales para conectarse a esta base de datos ir al documento llamado `Credenciales` localizado en este mismo repositorio.

Cada proveedor tiene su propia base de datos individual, la cual cuenta con las siguientes características:

**Nombre de la tabla** `<Nombreproveedor>Inventario` = `AlbekInventario`

* `ID_<Nombreproveedor>` = `ID_Albek` (**int**)
* `SKUA` = `8000001C` (**varchar(255)**)
* `descripcion` = "suerox tapa" (**varchar(255)**)
* `cantidad` = `1500` (**int**)
* `provider` = `Albek` (**varchar(255)**)
* `created_at` = `2020-01-01 17:38:17` (**timestamps**)

Se cuenta también con una tabla llamada **MasterInventario** en la cual viven todos inventarios de cada uno de los proveedores.