# contrato_general

| Elemento Tabla                     | Elemento Colección         | Notas                                                                              |
|------------------------------------|----------------------------|------------------------------------------------------------------------------------|
| numero_contrato                    | consecutivo_elaboracion    |                                                                                    |
| vigencia                           | vigencia                   |                                                                                    |
| objeto_contrato                    | objeto_contrato            |                                                                                    |
| plazo_ejecucion                    | plazo_ejecucion            |                                                                                    |
| forma_pago                         | modo_pago                  |                                                                                    |
| ordenador_gasto                    | **relación con colección** | Existe una colección donde se debe asociar la información del ordenador del gasto. |
| **clausula_registro_presupuestal** |                            | No contemplado actualmente.                                                        |
| sede_solicitante                   | sede_solicitante_id        | Se debe asociar con la tabla parámetros.                                           |
| dependencia_solicitante            | dependencia_solicitante_id | Se debe asociar con la tabla parámetros.                                           |
| contratista                        | **relación con colección** | Existe una colección donde se debe asociar la información del contratista.         |
| unidad_ejecucion                   | unidad_ejecucion_id        | Se debe asociar con la tabla parámetros.                                           |
| valor_contrato                     | valor_pesos                |                                                                                    |
| justificacion                      | justificacion              |                                                                                    |
| **descripcion_forma_pago**         |                            | No contemplado actualmente.                                                        |
| condiciones                        | condiciones                |                                                                                    |
| unidad ejecutora                   | unidad_ejecucion_id        | Se debe asociar con la tabla parámetros.                                           |
| fecha_registro                     | fecha_creacion             |                                                                                    |
| tipologia_contrato                 | tipologia_especifica_id    | Se debe asociar con la tabla parámetros.                                           |
| tipo_compromiso                    | tipo_compromiso_id         | Se debe asociar con la tabla parámetros.                                           |
| modalidad_seleccion                | modalidad_seleccion_id     | Se debe asociar con la tabla parámetros.                                           |
| procedimiento                      | procedimiento_id           | Se debe asociar con la tabla parámetros.                                           |
| regimen contratacion               | regimen_contratacion_id    | Se debe asociar con la tabla parámetros.                                           |
| tipo_gasto                         | tipo_gasto_id              | Se debe asociar con la tabla parámetros.                                           |
| tema_gasto_inversion               | tema_gasto_inversion_id    | Se debe asociar con la tabla parámetros.                                           |
| origen_presupueso                  | origen_presupuesto_id      | Se debe asociar con la tabla parámetros.                                           |
| origen recursos                    | origen_recursos_id         | Se debe asociar con la tabla parámetros.                                           |
| tipo_moneda                        | tipo_moneda_id             | Se debe asociar con la tabla parámetros.                                           |
| valor_contrato_me                  | valor_contrato_me          |                                                                                    |
| valor_tasa_cambio                  | valor_tasa_cambio          |                                                                                    |
| tipo_control                       | **en otra colección**      | Hace parte de la colección **supervisor_contrato.**                                |
| observaciones                      | observaciones              |                                                                                    |
| supervisor                         | **relación con colección** | Existe una colección donde se debe asociar la información del supervisor.          |
| clase_contratista                  | clase_contratista_id       | Se debe asociar con la tabla parámetros. Revisar.                                  |
| convenio                           | **relación con colección** | Existe una colección donde se debe asociar la información del convenio.            |
| numero_constancia                  | numero_constancia          |                                                                                    |
| estado                             | **relación con colección** | Existe una colección donde se debe asociar la información del estado.              |
| tipo_contrato                      | tipo_contrato_id           | Se debe asociar con la tabla parámetros.                                           |
| lugar_ejecucion                    | **relación con colección** | Existe una colección donde se debe asociar la información del lugar de ejecución.  |
| especificaciones_tecnicas          | especificaciones_tecnicas  |                                                                                    |
| **clausulas_contractuales**        |                            | No contemplado actualmente.                                                        |
| actividades                        | actividades                |                                                                                    |
| usuario                            | **relación con colección** | Existe una colección donde se debe asociar la información del usuario.             |