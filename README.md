# TuPrimeraPaginaApellido - Proyecto Blog Django

## Instalación y ejecución

1. Clonar el repositorio  
2. Crear un entorno virtual y activar  
3. Instalar Django:  
   ```
   pip install django
   ```  
4. Ejecutar migraciones:  
   ```
   python manage.py migrate
   ```  
5. Ejecutar servidor:  
   ```
   python manage.py runserver
   ```

## Funcionalidades

- Home: Página principal con menú.  
- Agregar Autor: Formulario para crear un autor.  
- Agregar Categoría: Formulario para crear categorías.  
- Agregar Post: Formulario para crear posts, asignando autor y categoría.  
- Buscar Post: Buscar posts por título.  

## URLs principales

- `/` → Home  
- `/agregar-autor/` → Agregar autor  
- `/agregar-categoria/` → Agregar categoría  
- `/agregar-post/` → Agregar post  
- `/buscar-post/` → Buscar post por título
