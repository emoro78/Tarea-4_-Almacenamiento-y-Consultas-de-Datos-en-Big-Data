# Tarea-4_-Almacenamiento-y-Consultas-de-Datos-en-Big-Data
Código de Análisis de datos con Mongo DB  
Edwin Montoya Romero 
Curso: Big Data

Descripción del Proyecto

Este repositorio contiene la Tarea 4: Almacenamiento y Consultas de Datos en Big Data realizada con MongoDB utilizando el dataset oficial de la Tasa Representativa del Mercado (TRM) del Banco de la República (8.148 registros históricos, 1991–2025).

## Dataset
- Fuente: [datos.gov.co](https://www.datos.gov.co)  
- Archivo: `Tasa_de_Cambio_Representativa_del__Mercado_-Historico_20251106.csv`  
- Filas: 8.148  
- Período: 01-ene-1991 → 06-nov-2025  

## Instrucciones para Reproducir

### 1. Importar el CSV en MongoDB Compass
1. Abre MongoDB Compass  
2. Conecta a `localhost:27017`  
3. Clic en BigData → ADD DATA → Import File  
4. Selecciona el CSV → Import  
   → Se crea colección `trm` con campos en string

### 2. Ejecutar Normalización (Shell)
1. Abre Open MongoDB Shell  
2. Pega el contenido de `codigo.txt`  
3. Pulsa ENTER  
   → Convierte:
   - `VALOR` → `valor` (Double)
   - `VIGENCIADESDE` → `vigenciaDesde` (ISODate)
   - Elimina campos originales

### 3. Ejecutar Consultas
```js
db.trm.find().limit(10)                    // 10 documentos
db.trm.find({valor: {$gt: 4000}}).count()  // Días críticos

Ejecutar Agregaciones (Compass)

En trm → pestaña Aggregations
Pega cada pipeline del codigo.txt
Clic en Run → Exporta como JSON
