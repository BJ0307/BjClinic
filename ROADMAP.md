# BJ_CLINIC — ROADMAP DE DESARROLLO

Roadmap completo para el desarrollo del sistema BJ_CLINIC.

---

# OBJETIVO DEL SISTEMA

BJ_CLINIC es una aplicación de escritorio enfocada en:

- logística interna
- gestión de personas
- registro de atenciones
- control de personal
- control de insumos
- ventas
- reportes
- estadísticas

El sistema funcionará completamente offline utilizando SQLite.

---

# STACK TECNOLÓGICO

## Frontend
- React
- TypeScript

## Escritorio
- ElectronJS

## Base de Datos
- SQLite

## ORM
- Prisma

## UI
- Material UI

---

# ETAPA 0 — DEFINICIÓN DEL PROYECTO

Objetivo:
Definir el alcance y estructura inicial del sistema.

---

## 0.1 Definir Alcance

### El sistema SI hará:

- Gestión de personas
- Gestión de personal
- Registro de atenciones
- Control de insumos
- Registro de ventas
- Reportes
- Dashboard administrativo

---

### El sistema NO hará:

- Reservas online
- Sincronización nube
- Aplicación móvil
- Portal web clientes

---

## 0.2 Definir Roles

### Administrador
Acceso total.

### Empleado
Acceso limitado.

---

## 0.3 Definir Flujo Operacional

```txt
PERSONA → ATENCIÓN → INSUMOS → VENTA → REPORTES
```

---

# ETAPA 1 — DISEÑO DEL SISTEMA

Objetivo:
Diseñar la arquitectura antes de programar.

---

# 1.1 Diseño Base de Datos

---

## Tabla Usuarios

```txt
- id
- correo
- contraseña
- rol
- activo
- fecha_creacion
```

---

## Tabla Personal

```txt
- id
- nombre
- telefono
- correo
- especialidad
- comision
- estado
- activo
```

---

## Tabla Personas

```txt
- id
- nombre
- telefono
- correo
- direccion
- fecha_nacimiento
- observaciones
```

---

## Tabla Atenciones

```txt
- id
- persona_id
- personal_id
- fecha
- hora_inicio
- hora_fin
- observaciones
- total
- estado
```

---

## Tabla DetalleAtencion

```txt
- id
- atencion_id
- insumo_id
- cantidad
```

---

## Tabla Insumos

```txt
- id
- nombre
- codigo
- stock
- precio_compra
- precio_venta
- categoria
```

---

## Tabla MovimientoInsumos

```txt
- id
- insumo_id
- tipo
- cantidad
- fecha
- observacion
```

---

## Tabla Ventas

```txt
- id
- fecha
- total
- metodo_pago
- vendedor_id
```

---

## Tabla DetalleVenta

```txt
- id
- venta_id
- insumo_id
- cantidad
- precio
```

---

## Tabla Logs

```txt
- id
- usuario_id
- accion
- fecha
- descripcion
```

---

# 1.2 Diseño Arquitectura

---

## Estructura Proyecto

```txt
BJ_CLINIC/
│
├── electron/
├── prisma/
├── src/
│   ├── components/
│   ├── modules/
│   ├── pages/
│   ├── services/
│   ├── database/
│   ├── hooks/
│   ├── utils/
│   ├── layouts/
│   ├── routes/
│   └── types/
│
├── assets/
└── package.json
```

---

# 1.3 Diseño UI/UX

---

## Crear Diseño:

- Login
- Dashboard
- Menú lateral
- Menú superior
- Tablas
- Formularios
- Modales
- Popups

---

## Diseñar:

- Tema oscuro
- Tema claro
- Tipografía
- Espaciados
- Colores

---

# ETAPA 2 — CONFIGURACIÓN DEL PROYECTO

Objetivo:
Preparar entorno base.

---

# 2.1 Inicializar Proyecto

---

## Instalar:

```bash
npm create vite@latest
```

---

## Instalar React + TypeScript

---

## Instalar Electron

---

## Instalar Prisma

---

## Instalar SQLite

---

# 2.2 Configuración Base

---

## Configurar:

- ESLint
- Prettier
- Alias rutas
- Variables entorno

---

# 2.3 Configuración UI

---

## Instalar:

- Material UI
- React Router
- Zustand
- React Hook Form
- Zod

---

# ETAPA 3 — AUTENTICACIÓN

Objetivo:
Crear acceso seguro al sistema.

---

# 3.1 Login

---

## Crear:

- formulario login
- validaciones
- sesión usuario

---

# 3.2 Recuperar Contraseña

---

## Implementar:

- recuperación local
- cambio contraseña

---

# 3.3 Roles

---

## Implementar permisos:

- administrador
- empleado

---

# ETAPA 4 — LAYOUT PRINCIPAL

Objetivo:
Construir estructura visual base.

---

# 4.1 Menú Superior

---

## Agregar:

- logo
- buscador global
- perfil usuario
- notificaciones

---

# 4.2 Menú Lateral

---

## Opciones:

- Dashboard
- Atenciones
- Personas
- Personal
- Insumos
- Ventas
- Reportes
- Ajustes

---

# 4.3 Sistema Rutas

---

## Crear rutas protegidas.

