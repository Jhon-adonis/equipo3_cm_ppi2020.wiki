DROP TABLE IF EXISTS `relacion_productos_facturas`;
DROP TABLE IF EXISTS `Facturas`;
DROP TABLE IF EXISTS `Productos`;
DROP TABLE IF EXISTS `Proveedores`;
DROP TABLE IF EXISTS `Clientes`;
DROP TABLE IF EXISTS `Usuarios`;
DROP TABLE IF EXISTS `Usuarios`;
CREATE TABLE IF NOT EXISTS `Usuarios` (`id` INTEGER(8) UNSIGNED auto_increment , `nombre_completo` VARCHAR(64), `correo` VARCHAR(256) UNIQUE, `contrasena` CHAR(60), `createdAt` DATETIME NOT NULL, `updatedAt` DATETIME NOT NULL, PRIMARY KEY (`id`)) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE utf8_unicode_ci;
SHOW INDEX FROM `Usuarios`
ALTER TABLE `Usuarios` ADD UNIQUE INDEX `usuarios_correo` (`correo`)
ALTER TABLE `Usuarios` ADD UNIQUE INDEX `usuarios_id` (`id`)
DROP TABLE IF EXISTS `Clientes`;
CREATE TABLE IF NOT EXISTS `Clientes` (`id` INTEGER(8) UNSIGNED auto_increment , `empresa` VARCHAR(64) NOT NULL, `nombre` VARCHAR(64) NOT NULL, `correo` VARCHAR(256) NOT NULL, `celular` VARCHAR(20) NOT NULL, `usuario_creador` INTEGER(8) UNSIGNED, `createdAt` DATETIME NOT NULL, `updatedAt` DATETIME NOT 
NULL, PRIMARY KEY (`id`), FOREIGN KEY (`usuario_creador`) REFERENCES `Usuarios` (`id`) ON DELETE CASCADE ON UPDATE CASCADE) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE utf8_unicode_ci;
SHOW INDEX FROM `Clientes`
ALTER TABLE `Clientes` ADD INDEX `clientes_id` (`id`)
ALTER TABLE `Clientes` ADD INDEX `clientes_usuario_creador` (`usuario_creador`)
ALTER TABLE `Clientes` ADD INDEX `clientes_correo` (`correo`)
ALTER TABLE `Clientes` ADD INDEX `clientes_celular` (`celular`)
DROP TABLE IF EXISTS `Proveedores`;
CREATE TABLE IF NOT EXISTS `Proveedores` (`id` INTEGER(8) UNSIGNED auto_increment , `empresa` VARCHAR(64) NOT NULL, `nombre` VARCHAR(64) NOT 
NULL, `correo` VARCHAR(256) NOT NULL, `celular` VARCHAR(20) NOT NULL, `usuario_creador` INTEGER(8) UNSIGNED, `createdAt` DATETIME NOT NULL, `updatedAt` DATETIME NOT NULL, PRIMARY KEY (`id`), FOREIGN KEY (`usuario_creador`) REFERENCES `Usuarios` (`id`) ON DELETE CASCADE ON UPDATE CASCADE) ENGINE=InnoDB DEFAULT CHARSET=utf8 
COLLATE utf8_unicode_ci;
SHOW INDEX FROM `Proveedores`
ALTER TABLE `Proveedores` ADD INDEX `proveedores_usuario_creador` (`usuario_creador`)
ALTER TABLE `Proveedores` ADD INDEX `proveedores_correo` (`correo`)
ALTER TABLE `Proveedores` ADD INDEX `proveedores_celular` (`celular`)
DROP TABLE IF EXISTS `Productos`;
CREATE TABLE IF NOT EXISTS `Productos` (`id` INTEGER(8) UNSIGNED auto_increment , `proveedor` INTEGER(8) UNSIGNED, `nombre` VARCHAR(64) NOT NULL, `precio` DECIMAL(15,2) NOT NULL DEFAULT 0, `cantidad` INTEGER(8) UNSIGNED NOT NULL DEFAULT 0, `codigo` INTEGER(8) NOT NULL, `usuario_creador` INTEGER(8) UNSIGNED, `createdAt` DATETIME NOT NULL, `updatedAt` DATETIME NOT NULL, PRIMARY KEY (`id`), FOREIGN KEY (`proveedor`) REFERENCES `Proveedores` (`id`) ON DELETE CASCADE ON UPDATE CASCADE, FOREIGN KEY (`usuario_creador`) REFERENCES `Usuarios` (`id`) ON DELETE CASCADE ON UPDATE CASCADE) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE 
utf8_unicode_ci;
SHOW INDEX FROM `Productos`
ALTER TABLE `Productos` ADD INDEX `productos_usuario_creador` (`usuario_creador`)
ALTER TABLE `Productos` ADD UNIQUE INDEX `productos_usuario_creador_codigo` (`usuario_creador`, `codigo`)
DROP TABLE IF EXISTS `Facturas`;
CREATE TABLE IF NOT EXISTS `Facturas` (`id` INTEGER(8) UNSIGNED auto_increment , `numero` INTEGER(8), `fecha_vencimiento` DATE, `nota` VARCHAR(255), `cliente` INTEGER(8) UNSIGNED, `usuario_creador` INTEGER(8) UNSIGNED, `createdAt` DATETIME NOT NULL, `updatedAt` DATETIME NOT NULL, PRIMARY KEY (`id`), FOREIGN KEY (`cliente`) REFERENCES `Clientes` (`id`) ON DELETE CASCADE ON UPDATE CASCADE, FOREIGN KEY (`usuario_creador`) REFERENCES `Usuarios` (`id`) ON DELETE CASCADE ON UPDATE CASCADE) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE utf8_unicode_ci;
SHOW INDEX FROM `Facturas`
ALTER TABLE `Facturas` ADD INDEX `facturas_usuario_creador` (`usuario_creador`)
ALTER TABLE `Facturas` ADD INDEX `facturas_id` (`id`)
DROP TABLE IF EXISTS `relacion_productos_facturas`;
CREATE TABLE IF NOT EXISTS `relacion_productos_facturas` (`cantidad_producto` INTEGER(8) UNSIGNED NOT NULL DEFAULT 0, `createdAt` DATETIME NOT NULL, `updatedAt` DATETIME NOT NULL, `ProductoId` INTEGER(8) UNSIGNED , `FacturaId` INTEGER(8) UNSIGNED , PRIMARY KEY (`ProductoId`, `FacturaId`), FOREIGN KEY (`ProductoId`) REFERENCES `Productos` (`id`) ON DELETE CASCADE ON UPDATE CASCADE, FOREIGN KEY (`FacturaId`) REFERENCES `Facturas` (`id`) ON DELETE CASCADE ON UPDATE CASCADE) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE utf8_unicode_ci;
SHOW INDEX FROM `relacion_productos_facturas`
ALTER TABLE `relacion_productos_facturas` ADD INDEX `relacion_productos_facturas__factura_id` (`FacturaId`)