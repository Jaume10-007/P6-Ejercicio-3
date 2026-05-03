# 📘 Práctica 6 - SPI  
## Ejercicio 3: Gestor de archivos en tarjeta SD

---

## 🧠 Descripción

En este ejercicio se desarrolla un gestor de archivos sobre una tarjeta SD utilizando el bus SPI con un ESP32-S3.

El sistema permite gestionar archivos y directorios desde el monitor serie, simulando un sistema básico de almacenamiento externo.

---

## 🎯 Objetivos

- Comprender el uso del bus SPI con memorias externas.
- Implementar lectura y escritura en tarjeta SD.
- Gestionar archivos TXT desde un sistema embebido.
- Trabajar con estructuras de directorios.

---

## 🔌 Hardware utilizado

- ESP32-S3  
- Módulo lector de tarjeta SD  
- Tarjeta SD  

---

## ⚙️ Conexiones

| SD Module | ESP32-S3 |
|----------|---------|
| CS       | GPIO 10 |
| SCK      | GPIO 12 |
| MOSI     | GPIO 11 |
| MISO     | GPIO 13 |
| VCC      | 3.3V / 5V |
| GND      | GND |

---

## 🚀 Funcionalidades

El sistema permite mediante menú por Serial:

- Crear archivos TXT  
- Añadir texto a archivos  
- Leer archivos  
- Listar archivos  
- Borrar archivos  
- Sobrescribir archivos  
- Mostrar información de la SD  
- Ver árbol de directorios  
- Crear directorios  
- Borrar directorios  

---

## 📊 Ejemplo de uso

```text
1
Nombre del archivo: prueba
> Hola mundo
> FIN
[OK] Archivo creado: /prueba.txt

3
Nombre del archivo: prueba
Contenido de /prueba.txt:
Hola mundo
