# orsCartolas: diagrama y diccionario de datos

Fuente: `Cartolas.sql` (SQL Server). El archivo define **18 tablas**. Los nombres, tipos, nulabilidad y relaciones que siguen se basan en el DDL; el propósito se infiere de los nombres y de las descripciones extendidas incluidas en el script.

## Diagrama entidad-relación

![Diagrama de orsCartolas](./Cartolas.png)

## Relaciones entre entidades y cardinalidades

![Diagrama de orsCartolas](./orsCartolas-MER.drawio.png)

## Convenciones

- `PK`: clave primaria; los `Id` definidos como `IDENTITY(1,1)` son autoincrementales.
- `NULL`/`NOT NULL`: nulabilidad indicada en el DDL. Cuando se omite una marca, se indica expresamente.
- `FK`: clave foránea declarada en SQL.
- En SQL Server, `float` es aproximado; para importes financieros conviene evaluar `decimal(p,s)`.

## Diccionario de tablas

### Bancos
Catálogo de bancos y códigos de mapeo.

| Columna | Tipo | Nulo | Descripción |
|---|---|---:|---|
| Id | int, IDENTITY, PK | No | Identificador interno. |
| Descripcion | nvarchar(400) | Sí | Nombre o descripción del banco. |
| CodigoBancoEstandar | nvarchar(200) | No | Código estándar del banco. |
| CodigoBancoDim | int | Sí | Código usado por dimensión/sistema externo. |
| FechaCreacion | datetime | Sí | Fecha de creación. |
| FechaActualizacion | datetime | Sí | Última actualización. |
| Habilitado | bit | Sí | Indicador de habilitación. |
| Eliminado | bit | No | Eliminación lógica; default 0. |

### AccesoBanco
Acceso o vínculo de conexión bancaria asociado al cliente/usuario y a Fintoc.

| Columna | Tipo | Nulo | Descripción |
|---|---|---:|---|
| Id | int, IDENTITY, PK | No | Identificador interno. |
| Descripcion | nvarchar(400) | Sí | Descripción del acceso. |
| LinkAcceso | nvarchar(200) | No | Link de acceso otorgado por Fintoc. |
| LlaveAcceso | nvarchar(200) | No | Clave de acceso otorgada por Fintoc. Tratar como secreto. |
| FechaCreacion | datetime | Sí | Fecha de creación del acceso. |
| FechaActualizacion | datetime | Sí | Fecha de actualización. |
| IdBanco | int, FK → Bancos.Id | Sí | Banco al que corresponde. |
| Habilitado | bit | Sí | Estado del acceso. |
| RutUsuario | nvarchar(200) | No | RUT del usuario asociado. |
| IdFintoc | nvarchar(200) | No | Identificador Fintoc del link. |
| Eliminado | bit | No | Eliminación lógica. |

### Cuentas
Cuenta bancaria obtenida para un banco, con identificadores y datos de saldo/titular.

| Columna | Tipo | Nulo | Descripción |
|---|---|---:|---|
| Id | int, IDENTITY, PK | No | Identificador interno. |
| Descripcion | nvarchar(400) | Sí | Descripción. |
| IdFintoc | nvarchar(200) | Sí | Identificador de cuenta en Fintoc. |
| TipoCuenta | nvarchar(200) | Sí | Tipo de cuenta. |
| NumeroCuenta | nvarchar(200) | Sí | Número de cuenta. |
| NombreCuenta | nvarchar(300) | Sí | Nombre mostrado para la cuenta. |
| NombreOficial | nvarchar(200) | Sí | Nombre oficial informado. |
| Disponible | float | Sí | Monto disponible. |
| SaldoDisponible | float | Sí | Saldo disponible. |
| MontoLimite | float | Sí | Límite asociado a la cuenta. |
| RutTitular | nvarchar(200) | Sí | RUT del titular. |
| NombreTitular | nvarchar(200) | Sí | Nombre del titular. |
| Moneda | nvarchar(200) | Sí | Moneda de la cuenta. |
| FechaActualizacion | nvarchar(200) | Sí | Fecha de actualización guardada como texto. |
| IdBanco | int, FK → Bancos.Id | Sí | Banco de la cuenta. |
| EsPrincipal | bit | No | Indica cuenta principal; default 0. |

