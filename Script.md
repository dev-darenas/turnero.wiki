El script de la app


```
CREATE TABLE `usuarios` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `email` varchar(45) NOT NULL,
  `password` varchar(45) NOT NULL,
  `nombre` varchar(45) DEFAULT NULL,
  `apellido` varchar(45) DEFAULT NULL,
  `estado` tinyint(4) DEFAULT '1',
  `cedula` varchar(45) NOT NULL,
  `telefono` varchar(45) DEFAULT NULL,
  `rol_id` int(11) NOT NULL,
  PRIMARY KEY (`id`,`password`),
  UNIQUE KEY `id_UNIQUE` (`id`),
  UNIQUE KEY `cedula_UNIQUE` (`cedula`),
  UNIQUE KEY `email_UNIQUE` (`email`)
) ENGINE=InnoDB AUTO_INCREMENT=7 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci
```


```
CREATE TABLE `turnero`.`historico_modulo` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `id_modulo` INT NULL,
  `id_usuario` INT NULL,
  `fecha_abierto` DATETIME NULL,
  `fecha_cerrado` DATETIME NULL,
  PRIMARY KEY (`id`),
  UNIQUE INDEX `id_UNIQUE` (`id` ASC) VISIBLE);

```

```
CREATE TABLE `turnero`.`modulo` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `nombre` VARCHAR(45) NULL,
  `descripcion` VARCHAR(45) NULL,
  `estado` VARCHAR(45) NULL,
  `accion` VARCHAR(45) NULL,
  PRIMARY KEY (`id`),
  UNIQUE INDEX `id_UNIQUE` (`id` ASC) VISIBLE);
```

```
CREATE TABLE `turnero`.`clientes` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `cc` VARCHAR(45) NULL,
  `nombre` VARCHAR(45) NULL,
  `apellido` VARCHAR(45) NULL,
  `email` VARCHAR(45) NULL,
  `cel` VARCHAR(45) NULL,
  `ciudad_id` INT(2) NULL,
  `dir` VARCHAR(45) NULL,
  `estado` VARCHAR(45) NULL,
  `notificar_email` TINYINT NULL,
  `notificar_sms` TINYINT NULL,
  `notificar_wp` TINYINT NULL,
  PRIMARY KEY (`id`),
  UNIQUE INDEX `id_UNIQUE` (`id` ASC) VISIBLE);
```

```
CREATE TABLE `producto` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `nombre` varchar(45) DEFAULT NULL,
  `estado` tinyint(4) DEFAULT NULL,
  `descripcion` varchar(45) DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `id_UNIQUE` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci

```

```
CREATE TABLE `turnero`.`turno` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `id_cliente` INT NULL,
  `num_turno` INT NULL,
  `tipo_servicio` INT NULL,
  `prioridad` TINYINT NULL,
  `id_historico_modulo` INT NULL,
  `fecha_creacion` DATETIME NULL,
  `fecha_llamado` DATETIME NULL,
  `fecha_terminado` DATETIME NULL,
  `estado` VARCHAR(5) NULL,
  PRIMARY KEY (`id`),
  UNIQUE INDEX `id_UNIQUE` (`id` ASC) VISIBLE);
```