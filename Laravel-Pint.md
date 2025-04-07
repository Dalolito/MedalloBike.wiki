# Guía de Laravel Pint

## ¿Qué es Laravel Pint?
Laravel Pint es una herramienta de formateo de código basada en PHP-CS-Fixer que aplica automáticamente estándares de codificación en proyectos Laravel y PHP.

## ¿Cómo usarlo?
```bash
# Para analizar el código sin modificarlo
./vendor/bin/pint --test
```

```bash
# Para aplicar el formato automáticamente
./vendor/bin/pint
```

```bash
# Para formatear archivos o carpetas específicas
./vendor/bin/pint ruta/al/archivo.php
```

```bash
./vendor/bin/pint ruta/a/la/carpeta
```

## ¿Cuándo usarlo?
Debes ejecutar Laravel Pint en tu rama local para todos los archivos **antes de crear un Pull Request**. Esto asegurará que tu código cumpla con los estándares del proyecto.

## ⚠️ Importante
Es obligatorio que el código cumpla con los estándares de Laravel Pint antes de ser enviado al repositorio. Si no se ejecuta correctamente, GitHub Actions rechazará automáticamente tu Pull Request.