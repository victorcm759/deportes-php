# Registro deportivo digitalizado
_Víctor Català Mendoza_

Un registro deportivo digitalizado, con PHP y PostgreSQL (alojado en [Supabase](https://supabase.com)). Contiene todos los registros de medallas deportivas desde 2023, y de partidos de boccia desde 2024.

<!--[Documento de Google dinámico](https://docs.google.com/document/d/1CwKa4SaaCesZDvThIQ9_6vSuLaOvqAgOY2TYRmLJsfU/edit?usp=sharing)-->

## Funciones

|Función|Descripción|
|-------|-----------|
|Registro de medallas|Todas las medallas y participaciones, con resúmenes por deporte, tipo de competición y año|
|Resultados de partidos|Partidos de boccia con sus parciales, resumen por rival, por pareja y por comunidad autónoma|
|Registro de competiciones|Competiciones disputadas, con el recuento de medallas de cada una|
|Filtraje|Filtrar por deporte, tipo de competición, medalla (si se aplica), lugar, fechas, etc. Las búsquedas no distinguen mayúsculas ni tildes|
|Próximas competiciones|La página de inicio muestra las próximas competiciones de un calendario de Google Calendar (Fecha · Deporte · Competición · Sede · Provincia · Comunidad)|
|Registros pasados|Se prepara una consulta preparada para filtrar por temporada (solo boccia)|

## Estructura

|Archivo|Contenido|
|-------|---------|
|`index.php`|Página de inicio y tabla de próximas competiciones|
|`medallero.php`|Registro de medallas|
|`partidos.php`|Resultados de partidos de boccia|
|`competiciones.php`|Registro de competiciones|
|`pasado/`|Temporadas pasadas|
|`conexion.php`|Conexión a PostgreSQL con PDO|
|`ical.php`|Lectura del calendario de Google Calendar (formato iCal)|
|`funciones.php`|Funciones auxiliares de presentación|
|`config.example.php`|Plantilla de configuración (copiar como `config.php`)|
|`sql/supabase-schema.sql`|Tablas, vistas y seguridad para Supabase|
|`sql/medallero-data.sql`|Datos del registro|
|`sql/medallero-schema.sql`|Esquema original de MySQL (solo como referencia)|

## Instalación

### 1. Base de datos (Supabase)

1. Crea un proyecto en Supabase.
2. En **SQL Editor**, ejecuta `sql/supabase-schema.sql` y después `sql/medallero-data.sql`.

El esquema crea las tablas, las vistas y la función `normalizar()`, que permite buscar sin distinguir mayúsculas ni tildes. También activa la seguridad por filas (RLS) con lectura pública: desde la API solo se pueden leer los datos, no modificarlos.

### 2. PHP

Hace falta PHP 8.2 o superior con las extensiones `pdo_pgsql` y `curl`. En XAMPP, quita el `;` de estas líneas de `php.ini` y reinicia Apache:

```ini
extension=pdo_pgsql
extension=curl
```

### 3. Configuración

Copia `config.example.php` como `config.php` y rellénalo:

- **Base de datos:** host, usuario y contraseña del **Session pooler** de Supabase (botón **Connect** del proyecto).
- **Calendario (opcional):** en Google Calendar, **Configuración → (tu calendario) → Integrar el calendario → Dirección secreta en formato iCal**. Sin ella, la página de inicio no muestra las próximas competiciones.

`config.php` está en `.gitignore`: contiene la contraseña y la dirección secreta del calendario, así que no debe subirse nunca al repositorio.

## Próximas competiciones

Para que cada columna se rellene bien, los eventos de Google Calendar deben seguir este formato:

- **Título:** el deporte, dos puntos y la competición. Por ejemplo, `Boccia: Liga Catalana (Jornada 1)`. También vale `Boccia - Liga Catalana`.
- **Ubicación:** la que propone Google al buscar el lugar, por ejemplo `Molins de Rei, Barcelona, España`. La provincia se obtiene de la ubicación (o de su código postal) y la comunidad autónoma, de la provincia.

Solo se muestran las competiciones que aún no han terminado; las canceladas no aparecen. El calendario se guarda en caché 10 minutos, así que los cambios pueden tardar un poco en verse.
