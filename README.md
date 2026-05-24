# BJ_CLINIC

Sistema de escritorio enfocado en logística, gestión y control interno de clínicas, centros de atención y negocios orientados a servicios.

---

# Objetivo del Proyecto

BJ_CLINIC es una aplicación de escritorio desarrollada para administrar de manera local y offline:

- Registro de atenciones
- Gestión de personas (clientes/pacientes)
- Gestión de personal
- Control de insumos
- Registro de ventas
- Control de comisiones
- Reportes y estadísticas
- Dashboard operativo

La aplicación NO está orientada a:
- Reservas online
- Aplicaciones móviles
- Clientes externos
- Servicios en la nube
- Sincronización online

El enfoque principal es:
- rapidez
- simplicidad
- estabilidad
- control interno
- funcionamiento offline

---

# Tecnologías Recomendadas

## Frontend
- ElectronJS
- React
- TypeScript

## Base de Datos
- SQLite

## UI
- Material UI
o
- Ant Design

---

# Características Generales

- Aplicación de escritorio
- Funcionamiento completamente offline
- Pantalla completa fija
- Posibilidad de minimizar y cerrar
- Interfaz moderna y rápida
- Sistema modular
- Arquitectura escalable

---

# Estructura General de la Aplicación

## Menú Superior

Contendrá:

- Logo del negocio
- Buscador rápido global
- Notificaciones
- Usuario actual
- Fecha y hora
- Accesos rápidos

### Buscador Rápido

Permitirá buscar:

- Personas
- Atenciones
- Insumos
- Ventas
- Personal

Resultados desplegados mediante popup seleccionable.

---

# Menú Lateral

- Dashboard
- Atenciones
- Personas
- Personal
- Insumos
- Ventas
- Reportes
- Ajustes
- Salir

---

# Sistema de Login

## Características

- Inicio de sesión mediante correo y contraseña
- Recuperación de contraseña
- Mostrar/Ocultar contraseña
- Mantener sesión iniciada
- Validación de credenciales
- Roles de usuario

---

# Roles del Sistema

## Administrador

Acceso total al sistema.

Puede:
- Registrar atenciones
- Registrar ventas
- Gestionar personal
- Gestionar personas
- Gestionar insumos
- Visualizar reportes
- Configurar sistema
- Gestionar comisiones

---

## Empleado

Acceso limitado.

Puede:
- Registrar atenciones
- Visualizar sus comisiones
- Visualizar información necesaria para trabajar

---

# Dashboard Principal

## Información mostrada

### Indicadores

- Atenciones del día
- Ganancias del día
- Ventas realizadas
- Personal activo
- Stock crítico

---

## Gráficos

- Índice de atención semanal
- Rendimiento por empleado
- Ventas por período
- Insumos más utilizados

---

## Panel en Tiempo Real

- Personal atendiendo
- Últimas atenciones
- Actividad reciente

---

# Módulo Personas

Gestión de clientes/pacientes.

---

# Ficha de Persona

## Datos básicos

- ID interno
- Nombre completo
- Teléfono
- Correo
- Fecha de nacimiento
- Dirección
- Observaciones generales

---

## Datos Clínicos (Opcional)

Dependiendo del rubro:

- Enfermedades
- Diabetes
- Alergias
- Medicamentos
- Observaciones especiales

---

# Historial de Persona

Cada ficha debe mostrar:

- Atenciones realizadas
- Fecha de atención
- Profesional asociado
- Tratamiento realizado
- Observaciones
- Valor cobrado

---

# Adjuntos

Posibilidad de almacenar:

- Imágenes
- Fotografías
- Documentos
- Archivos relacionados

---

# Alertas de Persona

Etiquetas o advertencias como:

- Cliente frecuente
- Cliente con deuda
- Cliente sensible
- Cliente bloqueado

---

# Módulo Personal

Gestión de empleados y trabajadores.

---

# Características

- Registrar empleado
- Editar empleado
- Desactivar empleado
- Eliminar empleado

---

# Datos del Personal

- Nombre
- Teléfono
- Correo
- Especialidad
- Comisión
- Sueldo base
- Horario laboral
- Estado actual

---

# Estados del Personal

- Disponible
- Atendiendo
- Ausente

