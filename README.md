# Icinga Docker Compose

Docker Compose stack para desplegar un entorno completo de monitoreo con:

- **Icinga 2** — motor de monitoreo
- **Icinga DB** — persistencia de datos de monitoreo
- **Icinga Web 2** — interfaz web
- **Icinga DB Web** — módulo web para Icinga DB
- **Icinga Director** — gestión de configuración visual
- **Icinga Reporting** — reportes de SLA y disponibilidad

## Requisitos

- Docker y Docker Compose v2

## Inicio rápido

```bash
cp .env.example .env        # Opcional: personaliza contraseñas y versiones
docker compose up -d
```

- **Icinga Web 2**: http://localhost:8280
- **Icinga 2 API**: https://localhost:5775

### Credenciales por defecto

| Servicio | Usuario | Contraseña |
|----------|---------|------------|
| Icinga Web 2 | `icingaadmin` | `icinga` |
| Icinga 2 API | `root` | (auto-generada) |
| Icinga 2 API | `icingaweb` | `icingaweb` |

La contraseña `root` del API se genera automáticamente al iniciar:
```bash
docker run --rm -v docker-compose-icinga_icinga2:/data:ro alpine cat /data/etc/icinga2/conf.d/api-users.conf
```

## Primer arranque

### 1. Setup wizard de Icinga Web 2

```bash
docker exec docker-compose-icinga-icingaweb-1 icingacli setup token create
```

Abrir http://localhost:8280/setup e ingresar el token. Completar el wizard con los siguientes datos:

| Sección | Campo | Valor |
|---------|-------|-------|
| Authentication | Database | |
| Database Resource | Resource Name | `icingaweb-mysql` |
| | Host | `mysql` |
| | Database | `icingaweb` |
| | Username / Password | `icingaweb` / `icingaweb` |
| Icinga DB Resource | Resource Name | `icingadb` |
| | Host | `mysql` |
| | Database | `icingadb` |
| | Username / Password | `icingadb` / `icingadb` |
| Redis | Primary Host | `icingadb-redis` |
| | Primary Port | `6379` |
| Icinga 2 API | Host | `icinga2` |
| | Port | `5665` |
| | Username / Password | `icingaweb` / `icingaweb` |
| Admin User | | `icingaadmin` / `icinga` |

### 2. Configurar Director

```bash
# Habilitar si el wizard no lo hizo
docker exec docker-compose-icinga-icingaweb-1 icingacli module enable director

# Configurar recurso de BD (agregar a resources.ini si no existe)
docker exec docker-compose-icinga-icingaweb-1 sh -c 'mkdir -p /data/etc/icingaweb2/modules/director'
```

Luego entrar a http://localhost:8280/director y completar el kickstart con:

| Campo | Valor |
|-------|-------|
| Endpoint Name | `icinga2` |
| Icinga Host | `icinga2` |
| Port | `5665` |
| API User / Password | `icingaweb` / `icingaweb` |

### 3. Habilitar Reporting

```bash
docker exec docker-compose-icinga-icingaweb-1 icingacli module enable pdfexport
docker exec docker-compose-icinga-icingaweb-1 icingacli module enable reporting
```

## Servicios

| Servicio | Imagen por defecto | Puerto |
|----------|-------------------|--------|
| `mysql` | `mariadb:lts` | 3306 (interno) |
| `icingadb-redis` | `redis:7-alpine` | 6379 (interno) |
| `icinga2` | `icinga/icinga2:edge` | 5775 |
| `icingadb` | `icinga/icingadb:1.5` | — |
| `icingaweb` | `icinga/icingaweb2:2.12` | 8280 |
| `director` | `icinga/icingaweb2:2.12` | — |

Todas las versiones de imágenes son configurables en el archivo `.env`.

## Módulos habilitados

| Módulo | Descripción |
|--------|-------------|
| `icingadb` | Dashboard, hosts, servicios en tiempo real |
| `director` | Gestión de configuración visual sin tocar archivos |
| `incubator` | Librerías base para otros módulos |
| `pdfexport` | Exportación de reportes a PDF |
| `reporting` | Reportes de SLA, disponibilidad y programados |

## Personalización

Coloca tu configuración de Icinga 2 en el directorio `icinga2.conf.d/`. Los archivos se montan automáticamente en el contenedor.

## Detener y limpiar

```bash
docker compose down           # Detiene los contenedores
docker compose down --volumes # Elimina también los datos
```
