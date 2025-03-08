# Reglas del Repositorio

## Flujo de Trabajo

1. **Creación de Ramas**  
   - Cada desarrollador debe trabajar en una rama cuyo nombre siga el formato:  
     **`nombre-desarrollador/referencia-funcionalidad`**.  
     Ejemplo: `juan/implementar-login`.  
   - El nombre de la rama debe reflejar claramente la funcionalidad en la que se está trabajando, basándose en las tareas asignadas en el **Backlog del Proyecto**.

2. **Pull Requests (PR)**  
   - Una vez finalizado el trabajo, se debe crear un **Pull Request (PR)** hacia la rama `develop`.  
   - El PR debe incluir una descripción clara de los cambios realizados y cualquier información relevante para la revisión.  
   - El arquitecto revisará el código, verificará que no haya conflictos de merge y aprobará el PR si cumple con los estándares establecidos.

3. **Estándares de Código**  
   - Todo el código subido debe cumplir con el estándar de **Laravel Pint**.  
   - Si el código no cumple con este estándar, **GitHub Actions** bloqueará la subida y devolverá un error.  
   - Asegúrate de ejecutar Laravel Pint localmente antes de subir tus cambios para evitar inconvenientes.

4. **Backlog y Asignaciones**  
   - Cada desarrollador tendrá asignadas las funcionalidades que debe implementar en el **Backlog del Proyecto**.  
   - Estas tareas estarán asociadas a un nombre clave que debe utilizarse en el nombre de la rama para mantener la trazabilidad.

---