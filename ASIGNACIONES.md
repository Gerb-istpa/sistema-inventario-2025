# 📋 Asignación de Ramas y Responsabilidades

## Estudiantes y sus Ramas

| Rama | Estudiante | Carpeta | Archivos a Crear | Descripción |
|------|-----------|---------|------------------|-------------|
| `Lizarzaburu/models` | Lizarzaburu | `src/mi_proyecto/models/` | `__init__.py`, `producto.py` | Crear clase Producto con atributos: codigo, nombre, precio, stock |
| `Pascacio/repositories` | Pascacio | `src/mi_proyecto/repositories/` | `__init__.py`, `inventario.py` | Crear clase para gestionar el inventario (agregar, eliminar, buscar productos) |
| `Escobedo/services` | Escobedo | `src/mi_proyecto/services/` | `__init__.py`, `reportes.py` | Crear clase para generar reportes del inventario |
| `Mallma/utils` | Mallma | `src/mi_proyecto/utils/` | `__init__.py` | Crear funciones auxiliares (validaciones, formateo, etc.) |
| `Tantavilca/tests` | Tantavilca | `src/mi_proyecto/tests/` | `main.py`, `main1.py` | Crear programas de prueba que integren todos los módulos |

## 📝 Instrucciones para Estudiantes

### 1. Clonar el Repositorio
```bash
git clone https://github.com/TU-USUARIO/sistema-inventario-2025.git
cd sistema-inventario-2025
```

### 2. Cambiar a tu Rama Asignada
```bash
# Ejemplo para Lizarzabur:
git checkout Lizarzaburu/models
```

### 3. Crear tu Carpeta y Archivos
Según la tabla de arriba, crea SOLO los archivos de tu responsabilidad.

### 4. Desarrollar tu Código
Escribe el código Python correspondiente a tu módulo.

### 5. Hacer Commits
```bash
git add .
git commit -m "Descripción de lo que hiciste"
```

### 6. Subir Cambios
```bash
git push origin NOMBRE-DE-TU-RAMA
```


## ✅ Comandos de apoyo

### ver info
```bash
   git status
```
### Ver todas tus ramas:
```bash
    # Locales
    git branch

    # Locales y remotas
    git branch -a
```
### Crear la rama
```bash
    git branch Lizarzaburu/models
    git branch Pascacio/repositories
    git branch Escobedo/services
    git branch Mallma/utils
    git branch Tantavilca/tests
```
### Cambiarte a la rama
```bash
    git checkout [Nombre_Rama]
```
### Eliminar a la rama
```bash
    git branch -d nombre-rama
```
### Subir la rama a GitHub
```bash
    git push -u origin [Nombre_Rama]
```
## 🎯 Fecha de Entrega
**[COLOCA AQUÍ LA FECHA]**

## ✅ Criterios de Evaluación
- Código funcional
- Buenas prácticas de Python
- Commits con mensajes claros
- Documentación en el código (comentarios)