### Movimientos
Registro central de cartola: movimiento, monto, fechas, referencia, tipo y cuenta.

| Columna | Tipo | Nulo | Descripción |
|---|---|---:|---|
| Id | int, IDENTITY, PK | No | Identificador interno. |
| Descripcion | nvarchar(400) | No | Glosa/descripcion del movimiento. |
| IdFintocMovimiento | nvarchar(200) | Sí | Identificador único del movimiento en Fintoc. |
| MontoMovimiento | float | Sí | Importe; comentarios del DDL indican positivo para abono y negativo para cargo. |
| Moneda | nvarchar(200) | No | Moneda del movimiento. |
| FechaContableMovimiento | datetime | No | Fecha contable. |
| FechaTransaccionMovimiento | datetime | Sí | Fecha de transacción, cuando existe. |
| TipoOrigenMovimiento | nvarchar(200) | Sí | Origen/categoría, por ejemplo transferencia o cheque. |
| TipoMovimiento | bit | No | Tipo abono/cargo; descripción DDL: abono=0, cargo=1. |
| ComentariosTransferenciaOrigen | nvarchar(400) | Sí | Comentarios de transferencia. |
| IdCodigoReferencia | nvarchar(200) | Sí | Referencia bancaria, operación o número de documento. |
| ChequeConfirmacion | bit | No | Indica cheque pendiente de confirmación según la descripción DDL. |
| IdCuenta | int, FK → Cuentas.Id | Sí | Cuenta a la que pertenece. |
| IdEstadoMovimiento | int, FK → EstadoMovimiento.Id | Sí | Estado del movimiento. |
| Notificado | bit | No | Marca de notificación; default 0. |

### EstadoMovimiento
Catálogo de estados aplicables a movimientos.

| Columna | Tipo | Nulo | Descripción |
|---|---|---:|---|
| Id | int, IDENTITY, PK | No | Identificador. |
| Descripcion | nvarchar(400) | Sí | Nombre/descripcion del estado. |
| TipoEstado | nvarchar(200) | Sí | Clasificación del estado. |

### DetalleTransferencias
Datos complementarios del origen de una transferencia ligada a un movimiento.

| Columna | Tipo | Nulo | Descripción |
|---|---|---:|---|
| Id | int, IDENTITY, PK | No | Identificador. |
| Descripcion | nvarchar(400) | Sí | Descripción. |
| TipoMovimiento | bit | No | Abono/cargo según la descripción DDL (abono=0, cargo=1). |
| RutCuentaOrigen | nvarchar(200) | Sí | RUT del titular de cuenta origen. |
| NombreCuentaOrigen | nvarchar(200) | Sí | Nombre del titular origen. |
| NumeroCuentaOrigen | nvarchar(200) | Sí | Número de cuenta origen. |
| IdBancoOrigen | nvarchar(200) | Sí | Identificador del banco origen. |
| NombreBancoOrigen | nvarchar(400) | Sí | Nombre del banco origen. |
| PaisOrigen | nvarchar(200) | Sí | País del banco origen. |
| IdMovimiento | int, FK → Movimientos.Id | Sí | Movimiento asociado. |

### Asociacion
Relaciona un movimiento con el sistema que lo procesó y el estado de asociación/pago.

| Columna | Tipo | Nulo | Descripción |
|---|---|---:|---|
| Id | int, IDENTITY, PK | No | Identificador. |
| Descripcion | nvarchar(400) | Sí | Descripción. |
| FechaRegistroEvento | datetime | Sí | Fecha de registro del movimiento/evento. |
| IdEstadoAsociacion | int, FK → EstadoAsociacion.Id | Sí | Estado de asociación. |
| IdSistemas | int, FK → Sistemas.Id | Sí | Sistema relacionado. |
| IdMovimiento | int, FK → Movimientos.Id | Sí | Movimiento asociado. |
| IdPago | int | Sí | Identificador de pago; sin FK declarada. |
| FechaPago | datetime | Sí | Fecha de pago. |
| UsuarioPago | nvarchar(200) | Sí | Usuario que registra el pago. |
| FechaReversa | datetime | Sí | Fecha de reversa. |
| FechaActualizacion | datetime | Sí | Fecha de actualización. |

