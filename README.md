# Icinga Docker Compose

Docker Compose stack para desplegar un entorno completo de monitoreo con:

- **Icinga 2** — motor de monitoreo
- **Icinga DB** — persistencia de datos de monitoreo
- **Icinga Web 2** — interfaz web
- **Icinga DB Web** — módulo web para Icinga DB
- **Icinga Director** — gestión de configuración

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

## Personalización

Coloca tu configuración de Icinga 2 en el directorio `icinga2.conf.d/`. Los archivos se montan automáticamente en el contenedor.

## Detener y limpiar

```bash
docker compose down           # Detiene los contenedores
docker compose down --volumes # Elimina también los datos
```
