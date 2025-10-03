BibliotecaDigitalMVC

Aplicación web para gestionar una biblioteca digital, desarrollada en C#, ASP.NET Core MVC y Entity Framework Core conectada a MySQL. Permite gestionar usuarios, libros y préstamos de forma digital.

Requisitos

.NET 8 SDK
 o superior

Visual Studio 2022
 o Visual Studio Code

MySQL Server

Navegador moderno (Chrome, Edge, Firefox)

1. Clonar el proyecto

``` bash
git clone <URL_DEL_REPOSITORIO>
cd BibliotecaDigitalMVC
``` 

2. Configurar la base de datos

Crear base de datos en MySQL:


``` bash
CREATE DATABASE BibliotecaDB;

``` 


Configurar la cadena de conexión en appsettings.json:


``` bash
{
  "ConnectionStrings": {
    "DefaultConnection": "server=localhost;database=BibliotecaDB;user=root;password=TU_CONTRASEÑA;"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}

``` 

 Reemplaza TU_CONTRASEÑA por la contraseña de tu usuario MySQL.

3. Instalar paquetes NuGet

Desde la terminal o el Package Manager Console:


``` bash
dotnet add package Microsoft.EntityFrameworkCore
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package Pomelo.EntityFrameworkCore.MySql


``` 

Pomelo.EntityFrameworkCore.MySql es el proveedor para MySQL.

Microsoft.EntityFrameworkCore.Design permite usar herramientas de migración.

4. Crear la base de datos con migraciones

Crear migración inicial:


```bash 
dotnet ef migrations add InitialCreate

``` 


Aplicar migración para crear tablas:


``` bash
dotnet ef database update

``` 


Esto creará las tablas de Usuarios, Libros y Préstamos según tu DbContext.

5. Ejecutar el proyecto


``` bash
dotnet run

``` 


Abre tu navegador en https://localhost:5001 (HTTPS) o http://localhost:5000 (HTTP)

La primera página que verás será el Dashboard (Home/Index) con estadísticas y botones para navegar a Usuarios, Libros y Préstamos.

6. Población manual de datos

Por ahora, el sistema no tiene datos iniciales.

Puedes agregar datos usando los formularios de la app:

Usuarios → Crear

Libros → Crear

Préstamos → Nuevo Préstamo

El sistema validará duplicados y stock disponible automáticamente.

7. Navegación

Dashboard: /Home/Index

Usuarios: /Usuario/Index / /Usuario/Create

Libros: /Libro/Index / /Libro/Create

Préstamos: /Prestamo/Index / /Prestamo/Create / /Prestamo/HistorialUsuario / /Prestamo/PrestamosLibro

8. Notas importantes

Si cambias la cadena de conexión, reinicia el proyecto para que se aplique.

Validaciones:

No se pueden duplicar usuarios ni libros.

No se puede prestar un libro sin ejemplares disponibles.

Todos los ViewModels se encuentran en Models (por ejemplo DashboardView.cs).
