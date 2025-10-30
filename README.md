# BarberShop - Sistema de Gestión de Barbería

Aplicación full-stack para gestionar citas, barberos y servicios de una barbería.

## 🚀 Inicio Rápido

### Requisitos
- Docker Desktop instalado
- Credenciales de Neon (Base de datos PostgreSQL)
- Credenciales de Cloudinary (Almacenamiento de imágenes)

### Pasos de Instalación

1. **Clonar el repositorio**
```bash
git clone https://github.com/Developer545/Barberia_Docker.git
cd Barberia_Docker
```

2. **Configurar variables de entorno**
```bash
cp .env.example .env
```
Edita el archivo `.env` con las credenciales que tu compañero de equipo te proporcione (Neon y Cloudinary)

3. **Iniciar la aplicación**
```bash
docker-compose up --build
```

4. **Acceder a la aplicación**
- Frontend: http://localhost o http://localhost:80
- Backend API: http://localhost:8080/api
- Login: admin@barbershop.com / admin@123

## 📚 Stack Tecnológico

- **Backend:** Java 17 + Spring Boot 3.2 + PostgreSQL
- **Frontend:** Angular 18 + Tailwind CSS
- **Base de datos:** PostgreSQL (Neon)
- **Imágenes:** Cloudinary
- **Despliegue:** Docker + Docker Compose

## 🔐 Autenticación

El sistema incluye autenticación JWT con:
- Tokens de acceso (15 minutos)
- Refresh tokens (7 días)
- Diferentes roles: Admin, Barber, Client

## 📁 Estructura

```
Barberia_Docker/
├── backend/              # API REST (Spring Boot)
├── frontend/             # Aplicación Web (Angular)
├── docker-compose.yml    # Configuración de servicios
├── .env.example          # Template de variables de entorno
└── README.md             # Este archivo
```

## 🐳 Comandos Útiles

```bash
# Iniciar en background
docker-compose up -d

# Ver logs en tiempo real
docker-compose logs -f

# Detener la aplicación
docker-compose down

# Limpiar todo (incluyendo volúmenes)
docker-compose down -v
```

## ⚠️ Notas Importantes

- **No modifiques el archivo `.env`** en el repositorio. Usa el que generes a partir de `.env.example`
- Las credenciales de **Neon y Cloudinary** te las proporcionará tu compañero de equipo
- Asegúrate de que Docker esté corriendo antes de ejecutar `docker-compose up`
