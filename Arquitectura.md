# Base de Datos

ARGO V2 contará con diferentes DB asociadas a uno o varios microservicios. 

La DB principal bajo un esquema de Base de Datos de Documentos, en MongoDB. 

## MS Gestion Contratación

![image](https://github.com/udistrital/argo_documentacion/assets/163943201/9dfe0501-8e41-4c85-9c6c-ae962e81dae4)

## Poliza MS 

![Image](https://github.com/udistrital/argo_documentacion/assets/163943201/5dfcb4d8-f502-4dc7-9522-1541708e7c39)

## Supervisor MS

![Image](https://github.com/udistrital/argo_documentacion/assets/163943201/2d87c464-41ea-4ca9-945d-6be6e785c36a)

## Auditoria ARGO MS

![Image](https://github.com/udistrital/argo_documentacion/assets/163943201/e4506936-907e-4af2-afed-c1d0e1ce5f67)

## Parametros ARGO MS

![Image](https://github.com/udistrital/argo_documentacion/assets/163943201/f7cc1054-a4e4-4e77-baaa-18ceb49d48c8)

## CDP MS

![Image](https://github.com/udistrital/argo_documentacion/assets/163943201/70346737-d9d6-4724-b20d-bd02c6f9338f)

## Acta Inicio MS

![Image](https://github.com/udistrital/argo_documentacion/assets/163943201/741722b3-a415-4393-bfeb-7fa9038eb4eb)

## Contratista MS

![Image](https://github.com/udistrital/argo_documentacion/assets/163943201/9f0727f3-c2a5-4bb6-8b92-45f45e1fb103)

## Ordenador MS

![Image](https://github.com/udistrital/argo_documentacion/assets/163943201/492f93c5-a9a3-4e13-9179-c0c0d7d8536e)



# MicroServicios

```mermaid
graph TD;
    subgraph Gestion_Contratos
        A[NestJS MS - 'gestion_contratos_crud'] --> B[MongoDB - 'gestion_contratos']
    end
```