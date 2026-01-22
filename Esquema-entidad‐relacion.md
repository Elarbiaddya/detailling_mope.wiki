# Modelo Entidad–Relación (explicación)

La base de datos está diseñada para gestionar usuarios de un taller mecánico, sus vehículos, los servicios ofrecidos y las citas solicitadas.

Un usuario tiene un rol.

Un usuario puede tener uno o varios vehículos.

Un usuario puede tener varias citas.

Cada cita está asociada a un servicio normalmente pero también puede ser una cita sin servicio.

Los servicios son gestionados por el administrador.



# Tablas de la base de datos
## Tabla: Roles

Define los distintos roles del sistema (Admin, Cliente).

* ID – Identificador del rol

* Nombre – Nombre del rol



## Tabla: Usuarios

Almacena la información de los usuarios registrados.

* ID – Identificador del usuario

* Nombre – Nombre del usuario

* Email – Correo electrónico (único)

* Contraseña – Contraseña cifrada

* Rol ID – Rol asignado al usuario

* Fecha de creación – Fecha de alta del usuario

* Fecha de actualización – Última modificación



## Tabla: Vehículos

Guarda los vehículos asociados a cada usuario.

* ID – Identificador del vehículo

* Usuario ID – Usuario propietario del vehículo

* Marca – Marca del vehículo

* Modelo – Modelo del vehículo

* Matrícula – Matrícula del vehículo

* Año – Año de fabricación



## Tabla: Servicios

Contiene los servicios ofrecidos por el taller.

* ID – Identificador del servicio

* Nombre – Nombre del servicio

* Descripción – Descripción del servicio

* Precio – Precio del servicio

* Duración – Duración estimada en minutos



## Tabla: Citas

Registra las citas solicitadas por los clientes.

* ID – Identificador de la cita

* Vehículo ID – Vehículo asociado a la cita

* Servicio ID – Servicio solicitado

* Usuario ID – Usuario asociado a la cita

* Fecha de la cita – Fecha y hora de la cita

* Estado – Estado de la cita (pendiente, confirmada, cancelada, finalizada)

* Notas – Observaciones adicionales



# Relaciones entre tablas (para explicarlo fácil)

Rol (1) —— (N) Usuario

Usuario (1) —— (N) Vehículo

Usuario (1) —— (N) Cita

Servicio (1) —— (N) Cita

Vehiculo (1) —— (N) Cita


