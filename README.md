# 👟 ZAPATOSCRAK
## Sistema de venta  de zapatos

**Proyecto académico – 2026**  

| | |
|---|---|
| Institución | Instituto de Educación Superior Tecnológico Público Santa Lucía |
| Programa de estudios | Arquitectura de Plataformas y Servicios de Tecnologías de la Información |
| Semestre | IV |
| Curso | Análisis y Diseño de Sistemas |
| Docente | Rene Choqquetinco Mamani |
| Estudiante | Mario Rene Apaza Mamani |

# 1. DESCRIPCIÓN DEL SISTEMA

ZAPATOSCRAK es un sistema web para administrar una tienda de zapatos. Permite gestionar productos, clientes, proveedores, compras, ventas, pagos, inventario y reportes.

# 2. TECNOLOGÍAS UTILIZADAS

- PHP
- HTML
- CSS
- MySQL
- XAMPP
- HeidiSQL
- GitHub

# 3. REQUISITOS

- Computadora con Windows.
- XAMPP instalado.
- HeidiSQL o phpMyAdmin.
- Navegador web.
- Proyecto ZAPATOSCRAK descargado.

# 4. INSTALACIÓN Y EJECUCIÓN (8 PASOS)

## PASO 1. Descargar el proyecto

Descargar el archivo ZIP del sistema ZAPATOSCRAK.

## PASO 2. Descomprimir el proyecto

Extraer el archivo ZIP en una carpeta.

## PASO 3. Copiar la carpeta

Pegar la carpeta del proyecto dentro de:

```text
C:\xampp\htdocs\
```

## PASO 4. Iniciar XAMPP

Abrir XAMPP Control Panel e iniciar:

```text
Apache
MySQL
```

## PASO 5. Crear la base de datos

Abrir el navegador:

```text
http://localhost/phpmyadmin
```

Crear la base de datos con el nombre indicado en el proyecto.

## PASO 6. Importar la base de datos

1. Seleccionar la base de datos.
2. Pulsar Importar.
3. Seleccionar el archivo SQL del proyecto.
4. Ejecutar la importación.

## PASO 7. Configurar la conexión

Abrir el archivo de conexión PHP y verificar los datos:

```php
$host = "localhost";
$user = "root";
$password = "";
$database = "NOMBRE_DE_LA_BASE_DE_DATOS";
```

Usar el nombre real definido en el archivo SQL.

## PASO 8. Ejecutar el sistema

Abrir el navegador:

```text
http://localhost/ZAPATOSCRAK/
```

Si la carpeta tiene otro nombre, reemplazarlo en la dirección.

---

# 5. MÓDULOS DEL SISTEMA (9 MÓDULOS)

## MÓDULO 1. USUARIOS
- Crear cuenta.
- Iniciar sesión.
- Cerrar sesión.

## MÓDULO 2. PRODUCTOS
- Registrar zapatos.
- Editar productos.
- Eliminar productos.
- Registrar marca, modelo, talla y color.
- Registrar precios en soles.
- Mostrar imágenes.

## MÓDULO 3. CLIENTES
- Registrar clientes.
- Editar información.
- Consultar clientes.

## MÓDULO 4. PROVEEDORES
- Registrar proveedores.
- Actualizar datos.
- Consultar proveedores.

## MÓDULO 5. COMPRAS
- Registrar compras.
- Registrar cantidades.
- Controlar ingresos de mercadería.

## MÓDULO 6. VENTAS
- Seleccionar zapatos.
- Registrar cantidades.
- Calcular importes.
- Registrar clientes.
- Guardar ventas.

## MÓDULO 7. INVENTARIO
- Consultar existencias.
- Controlar entradas.
- Controlar salidas.
- Revisar stock disponible.

## MÓDULO 8. MÉTODOS DE PAGO
- Efectivo.
- Yape.
- Plin.
- Tarjeta.
- Registrar comprobantes y estados de pago.

**Nota:** los pagos reales mediante Yape, Plin o tarjeta requieren integración con sus proveedores correspondientes.

## MÓDULO 9. REPORTES
- Reporte de ventas.
- Reporte de productos.
- Reporte de inventario.
- Consulta de movimientos.

---

# 6. PRUEBAS DEL SISTEMA (10 PRUEBAS)

| N.º | Prueba | Resultado esperado |
|---|---|---|
| 1 | Crear cuenta | Registrar usuario |
| 2 | Iniciar sesión | Acceder al sistema |
| 3 | Registrar zapatos | Guardar producto |
| 4 | Registrar cliente | Guardar cliente |
| 5 | Registrar proveedor | Guardar proveedor |
| 6 | Registrar compra | Actualizar stock |
| 7 | Registrar venta | Guardar venta |
| 8 | Consultar inventario | Mostrar existencias |
| 9 | Registrar pago | Guardar método de pago |
| 10 | Consultar reportes | Mostrar información |

Las pruebas deben ejecutarse y sus resultados reales deben documentarse.

---

# 7. SOLUCIÓN DE ERRORES

### Apache no inicia
Revisar los puertos y la configuración de XAMPP.

### MySQL no inicia
Verificar el servicio y el puerto 3306.

### Error de conexión
Revisar el usuario, contraseña y nombre de la base de datos.

### El sistema no abre
Verificar Apache, la carpeta htdocs y la dirección local.

---

# 8. OBJETIVO GENERAL

Desarrollar un sistema web para mejorar la administración de una tienda de zapatos, facilitando el registro de ventas, el control de inventario y la gestión de clientes y proveedores.

# 9. CONCLUSIONES

El sistema ZAPATOSCRAK permite organizar las operaciones de una tienda de calzados mediante herramientas informáticas y una base de datos MySQL.


**Proyecto:** ZAPATOSCRAK 
**Año:** 2026.
