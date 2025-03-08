## Índice
- [¿Qué es Laravel Pint?](#qué-es-laravel-pint)
- [Requisitos previos para Laravel Pint](#requisitos-previos-para-laravel-pint)
- [¿Cómo instalar y usar Laravel Pint?](#cómo-instalar-y-usar-laravel-pint)
- [Para este proyecto](#para-este-proyecto)

---

## ¿Qué es Laravel Pint?
[Laravel Pint](https://github.com/laravel/pint) es una herramienta de formateo de código basada en **PHP-CS-Fixer**. Sirve para aplicar automáticamente estándares de codificación en proyectos Laravel y PHP.
##Requisitos previos para laravel Pint
- Tener un proyecto Laravel instalado.
- PHP 8.0 o superior.
- Tener instalado Composer: [Instalar composer si no lo tienes](https://getcomposer.org/download/)
## ¿Como instalar y usar Laravel Pint?
- Utiliza el conmando: composer require laravel/pint --dev
- Para analizar el código sin modificarlo: ./vendor/bin/pint --test
- Para aplicar el formato automáticamente: ./vendor/bin/pint
- Para formatear un archivo o carpeta específica: ./vendor/bin/pint ruta/al/archivo.php
                                                  ./vendor/bin/pint ruta/a/la/carpeta
## Para este proyecto
Para este proyecto es obligatorio que el código que se vaya a subir al repositorio este validado bajo todos los estandares de laravel pint. Al intentar hacer push github actions ejecutara pint en el repositorio y si no esta bajo los estándares no se podrá subir el codigo.
