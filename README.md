# Ejercicio de Programación Orientada a Objetos en JavaScript

## Objetivo

Diseñar y desarrollar una pequeña aplicación usando **Programación Orientada a Objetos (POO)** en JavaScript.

El dominio de la aplicación es libre:

- Gimnasio
- Biblioteca
- Tienda
- Hospital
- Restaurante
- Videojuego
- Gestión escolar
- Aeropuerto
- etc.

> **Lo importante NO es el tema, sino cómo estructuras las clases y relaciones entre objetos.**

---

## Requisitos obligatorios

### 1. Clase base

Debes crear una clase principal genérica que represente una entidad común del sistema.

Ejemplos: `Persona`, `Usuario`, `Empleado`, `Entidad`, etc.

Debe incluir:

- Al menos **3 propiedades**
- Al menos **2 métodos**

---

### 2. Herencia

Debes crear **mínimo 2 clases hijas** que hereden de la clase base.

Las clases hijas deben:

- Añadir propiedades nuevas
- Sobrescribir o ampliar algún método
- Tener comportamiento propio

---

### 3. Relaciones entre objetos

Las clases deben **interactuar entre sí**.

Ejemplos:
- Usuarios que reservan recursos
- Productos asociados a pedidos
- Empleados asignados a tareas
- Alumnos inscritos en cursos

Debe existir:

- Composición o agregación
- Arrays de objetos
- Interacción real entre instancias

---

### 4. Métodos

Debes incluir:

- Al menos **1 método propio**
- Al menos **1 método sobrescrito** mediante herencia

---

## Restricciones técnicas

### ✅ Debes usar

| Elemento | Descripción |
|---|---|
| `class` | Definición de clases |
| `constructor` | Inicialización de propiedades |
| `extends` | Herencia entre clases |
| `super` | Llamada al constructor/método padre |
| `this` | Referencia a la instancia actual |
| Arrays de objetos | Para gestionar colecciones |
| Métodos de instancia | Comportamiento propio de cada objeto |

### ❌ No puedes usar

- Variables globales para almacenar el estado principal
- Toda la lógica en funciones sueltas
- Objetos literales enormes sustituyendo clases

---

## Escenario mínimo funcional

Tu aplicación debe poder:

1. **Crear** varias instancias de distintas clases
2. **Relacionarlas** entre sí
3. **Dotar** a las instancias de la capacidad de realizar acciones que tengan sentido según el escenario elegido
4. **Mostrar** información por consola
5. **Simular** operaciones reales de la aplicación