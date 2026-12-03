<h1 align="center">Portal PJI</h1>

Aplicación web full-stack para una plataforma de suscripción de pólizas, que gestiona la incorporación de clientes, la verificación de identidad y el procesamiento de pagos. Está desarrollada con Angular y un backend de Node.js que utiliza Express.js y TypeScript, con TypeORM y MySQL, contenedorizada con Docker y desplegada en AWS EC2.


<p align="center">
  <img src="https://img.shields.io/badge/Frontend-Angular-dd0031?logo=angular&logoColor=white" alt="Frontend Angular" />
  <img src="https://img.shields.io/badge/Backend-Node.js-339933?logo=nodedotjs&logoColor=white" alt="Backend Node.js" />
  <img src="https://img.shields.io/badge/Framework-Express.js-000000?logo=express&logoColor=white" alt="Framework Express.js" />
  <img src="https://img.shields.io/badge/Lenguaje-TypeScript-3178c6?logo=typescript&logoColor=white" alt="Lenguaje TypeScript" />
  <img src="https://img.shields.io/badge/ORM-TypeORM-ea4b71" alt="ORM TypeORM" />
  <img src="https://img.shields.io/badge/Base%20de%20datos-MySQL-4479a1?logo=mysql&logoColor=white" alt="Base de datos MySQL" />
  <img src="https://img.shields.io/badge/Contenedores-Docker-2496ed?logo=docker&logoColor=white" alt="Contenedores Docker" />
  <img src="https://img.shields.io/badge/Cloud-AWS%20EC2-ff9900?logo=amazonaws&logoColor=white" alt="Cloud AWS EC2" />
</p>

## Descripción general

Portal PJI es una plataforma diseñada para gestionar el registro de clientes, la verificación de identidad y el procesamiento de pagos para servicios relacionados con seguros. Proporciona un flujo de trabajo estructurado desde la incorporación hasta la validación del pago.

## Tecnologías utilizadas

**Frontend**
- Angular

**Backend**
- Node.js
- Express.js
- TypeScript

**Base de datos**
- MySQL
- TypeORM

**DevOps**
- Docker
- AWS EC2

## Arquitectura

La aplicación sigue una arquitectura por capas:
- Frontend (Angular) para la interacción con el usuario
- Backend (Node.js + Express.js) para la API y la lógica de negocio
- Base de datos (MySQL) para el almacenamiento persistente
- Docker para la contenedorización
- AWS EC2 para el despliegue

## Estructura del proyecto

El proyecto está organizado en módulos separados:

**Frontend** → [Ver documentación](./frontend) <br>
Gestiona la interacción con el usuario, incluidos la incorporación, la selección de planes y los procesos de pago.  

**Backend** → [Ver documentación](./backend) <br>
Proporciona API REST, lógica de negocio e integraciones para la verificación y los pagos.  

**Base de datos** → [Ver documentación](./database) <br>
Gestiona los datos persistentes mediante un esquema relacional diseñado para la escalabilidad.  

## Características

- Registro y gestión de clientes
- Flujo de trabajo de verificación de identidad
- Procesamiento y seguimiento de pagos
- Gestión de sesiones
- Integración de API REST

## Para comenzar

**Ejecutar con Docker**
```bash
docker-compose up --build
```

### Desarrollo local

**Backend**
```Bash
cd backend
npm install
npm run dev
```

**Frontend**
```Bash
cd frontend
npm install
ng serve
```

## Despliegue

La aplicación está contenedorizada con Docker y desplegada en AWS EC2.

## Autor

Byron Jorge Ortega Cuenca