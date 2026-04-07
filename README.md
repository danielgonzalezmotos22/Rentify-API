# API de Gestión de Reservas

## Descripción general

Este proyecto es una aplicación backend diseñada para gestionar reservas de propiedades. Proporciona una API REST que permite crear, consultar y validar reservas, garantizando el cumplimiento de reglas de negocio como la validación de fechas y la prevención de solapamientos.

El sistema está desarrollado con un enfoque en arquitectura limpia, escalabilidad y mantenibilidad, siguiendo principios de desarrollo guiado por pruebas (TDD).

---

## Objetivos

* Implementar un sistema robusto de gestión de reservas
* Aplicar buenas prácticas de arquitectura backend
* Desarrollar la lógica de negocio mediante TDD
* Mantener un código limpio, modular y escalable

---

## Funcionalidades principales

### Gestión de usuarios

* Registro de usuarios
* Autenticación (login)
* Identificación básica del usuario para asociar reservas

---

### Gestión de propiedades

* Creación de propiedades
* Consulta de propiedades disponibles
* Asociación de propiedades con reservas

---

### Gestión de reservas

* Creación de reservas sobre una propiedad
* Validación de fechas:

  * La fecha de inicio debe ser anterior a la de fin
  * No se permiten reservas solapadas para la misma propiedad
* Consulta de reservas por usuario o propiedad

---

## Reglas de negocio

El sistema aplica las siguientes reglas:

* No se permiten reservas que se solapen en una misma propiedad
* Las fechas de la reserva deben ser válidas (inicio < fin)
* Cada reserva debe estar asociada a un usuario y una propiedad válidos

---

## Estrategia de testing

El proyecto sigue un enfoque de Desarrollo Guiado por Pruebas (TDD):

1. Escribir tests para la lógica de negocio
2. Implementar el código mínimo necesario
3. Refactorizar manteniendo los tests verdes

### Alcance de los tests

* Tests unitarios para la lógica de reservas
* Validación de conflictos de fechas
* Casos límite (fechas inválidas, datos incorrectos, etc.)

---

## Estructura del proyecto

```bash
app/
├── main.py
├── core/
├── db/
├── models/
├── schemas/
├── routes/
├── services/
├── repositories/
├── tests/
```

### Capas de la arquitectura

* **Routes** → Manejo de peticiones HTTP
* **Services** → Lógica de negocio
* **Repositories** → Acceso a datos
* **Models/Schemas** → Definición de datos y validación

---

## Flujo de la aplicación

```text
Cliente → Routes → Services → Repositories → Base de datos
```

---

## Alcance actual

Esta versión del proyecto incluye:

* Lógica principal de reservas
* Estructura básica de usuarios y propiedades
* Validación de fechas y conflictos
* Tests unitarios de la lógica de negocio

### No incluido aún (futuro)

* Despliegue en producción
* Tareas en segundo plano
* Autenticación avanzada
* Optimización de rendimiento

---

## Principios de diseño

* Separación de responsabilidades
* Arquitectura modular
* Enfoque en testabilidad
* Simplicidad y claridad en el diseño

---

## Cómo ejecutar el proyecto

### Requisitos

* Python 3.10 o superior

### Instalación

```bash
pip install -r requirements.txt
```

### Ejecutar la aplicación

```bash
uvicorn app.main:app --reload
```

### Ejecutar los tests

```bash
pytest
```

---

## Notas

Este proyecto se encuentra en desarrollo activo. La implementación actual se centra en la lógica principal y será ampliada progresivamente con nuevas funcionalidades y mejoras.
