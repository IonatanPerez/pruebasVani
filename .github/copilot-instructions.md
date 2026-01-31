# Instrucciones del Proyecto - WordPress Ecommerce

## Contexto del Proyecto
- **Tipo**: Revisión y mejora de un sitio WordPress de ecommerce
- **Entorno**: Docker (WordPress + MySQL + phpMyAdmin)
- **Fecha inicio**: 31 de enero de 2026

## Directivas de Trabajo
1. **Explicar cada paso** antes de ejecutarlo
2. **Esperar confirmación** del usuario antes de proceder
3. **Documentar decisiones** importantes en este archivo
4. **Enfoque educativo**: El usuario quiere aprender mientras trabajamos

## Stack Técnico
- Docker Desktop v28.3.2
- WordPress (última versión)
- MySQL 8.0
- phpMyAdmin (para gestión de base de datos)

## Estructura del Proyecto
```
pruebasVani/
├── .github/
│   └── copilot-instructions.md  (este archivo)
├── docker-compose.yml           (configuración de contenedores)
├── wp-content/                  (temas, plugins, uploads)
│   ├── themes/
│   ├── plugins/
│   └── uploads/
└── .env                         (variables de entorno - NO subir a git)
```

## Progreso
- [x] Paso 1: Crear archivo de instrucciones
- [ ] Paso 2: Crear docker-compose.yml
- [ ] Paso 3: Crear archivo .env
- [ ] Paso 4: Levantar los contenedores
- [ ] Paso 5: Acceder a WordPress y configurar

## Notas y Decisiones
- (Se irán agregando a medida que avancemos)

## Credenciales de Desarrollo (solo local)
- Se definirán en el archivo .env
