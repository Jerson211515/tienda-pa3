# TiendaExpress Perú · PA4 – Optimización de consultas

Aplicación web CRUD (Clientes, Productos, Pedidos) con **Node.js + Express + Sequelize (ORM) + SQL Server 2025 Express**, y un **Laboratorio de rendimiento** que mide consultas antes y después de optimizar.

## Requisitos
- Node.js 18 o superior
- SQL Server Express con TCP/IP habilitado (puerto 1435) y autenticación mixta
- Base de datos creada con `sql/01_crear_bd.sql` y poblada con `sql/02_poblar_datos.sql`

## Instalación
```
npm install
npm start
```
Abrir http://localhost:3000

`npm run sql` inicia la app mostrando en consola cada consulta SQL generada por el ORM.

## Estructura
```
src/db.js         Conexión Sequelize + monitor de consultas
src/models.js     Modelos y relaciones (Clientes 1─< Pedidos >─1 Productos)
src/pruebas.js    Pruebas ANTES vs DESPUÉS
src/indices.js    Índices de optimización (crear / eliminar)
routes/           CRUD de cada tabla + laboratorio
views/            Vistas EJS
sql/              Scripts de base de datos y análisis en SSMS
resultados/       Resultados del laboratorio (JSON)
```

## Optimizaciones implementadas
| # | Desafío | Estrategia |
|---|---------|------------|
| 1 | Problema N+1 (201 consultas) | Eager loading con `include` (1 consulta) |
| 2 | Paginación con OFFSET profundo | Paginación por clave (keyset) |
| 3 | Agregación en JavaScript | `GROUP BY` en la base de datos |
| 4 | FK `id_cliente` sin índice | Índice de cobertura con `INCLUDE` |
| 5 | Filtro por estado y fecha | Índice compuesto `(estado, fecha_pedido)` |
| 6 | Búsqueda por nombre | Índice + búsqueda por prefijo `LIKE 'texto%'` |
| – | `SELECT *` | Proyección de columnas con `attributes` |
