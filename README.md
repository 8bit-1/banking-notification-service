# 📨 Banking Notification Service

Microservicio de notificaciones del sistema bancario. Escucha eventos publicados por otros servicios a través de **RabbitMQ** y notifica a los usuarios sobre movimientos y actividad en sus cuentas.

## 📌 Responsabilidades

```
✅ Escuchar eventos de transacciones completadas
✅ Escuchar eventos de creación de cuentas
✅ Enviar notificaciones a los usuarios
✅ Registrar historial de notificaciones enviadas
```

## 🛠️ Stack tecnológico

| Tecnología | Versión | Uso |
|---|---|---|
| Java | 21 (LTS) | Lenguaje principal |
| Spring Boot | 3.x | Framework base |
| Spring AMQP | 3.x | Consumo de eventos de RabbitMQ |
| Spring Data JPA | 3.x | Registro de notificaciones |
| PostgreSQL | 15 | Base de datos del servicio |
| Maven | 3.x | Gestión de dependencias |

## ▶️ Puerto

| Entorno | Puerto |
|---|---|
| Local | 8084 |

> ⚠️ Asegúrate de que la infraestructura esté corriendo antes de levantar este servicio. Ver [banking-infrastructure](https://github.com/TU_USUARIO/banking-infrastructure).

## 🚀 Correr el servicio

```bash
# Clonar el repositorio
git clone https://github.com/TU_USUARIO/banking-notification-service
cd banking-notification-service

# Compilar
mvn clean install

# Correr
mvn spring-boot:run
```

## 📁 Estructura del proyecto

```
banking-notification-service/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/banking/notificationservice/
│       │       ├── consumer/       ← Listeners de RabbitMQ
│       │       ├── service/
│       │       ├── repository/
│       │       ├── model/
│       │       └── NotificationServiceApplication.java
│       └── resources/
│           └── application.yml
└── pom.xml
```

## 🔗 Endpoints principales

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/notifications/user/{userId}` | Historial de notificaciones |
| PUT | `/api/notifications/{id}/read` | Marcar como leída |

## 📥 Eventos consumidos (RabbitMQ)

| Evento | Origen | Acción |
|---|---|---|
| `transaction.completed` | transaction-service | Notifica el movimiento al usuario |
| `transaction.failed` | transaction-service | Notifica el fallo al usuario |
| `account.created` | account-service | Notifica la apertura de cuenta |
| `user.created` | user-service | Envía bienvenida al nuevo usuario |

## 🔁 Comunicación con otros servicios

Este servicio es **completamente reactivo**. No llama a otros servicios directamente, solo escucha eventos de RabbitMQ y actúa sobre ellos.

```
transaction-service ──▶ RabbitMQ ──▶ notification-service ✅
account-service     ──▶ RabbitMQ ──▶ notification-service ✅
user-service        ──▶ RabbitMQ ──▶ notification-service ✅
```

## 🗂️ Repositorios relacionados

- [banking-infrastructure](https://github.com/TU_USUARIO/banking-infrastructure)
- [banking-config-server](https://github.com/TU_USUARIO/banking-config-server)
- [banking-gateway](https://github.com/TU_USUARIO/banking-gateway)
- [banking-user-service](https://github.com/TU_USUARIO/banking-user-service)
- [banking-account-service](https://github.com/TU_USUARIO/banking-account-service)
- [banking-transaction-service](https://github.com/TU_USUARIO/banking-transaction-service)
