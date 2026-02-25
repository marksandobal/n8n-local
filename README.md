# n8n-local
Instancia local de **n8n** (plataforma de automatización de workflow) desplegada mediante Docker Compose.

## Descripción

Este proyecto configura un servidor n8n en tu máquina local con autenticación, variables de entorno personalizadas y nodos extendidos para automatizar procesos e integraciones.

## Requisitos

- Docker
- Docker Compose
- Al menos 2GB de RAM libre
- Puerto 5678 disponible

## Estructura del Proyecto

```
.
├── docker-compose.yml       # Configuración del contenedor n8n
├── README.md               # Este archivo
├── .gitignore              # Archivos ignorados por git
└── n8n_data/               # Datos persistentes de n8n
    ├── config              # Configuración de n8n
    ├── database.sqlite     # Base de datos SQLite
    ├── binaryData/         # Datos binarios de workflows
    ├── git/                # Repositorio git integrado
    ├── nodes/              # Nodos personalizados
    │   └── package.json    # Dependencias de nodos
    └── ssh/                # Claves SSH
```

## Instalación y Configuración

### 1. Clonar el repositorio

```bash
git clone [tu-repo]
cd n8n
```

### 2. Crear archivo `.env`

Copia las siguientes variables de entorno en un archivo `.env` en la raíz del proyecto:

```env
# Autenticación básica
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=tu_contraseña_segura

# Configuración de host
N8N_HOST=localhost
N8N_PORT=5678
N8N_PUBLIC_URL=http://localhost:5678

# Configuración de protocolo
N8N_PROTOCOL=http

# Seguridad SSL
N8N_STRICT_SSL=false

# Paquetes comunitarios
N8N_COMMUNITY_PACKAGES_ENABLED=true

# CORS
N8N_CORS_ALLOWED_ORIGINS=["http://localhost"]

# Límites
N8N_PAYLOAD_SIZE_MAX=16

# Proxy
N8N_TRUST_PROXY=true

# Permisos
N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=false
```

### 3. Crear la red Docker (si no existe)

```bash
docker network create infra_net
```

### 4. Levantar los servicios

```bash
docker-compose up -d
```

## Acceso a n8n

Una vez iniciado, accede a n8n en:

- **URL**: http://localhost:5678
- **Usuario**: El configurado en `N8N_BASIC_AUTH_USER`
- **Contraseña**: La configurada en `N8N_BASIC_AUTH_PASSWORD`

## Nodos Personalizados Instalados

- **@tavily/n8n-nodes-tavily** (v0.5.1) - Integración con Tavily AI Search

Estos nodos se instalan automáticamente desde el `package.json` ubicado en `n8n_data/nodes/`.

## Comandos Útiles

```bash
# Ver logs en tiempo real
docker-compose logs -f n8n

# Detener los servicios
docker-compose down

# Reiniciar n8n
docker-compose restart n8n

# Ver estado de los contenedores
docker-compose ps
```

## Variables de Entorno Importantes

| Variable | Descripción | Valor Default |
|----------|-------------|---------------|
| `N8N_BASIC_AUTH_ACTIVE` | Activar autenticación básica | `true` |
| `N8N_PUBLIC_URL` | URL pública del servidor | Requerido |
| `N8N_COMMUNITY_PACKAGES_ENABLED` | Permitir paquetes de comunidad | `false` |
| `N8N_STRICT_SSL` | Verificación estricta de SSL | `true` |
| `N8N_PAYLOAD_SIZE_MAX` | Tamaño máximo de payload (MB) | `16` |

## Datos Persistentes

Los datos de n8n se almacenan en la carpeta `n8n_data/` que está mapeada al volumen del contenedor. Esto incluye:

- Workflows creados
- Base de datos SQLite
- Configuraciones
- Nodos personalizados

## Cloudflare Tunnel (Opcional)

El archivo `docker-compose.yml` contiene una configuración comentada para **Cloudflare Tunnel** que permite exponer n8n a internet de forma segura. Para habilitarlo:

1. Descomenta la sección `cloudflared`
2. Configura las variables de entorno: `TUNNEL_TOKEN`, `TUNNEL_NAME`, `TUNNEL_CONFIG`
3. Reinicia los servicios

## Solución de Problemas

### Puerto 5678 ya está en uso

```bash
# Cambiar el puerto en docker-compose.yml
# De: - "5678:5678"
# A:  - "8080:5678"
```

### Problemas de permisos en volúmenes

```bash
# Ajustar permisos de la carpeta n8n_data
docker-compose exec n8n chown -R node:node /home/node/.n8n
```

### Limpiar datos y reiniciar

```bash
docker-compose down
rm -rf n8n_data
docker-compose up -d
```

## Recursos Útiles

- [Documentación oficial de n8n](https://docs.n8n.io/)
- [n8n Community](https://community.n8n.io/)
- [n8n Nodes Library](https://n8n.io/nodes)
- [Tavily AI Integration](https://tavily.com/)

## Licencia

[Especificar tu licencia]

## Notas

- La zona horaria está configurada a `America/Mexico_City`. Cambiar según tus necesidades.
- Se recomienda usar contraseñas fuertes para la autenticación básica.
- Los datos se persisten en `n8n_data/`, realizar backup regularmente.