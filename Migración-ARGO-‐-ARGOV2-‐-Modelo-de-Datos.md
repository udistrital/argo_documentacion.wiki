# contrato_general

| Elemento Tabla                     | Elemento Colección            | Notas                                                                              |
|------------------------------------|-------------------------------|------------------------------------------------------------------------------------|
| numero_contrato                    | consecutivo_elaboracion       |                                                                                    |
| vigencia                           | vigencia                      |                                                                                    |
| objeto_contrato                    | objeto_contrato               |                                                                                    |
| plazo_ejecucion                    | plazo_ejecucion               |                                                                                    |
| forma_pago                         | modo_pago                     |                                                                                    |
| ordenador_gasto                    | **relación con colección**    | Existe una colección donde se debe asociar la información del ordenador del gasto. |
| **clausula_registro_presupuestal** |                               | No contemplado actualmente.                                                        |
| sede_solicitante                   | sede_solicitante_id           | Se debe asociar con la tabla parámetros.                                           |
| dependencia_solicitante            | dependencia_solicitante_id    | Se debe asociar con la tabla parámetros.                                           |
| contratista                        | **relación con colección**    | Existe una colección donde se debe asociar la información del contratista.         |
| unidad_ejecucion                   | unidad_ejecucion_id           | Se debe asociar con la tabla parámetros.                                           |
| valor_contrato                     | valor_pesos                   |                                                                                    |
| justificacion                      | justificacion                 |                                                                                    |
| **descripcion_forma_pago**         |                               | No contemplado actualmente.                                                        |
| condiciones                        | condiciones                   |                                                                                    |
| unidad ejecutora                   | unidad_ejecucion_id           | Se debe asociar con la tabla parámetros.                                           |
| fecha_registro                     | fecha_creacion                |                                                                                    |
| tipologia_contrato                 | tipologia_especifica_id       | Se debe asociar con la tabla parámetros.                                           |
| tipo_compromiso                    | tipo_compromiso_id            | Se debe asociar con la tabla parámetros.                                           |
| modalidad_seleccion                | modalidad_seleccion_id        | Se debe asociar con la tabla parámetros.                                           |