---

# Módulo Atenciones

Núcleo principal del sistema.

---

# Flujo de Atención

1. Buscar persona
2. Abrir ficha
3. Registrar atención
4. Asociar empleado
5. Asociar insumos utilizados
6. Guardar observaciones
7. Finalizar atención

---

# Registro de Atención

## Datos registrados

- Persona
- Empleado
- Tipo de atención
- Fecha
- Hora
- Valor
- Observaciones
- Insumos utilizados

---

# Estados de Atención

- En espera
- En proceso
- Finalizada
- Anulada

---

# Módulo Insumos

Gestión logística y control de productos.

---

# Características

- Registrar insumo
- Editar insumo
- Eliminar insumo
- Control de stock
- Movimiento de stock

---

# Datos del Insumo

- Nombre
- Código
- Categoría
- Precio compra
- Precio venta
- Cantidad
- Proveedor

---

# Control de Stock

## Movimientos

- Entrada
- Salida
- Ajuste manual

---

# Automatización

Cuando un insumo sea utilizado en una atención:
- el stock disminuirá automáticamente.

---

# Alertas de Stock

- Stock bajo
- Producto agotado
- Producto próximo a agotarse
- Producto vencido

---

# Módulo Ventas

Registro de ventas directas.

---

# Características

- Registrar venta
- Venta múltiple
- Aplicar descuentos
- Asociar vendedor

---

# Métodos de Pago

- Efectivo
- Débito
- Crédito
- Transferencia

---

# Comisiones

Sistema configurable de comisiones.

---

# Características

- Comisión por atención
- Comisión por venta
- Comisión personalizada

---

# Información Disponible

- Total vendido
- Comisión generada
- Historial mensual

---

# Módulo Reportes

Sistema de reportes administrativos.

---

# Reportes Disponibles

## Personas

- Historial completo
- Personas frecuentes
- Total gastado

---

## Personal

- Rendimiento
- Atenciones realizadas
- Comisiones generadas

---

## Ventas

- Ventas diarias
- Ventas mensuales
- Métodos de pago

---

## Insumos

- Productos más utilizados
- Stock crítico
- Movimientos

---

# Exportación

Posibilidad de exportar:

- PDF
- Excel

---

# Ajustes del Sistema

## Configuración General

- Nombre del negocio
- Logo
- Dirección
- Teléfono
- Configuración de impresora

---

## Configuración Avanzada

- Tema oscuro/claro
- Configuración de respaldos
- Porcentajes
- Configuración general del sistema

---

# Sistema de Respaldo

Funcionalidad crítica para funcionamiento local.

---

# Características

- Respaldo manual
- Respaldo automático
- Restauración de respaldos

---

# Seguridad

## Características

- Roles y permisos
- Protección de sesión
- Validaciones internas

---

# Auditoría

Registro de acciones importantes.

---

# Logs del Sistema

Guardar:

- Usuario que modificó
- Usuario que eliminó
- Fecha
- Hora
- Acción realizada

---

# Soft Delete

Los registros eliminados no se borrarán físicamente.

Se marcarán como:
- eliminados
- desactivados

---

# Validaciones

El sistema debe impedir:

- Stock negativo
- Datos duplicados
- Ventas inválidas
- Registros inconsistentes

---

# Arquitectura Recomendada

## Separación Modular

- Personas
- Personal
- Atenciones
- Insumos
- Ventas
- Reportes
- Configuración

---

# Estructura Base de Datos

## Tablas Principales

- Personas
- Personal
- Atenciones
- DetalleAtencion
- Insumos
- MovimientoInsumos
- Ventas
- DetalleVenta
- Usuarios
- Configuracion
- Logs

---

# Fases de Desarrollo

## FASE 1

- Login
- Dashboard
- Personas
- Atenciones

---

## FASE 2

- Insumos
- Ventas
- Reportes

---

## FASE 3

- Comisiones
- Auditoría
- Respaldos automáticos
- Estadísticas avanzadas

---

# Objetivo Final

Crear una plataforma sólida, rápida y profesional para administración interna y logística de atención, enfocada en funcionamiento local, simplicidad operativa y escalabilidad futura.

---

# Lenguaje
TypeScript + Electron + React 
+ SQLite


