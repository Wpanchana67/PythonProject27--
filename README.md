# Sistema de Registro de Visitantes - Aplicación CRUD Modular

Este proyecto consiste en una aplicación de escritorio desarrollada en Python utilizando la librería Tkinter, el sistema permite gestionar el flujo de visitantes en una oficina mediante un modelo de persistencia en memoria, aplicando una arquitectura modular por capas para separar la lógica de negocio de la interfaz de usuario.

## 🛠 Arquitectura del Proyecto

El sistema está estructurado bajo un enfoque de **Programación Orientada a Objetos (POO)** y **Inyección de Dependencias**, dividido en las siguientes capas:

* **Capa Modelo (`modelos/`)**: Define la estructura de datos del objeto `Visitante` (Cédula, Nombre, Motivo).
* **Capa de Servicio (`servicios/`)**: Contiene la lógica CRUD (Crear, Leer, Eliminar) y gestiona la lista de objetos de forma encapsulada.
* **Capa UI (`ui/`)**: Maneja la interfaz gráfica, validaciones visuales y la interacción con el usuario.
* **Main (`main.py`)**: Punto de entrada de la aplicación donde se orquestan e instancian las capas.



## 📋 Funcionalidades
* **Registro**: Captura de datos (Cédula, Nombre, Motivo).
* **Visualización**: Tabla dinámica utilizando `ttk.Treeview`.
* **Eliminación**: Capacidad para remover registros seleccionados.
* **Validaciones**: Uso de `messagebox` para campos vacíos y confirmaciones.

---

**Desarrollado por:** William Panchana  
**Institución:** Universidad Estatal Amazónica (UEA)