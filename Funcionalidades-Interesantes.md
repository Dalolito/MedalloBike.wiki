# Funcionalidades Interesantes de MedalloBike

## 1. Dashboard de Productos Más Vendidos

Esta funcionalidad permite al administrador visualizar los tres productos más vendidos de la tienda junto con sus cantidades vendidas, facilitando la toma de decisiones estratégicas.

**Ubicación en el código:**
- **Vista:** `resources/views/admin/product/topSelling.blade.php` (desde línea 16)
- **Controlador:** `app/Http/Controllers/Admin/AdminProductController.php` (línea 98)
- **Modelo:** `app/Http/Models/Product.php` (línea 173)

## 2. Visualización de Productos por Categoría

Permite al administrador ver todos los productos relacionados a una categoría específica, optimizando la gestión del catálogo y facilitando la organización de inventario.

**Ubicación en el código:**
- **Vista:** `views/admin/category/show.blade.php` (líneas 85 a 152)

## 3. Sistema de Reseñas para Productos

Los usuarios pueden dejar reseñas y calificaciones para los productos que han adquirido, generando confianza para futuros compradores y proporcionando feedback valioso.

**Ubicación en el código:**
- **Vista:** `resources/views/product/review.blade.php` (desde línea 25)
- **Controlador:** `app/Http/Controllers/ReviewController.php` (línea 43)
- **Modelo:** `app/Models/Review.php` (línea 15)

