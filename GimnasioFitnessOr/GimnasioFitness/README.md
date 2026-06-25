# GimnasioFitness - Caso Práctico 1

Aplicación web para gestión de un Gimnasio / Centro Fitness desarrollada con Spring Boot.

## Tecnologías
- Java 17
- Spring Boot 3.2.5
- Spring Data JPA
- Thymeleaf + Layout Dialect
- MySQL
- Maven

## Puerto
La aplicación corre en el **puerto 47**

## Base de Datos
Nombre: `gimnasio_fitness`  
Usuario: `usuario_caso_practico_01`  
Contraseña: `123456`

## Pasos para ejecutar

1. Ejecutar el script `script_bd.sql` en MySQL
2. Importar el proyecto en IntelliJ o tu IDE favorito
3. Ejecutar `GimnasioFitnessApplication.java`
4. Abrir `http://localhost:47`

## Estructura de paquetes
```
cr.ac.gimnasio
├── GimnasioFitnessApplication.java
├── domain/
│   ├── Categoria.java
│   ├── Servicio.java
│   └── Reserva.java
├── repository/
│   ├── CategoriaRepository.java
│   ├── ServicioRepository.java
│   └── ReservaRepository.java
├── service/
│   ├── CategoriaService.java
│   ├── ServicioService.java
│   ├── ReservaService.java
│   └── impl/
│       ├── CategoriaServiceImpl.java
│       ├── ServicioServiceImpl.java
│       └── ReservaServiceImpl.java
└── controllers/
    ├── InicioController.java
    ├── CategoriaController.java
    ├── ServicioController.java
    ├── ReservaController.java
    └── ContactoController.java
```