---

# ETAPA 5 — MÓDULO PERSONAS

Objetivo:
Gestionar fichas de clientes/pacientes.

---

# 5.1 CRUD Personas

---

## Funciones:

- crear
- editar
- eliminar
- visualizar

---

# 5.2 Ficha Persona

---

## Mostrar:

- datos personales
- observaciones
- historial atenciones

---

# 5.3 Adjuntos

---

## Permitir:

- imágenes
- documentos

---

# ETAPA 6 — MÓDULO PERSONAL

Objetivo:
Gestionar empleados.

---

# 6.1 CRUD Personal

---

## Funciones:

- crear empleado
- editar
- desactivar
- eliminar

---

# 6.2 Estados Personal

---

## Estados:

- disponible
- atendiendo
- ausente

---

# ETAPA 7 — MÓDULO INSUMOS

Objetivo:
Control logístico y stock.

---

# 7.1 CRUD Insumos

---

## Funciones:

- registrar
- editar
- eliminar
- visualizar

---

# 7.2 Movimiento Stock

---

## Tipos:

- entrada
- salida
- ajuste

---

# 7.3 Alertas Stock

---

## Detectar:

- stock bajo
- agotado
- vencido

---

# ETAPA 8 — MÓDULO ATENCIONES

Objetivo:
Registrar servicios realizados.

---

# 8.1 Flujo Atención

```txt
Buscar Persona
→ Registrar Atención
→ Asociar Empleado
→ Asociar Insumos
→ Finalizar Atención
```

---

# 8.2 Registro Atención

---

## Registrar:

- persona
- empleado
- fecha
- observaciones
- total
- estado

---

# 8.3 Estados Atención

---

## Estados:

- espera
- proceso
- finalizada
- anulada

---

# ETAPA 9 — MÓDULO VENTAS

Objetivo:
Registrar ventas independientes.

---

# 9.1 Registro Ventas

---

## Permitir:

- múltiples productos
- descuentos
- métodos pago

---

# 9.2 Métodos Pago

---

## Tipos:

- efectivo
- débito
- crédito
- transferencia

---

# ETAPA 10 — DASHBOARD

Objetivo:
Visualización rápida del negocio.

---

# 10.1 Tarjetas Resumen

---

## Mostrar:

- atenciones día
- ventas día
- ingresos
- stock crítico

---

# 10.2 Gráficos

---

## Implementar:

- atención semanal
- ventas mensuales
- rendimiento empleados

---

# ETAPA 11 — REPORTES

Objetivo:
Generar estadísticas y reportes.

---

# 11.1 Reportes Personas

---

## Mostrar:

- historial
- frecuencia
- gastos

---

# 11.2 Reportes Personal

---

## Mostrar:

- rendimiento
- comisiones
- atenciones

---

# 11.3 Reportes Insumos

---

## Mostrar:

- stock crítico
- movimientos
- consumo

---

# 11.4 Exportación

---

## Exportar:

- PDF
- Excel

---

# ETAPA 12 — COMISIONES

Objetivo:
Control de pagos variables.

---

# 12.1 Comisión Atención

---

## Calcular:

- porcentaje atención

---

# 12.2 Comisión Venta

---

## Calcular:

- porcentaje venta

---

# ETAPA 13 — AJUSTES

Objetivo:
Configurar comportamiento sistema.

---

# 13.1 Configuración General

---

## Permitir:

- logo
- nombre empresa
- dirección
- impresora

---

# 13.2 Tema

---

## Implementar:

- oscuro
- claro

---

# ETAPA 14 — SEGURIDAD

Objetivo:
Proteger integridad del sistema.

---

# 14.1 Auditoría

---

## Registrar:

- modificaciones
- eliminaciones
- accesos

---

# 14.2 Soft Delete

---

## No eliminar físicamente:

- marcar eliminados

---

# 14.3 Validaciones

---

## Evitar:

- stock negativo
- duplicados
- datos inválidos

---

# ETAPA 15 — RESPALDOS

Objetivo:
Evitar pérdida información.

---

# 15.1 Backup Manual

---

## Crear:

- exportación BD

---

# 15.2 Backup Automático

---

## Programar:

- diario
- semanal

---

# ETAPA 16 — OPTIMIZACIÓN

Objetivo:
Mejorar rendimiento y experiencia.

---

# 16.1 Optimización UI

---

## Mejorar:

- tablas
- filtros
- búsqueda rápida

---

# 16.2 Optimización Sistema

---

## Revisar:

- consultas lentas
- memoria
- rendimiento Electron

---

# ETAPA 17 — EMPAQUETADO

Objetivo:
Distribuir aplicación.

---

# 17.1 Build Producción

---

## Generar:

- .exe Windows

---

# 17.2 Instalador

---

## Crear:

- instalador automático

---

# ETAPA 18 — FUTURAS MEJORAS

---

## Posibles funcionalidades futuras

- multi sucursal
- sincronización nube
- aplicación móvil
- IA reportes
- lector código barras
- impresión avanzada
- caja diaria

---

# OBJETIVO FINAL

Construir una aplicación administrativa profesional, rápida y estable enfocada en logística y gestión interna de atención, funcionando completamente offline y preparada para escalar a futuro.