### EstadoAsociacion
Catálogo de estados para el ciclo de asociación/pago.

| Columna | Tipo | Nulo | Descripción |
|---|---|---:|---|
| Id | int, IDENTITY, PK | No | Identificador. |
| Descripcion | nvarchar(400) | Sí | Nombre/descripcion. |
| TipoEstado | nvarchar(200) | Sí | Tipo de estado. |

### Sistemas
Catálogo de sistemas integrados y permisos de escritura.

| Columna | Tipo | Nulo | Descripción |
|---|---|---:|---|
| Id | int, IDENTITY, PK | No | Identificador. |
| Descripcion | nvarchar(400) | Sí | Nombre/descripcion. |
| Codigo | nvarchar(200) | Sí | Código de sistema. |
| Habilitado | bit | Sí | Indicador habilitado. |
| PermisoEscritura | bit | Sí | Indica si puede escribir; si no, sería de solo lectura según descripción. |
| Eliminado | bit | No | Eliminación lógica; default 0. |

### DetalleDocumentos
Metadatos de documentos comerciales que pueden vincularse a asociaciones.

| Columna | Tipo | Nulo | Descripción |
|---|---|---:|---|
| Id | int, IDENTITY, PK | No | Identificador. |
| Descripcion | nvarchar(400) | Sí | Descripción. |
| RutDeudor | nvarchar(200) | Sí | RUT del deudor. |
| RutCliente | nchar(200) | Sí | RUT del cliente. `nchar` es longitud fija. |
| NumeroDocumento | int | Sí | Número de factura/documento. |
| NumeroOperacion | int | Sí | Número de operación que identifica el documento. |

### DocumentosPorMovimiento
Tabla puente entre documentos y asociaciones; permite asociar documentos a una asociación.

| Columna | Tipo | Nulo | Descripción |
|---|---|---:|---|
| Id | int, IDENTITY, PK | No | Identificador de la fila puente. |
| IdDocumento | int, FK → DetalleDocumentos.Id | Sí | Documento relacionado. |
| IdAsociacion | int, FK → Asociacion.Id | Sí | Asociación relacionada. |

### Procesos
Ejecuciones de descarga/consulta bancaria asociadas conceptualmente a un acceso.

| Columna | Tipo | Nulo | Descripción |
|---|---|---:|---|
| Id | int, IDENTITY, PK | No | Identificador. |
| Descripcion | nvarchar(400) | Sí | Descripción. |
| FechaInicio | datetime | Sí | Inicio del proceso. |
| FechaTermino | datetime | Sí | Término del proceso. |
| DetalleDescarga | nvarchar(max) | Sí | Resultado/detalle de descarga. |
| IdAccesoBanco | int | Sí | Acceso usado; referencia lógica a AccesoBanco, sin FK en el DDL. |
| EstadoProceso | bit | Sí | Estado del proceso. |

### Detalles
Detalle paginado de resultados de consulta asociados a un proceso.

| Columna | Tipo | Nulo | Descripción |
|---|---|---:|---|
| Id | int, IDENTITY, PK | No | Identificador. |
| Descripcion | nvarchar(400) | Sí | Descripción. |
| ResultadoConsulta | nvarchar(max) | Sí | Respuesta/resultados de consulta. |
| IdProceso | int, FK → Procesos.Id | Sí | Proceso padre. |
| EstadoProceso | bit | Sí | Estado del procesamiento del detalle. |
| NroPagina | int | Sí | Número de página del resultado. |

### ProcesoLinks
Bitácora de procesos de descarga relacionados aparentemente con links.

| Columna | Tipo | Nulo | Descripción |
|---|---|---:|---|
| Id | int, IDENTITY, PK | No | Identificador. |
| Descripcion | nvarchar(400) | Sí | Descripción. |
| FechaInicio | datetime | Sí | Inicio. |
| FechaTermino | datetime | Sí | Término. |
| DetalleDescarga | nvarchar(max) | Sí | Resultado/detalle de descarga. |
| EstadoProceso | bit | Sí | Estado. |

