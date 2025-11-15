# Banco de Agricultura - Sistema Bancario

Sistema bancario completo con backend en Spring Boot y frontend en Angular.

## Estructura del Proyecto

```
.
├── BancoAgriculturaProyectoBackend/    # Backend Spring Boot
│   ├── src/
│   │   └── main/
│   │       ├── java/                   # Código fuente Java
│   │       └── resources/              # Configuraciones y recursos
│   └── pom.xml                         # Dependencias Maven
│
└── BancoAgriculturaProyectoFrontend/   # Frontend Angular
    ├── src/
    │   └── app/                        # Código fuente Angular
    └── package.json                    # Dependencias Node.js
```

## Tecnologías

### Backend
- Java 17+
- Spring Boot
- Spring Data JPA
- MySQL
- Maven

### Frontend
- Angular
- TypeScript
- RxJS

## Configuración

### Backend
1. Configurar la base de datos MySQL en `application.properties`
2. Ejecutar `mvn spring-boot:run`

### Frontend
1. Instalar dependencias: `npm install`
2. Ejecutar servidor de desarrollo: `ng serve`

## Roles del Sistema

- **Cliente**: Gestiona sus cuentas y movimientos
- **Cajero**: Registra clientes, dependientes y transacciones
- **Dependiente**: Realiza transacciones con comisión
- **Gerente de Sucursal**: Gestiona personal y aprueba préstamos
- **Gerente General**: Gestiona sucursales y acciones de personal

## Base de Datos

Ver `BancoAgriculturaProyectoBackend/src/main/resources/data.sql` para datos de prueba.

