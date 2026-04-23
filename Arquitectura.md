# Arquitectura de un Sistema Experto — Desglose con Ejemplos

## 1. Adquisición de conocimiento

Es la etapa donde se obtiene el conocimiento desde distintas fuentes.

### Elementos:

* **Experto humano**: Persona con conocimiento especializado.
* **Cognimático (Ingeniero del conocimiento)**: Encargado de traducir el conocimiento del experto a una forma estructurada.
* **Sensores**: Dispositivos que capturan datos del entorno.
* **Bases de datos**: Información histórica almacenada.

### Ejemplo:

En un sistema experto médico:

* El médico (experto) describe síntomas y diagnósticos.
* El ingeniero del conocimiento traduce esto a reglas.
* Sensores pueden ser dispositivos que miden signos vitales.
* Bases de datos contienen historiales clínicos.

---

## 2. Representación del conocimiento

Aquí se organiza el conocimiento adquirido.

### Elementos:

* **Base de conocimiento**: Contiene reglas, hechos y relaciones.
* **Base de hechos**: Datos específicos del problema actual.

### Ejemplo:

Sistema de diagnóstico:

* Regla: "Si hay fiebre y tos → posible gripe"
* Hecho: "El paciente tiene fiebre y tos"

---

## 3. Tratamiento del conocimiento

Se procesa la información para obtener conclusiones.

### Elementos:

* **Motor de inferencia**: Aplica reglas sobre los hechos.
* **Módulo de explicaciones**: Justifica las decisiones del sistema.

### Ejemplo:

* El sistema detecta coincidencias entre hechos y reglas.
* Concluye: "El paciente tiene gripe"
* Explica: "Porque presenta fiebre y tos"

---

## 4. Utilización del conocimiento

Interacción con el usuario.

### Elementos:

* **Interfaz de usuario**: Medio de comunicación con el sistema.
* **Usuario**: Persona que consulta el sistema.

### Ejemplo:

* El usuario introduce síntomas.
* El sistema responde con diagnóstico y explicación.

---

## Flujo general del sistema

1. Se adquiere el conocimiento.
2. Se organiza en una base estructurada.
3. Se procesa mediante inferencia.
4. Se entrega al usuario.

---

## Ejemplo completo (caso simple)

Sistema experto agrícola:

* Entrada: "Hojas amarillas"
* Regla: "Si hojas amarillas → falta de nitrógeno"
* Salida: "Agregar fertilizante con nitrógeno"

---

Este modelo permite simular la toma de decisiones de un experto humano.
