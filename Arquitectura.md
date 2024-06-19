# Base de Datos

ARGO V2 contará con diferentes DB asociadas a uno o varios microservicios. 

La DB principal bajo un esquema de Base de Datos de Documentos, en MongoDB. 

# MicroServicios

```mermaid
graph TD;
    subgraph Gestion_Contratos
        A[NestJS MS - 'gestion_contratos_crud'] --> B[MongoDB - 'gestion_contratos']
    end
```