# Diseño de Base de Datos y Diagramas - SmartBooking Solutions

## 1. Descripción General
El modelo de datos de **SmartBooking Solutions** está diseñado en **MySQL 8.0** bajo el esquema `smartbooking_solutions` (`utf8mb4_unicode_ci`) para gestionar el acceso de usuarios, la disponibilidad de salas de coworking y la reserva de franjas horarias sin conflictos.

---

## 2. Entidades Principales

### `usuario`
Almacena las credenciales, el estado de habilitación y el nivel de acceso de cada persona en el sistema.
* **`id`** (`INT UNSIGNED`, PK, `AUTO_INCREMENT`): Identificador único del usuario.
* **`nombre`** (`VARCHAR(100)`, `NOT NULL`): Nombre completo del usuario.
* **`email`** (`VARCHAR(150)`, `NOT NULL`, `UNIQUE`): Correo electrónico de acceso (único en el sistema).
* **`password_hash`** (`VARCHAR(255)`, `NOT NULL`): Contraseña encriptada.
* **`rol`** (`VARCHAR(10)`, `NOT NULL`, `DEFAULT 'USER'`): Rol de permisos (`ADMIN` o `USER`).
* **`activo`** (`BOOLEAN`, `NOT NULL`, `DEFAULT TRUE`): Indica si la cuenta está habilitada para operar.
* **`creado_en`** (`DATETIME`, `NOT NULL`, `DEFAULT CURRENT_TIMESTAMP`): Fecha y hora de alta.

### `sala`
Representa los espacios físicos disponibles para reservar en el coworking.
* **`id`** (`INT UNSIGNED`, PK, `AUTO_INCREMENT`): Identificador único de la sala.
* **`nombre`** (`VARCHAR(120)`, `NOT NULL`, `UNIQUE`): Nombre identificador de la sala.
* **`capacidad`** (`INT UNSIGNED`, `NOT NULL`, `CHECK (capacidad > 0)`): Cantidad máxima de personas permitidas.
* **`descripcion`** (`VARCHAR(255)`, `NULL`): Equipamiento y características generales de la sala.
* **`estado`** (`VARCHAR(15)`, `NOT NULL`, `DEFAULT 'DISPONIBLE'`): Estado operativo (`DISPONIBLE`, `MANTENIMIENTO` o `INACTIVA`).
* **`creado_en`** (`DATETIME`, `NOT NULL`, `DEFAULT CURRENT_TIMESTAMP`): Fecha y hora de creación.

### `reserva`
Registra cada solicitud de uso de una sala por parte de un usuario en una fecha y rango horario determinados.
* **`id`** (`INT UNSIGNED`, PK, `AUTO_INCREMENT`): Identificador único de la reserva.
* **`usuario_id`** (`INT UNSIGNED`, FK -> `usuario.id`, `NOT NULL`): Usuario que realiza la reserva.
* **`sala_id`** (`INT UNSIGNED`, FK -> `sala.id`, `NOT NULL`): Sala reservada.
* **`fecha`** (`DATE`, `NOT NULL`): Día de la reserva.
* **`hora_inicio`** (`TIME`, `NOT NULL`): Hora de comienzo del turno.
* **`hora_fin`** (`TIME`, `NOT NULL`): Hora de finalización del turno.
* **`estado`** (`VARCHAR(15)`, `NOT NULL`, `DEFAULT 'CONFIRMADA'`): Estado de la reserva (`CONFIRMADA`, `CANCELADA` o `COMPLETADA`).
* **`motivo`** (`VARCHAR(200)`, `NULL`): Descripción breve o finalidad de la reunión/uso.
* **`creado_en`** (`DATETIME`, `NOT NULL`, `DEFAULT CURRENT_TIMESTAMP`): Marca temporal de registro.

---

## 3. Reglas de Negocio e Integridad

1. **Control de Roles (`ADMIN` vs `USER`):**
   * **`ADMIN`**: Puede crear, editar y cambiar el estado de las salas, además de visualizar o cancelar cualquier reserva del sistema.
   * **`USER`**: Puede consultar las salas disponibles y crear, visualizar o cancelar únicamente sus propias reservas.
2. **Validación de Rango Horario:**
   * Toda reserva debe cumplirse dentro de una misma fecha con `hora_fin > hora_inicio` (reforzado a nivel motor mediante `CHECK (hora_fin > hora_inicio)`).
3. **Disponibilidad de Sala:**
   * Solo pueden recibir nuevas reservas las salas cuyo estado sea `DISPONIBLE`.
4. **Regla Anti-Solapamiento Temporal:**
   * Para una misma `sala_id` y `fecha`, considerando las reservas vigentes (`estado = 'CONFIRMADA'`), no se permite registrar un nuevo intervalo `[nueva_inicio, nueva_fin]` que se superponga con un intervalo existente `[existente_inicio, existente_fin]`.
   * Condición matemática de conflicto evaluada en el backend:
    * Condición lógica de conflicto evaluada en el backend:
  `hora_inicio_nueva < hora_fin_existente` **AND** `hora_fin_nueva > hora_inicio_existente`
   * Si dos reservas solo se tocan en el límite exacto (por ejemplo, una termina a las `11:00` y la siguiente empieza a las `11:00`), **no hay solapamiento** y ambas son válidas.
5. **Integridad Referencial:**
   * Las claves foráneas `usuario_id` y `sala_id` operan con `ON DELETE RESTRICT` y `ON UPDATE CASCADE` para evitar eliminar usuarios o salas que posean historial de reservas asociado.

---

## 4. Diagramas del Sistema

### Diagrama Entidad-Relación (DER)
<img width="575" height="905" alt="Diagrama Entidad-Relación (DER) drawio" src="https://github.com/user-attachments/assets/921cccb5-306c-4dee-abe9-4c83ff3d7bfc" />


### Modelo Relacional

<img width="1282" height="838" alt="Modelo Relacional drawio" src="https://github.com/user-attachments/assets/4c50f501-f6a4-4dc4-90ac-a9fcb6c6db64" />

### Diagrama de Clases
<img width="465" height="685" alt="Diagrama de Clases drawio" src="https://github.com/user-attachments/assets/fddbb7e1-de2d-48ea-a63c-308bcf14bbb1" />