### LogAuditoria
Audita cambios indicando actor, acción, objeto y valores antes/después.

| Columna | Tipo | Nulo | Descripción |
|---|---|---:|---|
| Id | int, IDENTITY, PK | No | Identificador. |
| Descripcion | nvarchar(400) | Sí | Descripción del evento. |
| TipoAccion | nvarchar(200) | Sí | Acción (el DDL menciona modificar, actualizar o borrar). |
| Usuario | nvarchar(200) | Sí | Usuario que ejecutó el cambio. |
| FechaModificacion | datetime | Sí | Fecha del cambio. |
| ObjetoModificado | nvarchar(400) | Sí | Objeto/campo modificado. |
| SistemaOrigenModificacion | nvarchar(400) | Sí | Sistema origen. |
| DatoAntes | nvarchar(400) | Sí | Valor anterior. |
| DatoDespues | nvarchar(400) | Sí | Valor posterior. |

### LogApplication
Log técnico de aplicación (formato compatible con logger estructurado).

| Columna | Tipo | Nulo | Descripción |
|---|---|---:|---|
| Id | int, IDENTITY | No | Identificador; no se declara como PK. |
| Date | datetime | No | Fecha/hora del evento. |
| Thread | varchar(255) | No | Hilo de ejecución. |
| Source | nvarchar(80) | No | Fuente. |
| Level | varchar(50) | No | Nivel de severidad. |
| Logger | varchar(255) | No | Logger. |
| Message | nvarchar(max) | No | Mensaje. |
| Exception | varchar(2000) | Sí | Excepción, si hubo. |
| HostName | nvarchar(80) | No | Host que registró el evento. |

### logEliminaBancos
Registro de operaciones de eliminación/cambio de bancos o sus identificadores Fintoc.

| Columna | Tipo | Nulo | Descripción |
|---|---|---:|---|
| Id | int, IDENTITY | No | Identificador; no se declara como PK. |
| Date | datetime | No | Fecha/hora. |
| Banco | nvarchar(400) | No | Nombre del banco. |
| CodigoBanco | int | No | Código bancario. |
| IdFintocInicial | nvarchar(200) | No | Identificador Fintoc inicial. |
| IdFintocFinal | nvarchar(200) | No | Identificador Fintoc final. |
| Descripcion | nvarchar(max) | No | Detalle de la operación. |

### sysssislog
Log de eventos de SQL Server Integration Services (SSIS); tabla técnica sin relaciones con el modelo de negocio.

| Columna | Tipo | Nulo | Descripción |
|---|---|---:|---|
| id | int, IDENTITY, PK | No | Identificador. |
| event | sysname | No | Nombre del evento. |
| computer | nvarchar(128) | No | Equipo. |
| operator | nvarchar(128) | No | Operador. |
| source | nvarchar(1024) | No | Origen del evento. |
| sourceid | uniqueidentifier | No | Identificador de origen. |
| executionid | uniqueidentifier | No | Identificador de ejecución. |
| starttime | datetime | No | Inicio. |
| endtime | datetime | No | Fin. |
| datacode | int | No | Código de datos/resultado. |
| databytes | image | Sí | Datos binarios; tipo legado `image`. |
| message | nvarchar(2048) | No | Mensaje del evento. |

## Relaciones declaradas por el DDL

| Tabla hija | Columna | Tabla padre | Columna |
|---|---|---|---|
| AccesoBanco | IdBanco | Bancos | Id |
| Cuentas | IdBanco | Bancos | Id |
| Movimientos | IdCuenta | Cuentas | Id |
| Movimientos | IdEstadoMovimiento | EstadoMovimiento | Id |
| DetalleTransferencias | IdMovimiento | Movimientos | Id |
| Asociacion | IdEstadoAsociacion | EstadoAsociacion | Id |
| Asociacion | IdMovimiento | Movimientos | Id |
| Asociacion | IdSistemas | Sistemas | Id |
| DocumentosPorMovimiento | IdDocumento | DetalleDocumentos | Id |
| DocumentosPorMovimiento | IdAsociacion | Asociacion | Id |
| Detalles | IdProceso | Procesos | Id |
