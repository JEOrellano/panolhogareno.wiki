# Welcome to the PanolHerramientas wiki!

Bienvenido a la Wiki de pañol herramientas para el hogar App.

# Documentación

Bienvenidos a la documentacion de pañol herramientas para el hogar App.

## Maquetacion Figma [Proyecto Figma](https://www.figma.com/design/2BbMyfeatbuQAzw2UiZtlu/Pa%C3%B1ol?m=auto&t=ytHVMgU22NBWf5CS-1)
* Style Guide

![StyleGuide](https://github.com/user-attachments/assets/6a2b32c2-7840-4b57-bd93-4e47b05cf073)

* Layouts

![Layouts](https://github.com/user-attachments/assets/ddcc04cc-25fe-413c-8c52-1869053a6ef1)

*  PrototypeMovil [Prototipo Movil](https://www.figma.com/proto/2BbMyfeatbuQAzw2UiZtlu/Pa%C3%B1ol?node-id=11-2765&node-type=frame&t=iUs4gUxmqGRyeSl3-1&scaling=min-zoom&content-scaling=fixed&page-id=11%3A2764&starting-point-node-id=11%3A2765)

![PrototipeMovil](https://github.com/user-attachments/assets/69b32052-b98a-403c-80ed-3dd7f36dd620)


## Diagramas [draw.io diagramas](https://drive.google.com/file/d/11vRBXk7B0TsjTN8p8skmzEY8B4T-T29l/view?usp=drive_link)
* Diagrama Casos de Uso

![Diagramas PANOL-D Casos de Uso drawio](https://github.com/user-attachments/assets/7eee7365-5ae9-40e3-9c0a-51013fa11989)

* Diagrama de Clases

![Diagramas PANOL-D de Clases drawio](https://github.com/user-attachments/assets/c5d65295-be51-4770-9c08-66380d71607d)

* Diagrama Lógico

![Diagramas PANOL-Diagrama Logico drawio](https://github.com/user-attachments/assets/589eaafb-22af-487e-9018-db347ef3c774)

* Diagrama Conceptual DER (CHEN)

![Diagramas PANOL-DER drawio](https://github.com/user-attachments/assets/fee9a822-e46d-43e9-8539-1f1d78805ca2)

* Diagrama Físico

![Diagramas PANOL-Diagrama Fisico drawio](https://github.com/user-attachments/assets/c8fe222d-3ae9-4442-9268-25ccc8765291)

## Scripts BD MySQL y SQLite
* Script MySQL [Script MySQL](https://drive.google.com/file/d/1Q3tZIjIKc9HPF6QnfBRBCjWoZhtHRzTK/view?usp=drive_link)

`
-- CREATE DATABASE IF NOT EXISTS DB_PANOL;
-- USE DB_PANOL;
-- DROP DATABASE IF EXISTS DB_PANOL;

-- DROP TABLE IF EXISTS Inventario;
CREATE TABLE IF NOT EXISTS Inventario(
id BIGINT NOT NULL AUTO_INCREMENT,
nombre VARCHAR(255) NOT NULL DEFAULT 'NOMBRE',
descripcion VARCHAR(255) NOT NULL DEFAULT 'DESCRIPCION',
ubicacion VARCHAR(255) NOT NULL DEFAULT 'DEPOSITO',
foto VARCHAR(255) NOT NULL DEFAULT 'img_item_default',
estado TINYINT(1) NOT NULL DEFAULT 1,
CONSTRAINT PK_Inventario PRIMARY KEY(id),
CONSTRAINT CK_Inventario_ubicacion CHECK(ubicacion='DEPOSITO' OR ubicacion='PRESTADO')
)ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 AUTO_INCREMENT=1;

-- DROP TABLE IF EXISTS Usuario;
CREATE TABLE IF NOT EXISTS Usuario(
nombreUsuario CHAR(255) NOT NULL,
clave VARCHAR(255) NOT NULL DEFAULT 'Clave1234@',
nombre VARCHAR(255) NOT NULL DEFAULT 'NOMBRE',
apellido VARCHAR(255) NOT NULL DEFAULT 'APELLIDO',
rol VARCHAR(255) NOT NULL DEFAULT 'PRESTATARIO',
foto VARCHAR(255) NOT NULL DEFAULT 'img_avatar_default',
estado TINYINT(1) NOT NULL DEFAULT 1,
CONSTRAINT PK_Usuario PRIMARY KEY(nombreUsuario),
CONSTRAINT CK_Usuario_rol CHECK(rol = 'ADMIN' OR rol = 'PRESTATARIO')
)ENGINE = InnoDB DEFAULT CHARSET = utf8mb4 AUTO_INCREMENT = 1;

-- DROP TABLE IF EXISTS Admin;
CREATE TABLE IF NOT EXISTS Admin(
id BIGINT NOT NULL AUTO_INCREMENT,
estado TINYINT(1) NOT NULL DEFAULT 1,
id_usuario CHAR(255) NOT NULL,
CONSTRAINT PK_Admin PRIMARY KEY(id),
CONSTRAINT FK_Admin_Usuario FOREIGN KEY(id_usuario) REFERENCES Usuario(nombreUsuario),
CONSTRAINT UK_Admin_idusuario UNIQUE(id_usuario)
)ENGINE = InnoDB DEFAULT CHARSET = utf8mb4 AUTO_INCREMENT = 1;

-- DROP TABLE IF EXISTS Prestatario;
CREATE TABLE IF NOT EXISTS Prestatario(
id BIGINT NOT NULL AUTO_INCREMENT,
estado TINYINT(1) NOT NULL DEFAULT 1,
id_usuario CHAR(255) NOT NULL,
CONSTRAINT PK_Prestatario PRIMARY KEY(id),
CONSTRAINT FK_Prestatario_Usuario FOREIGN KEY(id_usuario) REFERENCES Usuario(nombreUsuario),
CONSTRAINT UK_Prestatario_idusuario UNIQUE(id_usuario)
)ENGINE = InnoDB DEFAULT CHARSET = utf8mb4 AUTO_INCREMENT = 1;

-- DROP TABLE IF EXISTS Prestamo
CREATE TABLE IF NOT EXISTS Prestamo(
id BIGINT NOT NULL AUTO_INCREMENT,
fechaSolicitud DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
fechaDevolucion DATETIME NOT NULL DEFAULT (CURRENT_TIMESTAMP + INTERVAL 3 DAY),
estadoPrestamo VARCHAR(255) NOT NULL DEFAULT 'ACEPTADO',
estado TINYINT(1) NOT NULL DEFAULT 1,
id_inventario BIGINT NOT NULL,
id_prestatario BIGINT NOT NULL,
CONSTRAINT PK_Prestamo PRIMARY KEY(id),
CONSTRAINT FK_Prestamo_Inventario FOREIGN KEY(id_inventario) REFERENCES Inventario(id),
CONSTRAINT FK_Prestamo_Prestatario FOREIGN KEY(id_prestatario) REFERENCES Prestatario(id),
CONSTRAINT CK_Prestamo_estadoPrestamo CHECK(estadoPrestamo = 'ACEPTADO' OR estadoPrestamo = 'CONCLUIDO')
)ENGINE = InnoDB DEFAULT CHARSET = utf8mb4 AUTO_INCREMENT = 1;

/*
INSERT INTO	Inventario(estado)
VALUES(1);

INSERT INTO	Usuario(nombreUsuario)
VALUES("Nombre1Apellido1");

INSERT INTO	Prestatario(id_usuario)
VALUES("Nombre1Apellido1");

INSERT INTO	Prestamo(id_inventario,id_prestatario)
VALUES(1,1);

SELECT * FROM Inventario;
SELECT * FROM Usuario;
SELECT * FROM  Prestatario;
SELECT * FROM Prestamo;
*/

`
* Script SQLite [Script SQLite](https://drive.google.com/file/d/1-5D52Tuc8dlUfQHpSkbnASyVtHng9aNx/view?usp=sharing)

`
--DROP TABLE IF EXISTS Inventario;
CREATE TABLE IF NOT EXISTS Inventario(
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    nombre TEXT NOT NULL DEFAULT 'NOMBRE',
    descripcion TEXT NOT NULL DEFAULT 'DESCRIPCION',
    ubicacion TEXT NOT NULL DEFAULT 'DEPOSITO',
    foto TEXT NOT NULL DEFAULT 'img_item_default.jpg',
    estado INTEGER NOT NULL DEFAULT 1,
    CONSTRAINT CK_Inventario_ubicacion CHECK(ubicacion IN ('DEPOSITO', 'PRESTADO'))
);

--DROP TABLE IF EXISTS Usuario;
CREATE TABLE IF NOT EXISTS Usuario(
    nombreUsuario TEXT NOT NULL,
    clave TEXT NOT NULL DEFAULT 'Clave1234@',
    nombre TEXT NOT NULL DEFAULT 'NOMBRE',
    apellido TEXT NOT NULL DEFAULT 'APELLIDO',
    rol TEXT NOT NULL DEFAULT 'PRESTATARIO',
    foto TEXT NOT NULL DEFAULT 'img_avatar_default.jpg',
    estado INTEGER NOT NULL DEFAULT 1,
    CONSTRAINT PK_Usuario PRIMARY KEY(nombreUsuario),
    CONSTRAINT CK_Usuario_rol CHECK(rol IN ('ADMIN', 'PRESTATARIO'))
);

--DROP TABLE IF EXISTS Admin;
CREATE TABLE IF NOT EXISTS Admin(
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    estado INTEGER NOT NULL DEFAULT 1,
    id_usuario TEXT NOT NULL,
    CONSTRAINT FK_Admin_Usuario FOREIGN KEY(id_usuario) REFERENCES Usuario(nombreUsuario),
    CONSTRAINT UK_Admin_idusuario UNIQUE(id_usuario)
);

--DROP TABLE IF EXISTS Prestatario;
CREATE TABLE IF NOT EXISTS Prestatario(
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    estado INTEGER NOT NULL DEFAULT 1,
    id_usuario TEXT NOT NULL,
    CONSTRAINT FK_Prestatario_Usuario FOREIGN KEY(id_usuario) REFERENCES Usuario(nombreUsuario),
    CONSTRAINT UK_Prestatario_idusuario UNIQUE(id_usuario)
);

--DROP TABLE IF EXISTS Prestamo;
CREATE TABLE IF NOT EXISTS Prestamo(
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    fechaSolicitud DATETIME NOT NULL DEFAULT (DATETIME('now', 'localtime')),
    fechaDevolucion DATETIME NOT NULL DEFAULT (DATETIME('now', 'localtime','+3 days')),
    estadoPrestamo TEXT NOT NULL DEFAULT 'ACEPTADO',
    estado INTEGER NOT NULL DEFAULT 1,
    id_inventario INTEGER NOT NULL,
    id_prestatario INTEGER NOT NULL,
    CONSTRAINT FK_Prestamo_Inventario FOREIGN KEY(id_inventario) REFERENCES Inventario(id),
    CONSTRAINT FK_Prestamo_Prestatario FOREIGN KEY(id_prestatario) REFERENCES Prestatario(id),
    CONSTRAINT CK_Prestamo_estadoPrestamo CHECK(estadoPrestamo IN ('ACEPTADO', 'CONCLUIDO'))
);

--PRUEBAS VARIAS
/*
INSERT INTO	Inventario(estado)
VALUES(1);

INSERT INTO	Usuario(nombreUsuario)
VALUES("Nombre1Apellido1");

INSERT INTO	Prestatario(id_usuario)
VALUES("Nombre1Apellido1");

INSERT INTO	Prestamo(id_inventario,id_prestatario)
VALUES(1,1);

SELECT * FROM Inventario;
SELECT * FROM Usuario;
SELECT * FROM  Prestatario;
SELECT * FROM Prestamo;

SELECT * FROM Prestamo WHERE fechaSolicitud >= '2024-12-13';

SELECT DATETIME('now','localtime');
SELECT datetime(DATETIME(), '3 days'); 
SELECT DATETIME('now', 'localtime', '+7 days');
SELECT CURRENT_TIMESTAMP;
SELECT TIMESTAMP;

SELECT '2024-12-18 00:15:00' > DATETIME('now','localtime');

SELECT * FROM Prestamo;
INSERT INTO Prestamo(fechaDevolucion,id_inventario,id_prestatario)
VALUES ('2024-12-30 20:17:00',1,1);
*/
`



