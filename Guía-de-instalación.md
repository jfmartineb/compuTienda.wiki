# Guía de instalación
Para poder trabajar con el código de este repositorio toca seguir unos pasos de instalación:
1. Primero toca realizar el siguiente comando en la ruta donde se tiene el código para que se creen las dependencias necesarias de laravel:
```bash
sudo composer install
```
2. Luego, hay que modificar el archivo **.env** para poner los datos personales de la base de datos.
3. Correr las migraciones con el comando: 
```bash 
php artisan migrate
```
4. Poblar la base de datos con unos datos de prueba:
```bash
php artisan db:seed
```
5. Luego ya se puede poner a correr la página con el comando: 
```bash
php artisan serve
```