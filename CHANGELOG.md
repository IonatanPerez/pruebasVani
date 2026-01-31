# Changelog

Todos los cambios notables de este proyecto serán documentados aquí.

El formato está basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.0.0/),
y este proyecto adhiere a [Semantic Versioning](https://semver.org/lang/es/).

## [No publicado]
<!-- Cambios pendientes de incluir en la próxima versión -->

## [0.1.0] - 2026-01-31

### Agregado
- Configuración inicial del proyecto
- `docker-compose.yml` con WordPress + MySQL + phpMyAdmin
- Archivo `.env` para variables de entorno (credenciales)
- Archivo `.gitignore` para excluir archivos sensibles
- Archivo de instrucciones para Copilot (`.github/copilot-instructions.md`)

### Infraestructura
- WordPress (última versión) en puerto 8080
- MySQL 8.0 como base de datos
- phpMyAdmin en puerto 8081 para administración

---

## Guía de versiones

- **MAJOR** (X.0.0): Cambios incompatibles o rediseño completo
- **MINOR** (0.X.0): Nueva funcionalidad compatible
- **PATCH** (0.0.X): Correcciones de errores

## Próximos pasos planificados
- [ ] Levantar contenedores Docker
- [ ] Instalar y configurar WordPress
- [ ] Evaluar plugins de ecommerce (WooCommerce)
