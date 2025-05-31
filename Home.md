# Gestión Citas Medicas  

## 📌 1. Historias de Usuario

| ID    | Descripción                              | Enlace                                                                 |
|-------|------------------------------------------|------------------------------------------------------------------------|
| HU001 | Registro de pacientes                    | [Ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/1) |
| HU002 | Registro de Médicos                      | [Ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/2) |
| HU003 | Inicio de sesión                         | [ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/4) |                                                                 
| HU004 | Recuperación de contraseña               | [ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/5) |                                                                          
| HU005 | Gestión del perfil del paciente          | [ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/6) |                                                                          || HU006 | Gestión del perfil del médico           | [ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/7)                                                                        
| HU007 | Cambio de contraseña                     | [ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/9)                                                                         
| HU008 | Eliminación de cuenta                    | [ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/35)                                                                          
| HU009 | Verificación de identidad                | [ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/12)                                                                         
| HU010 | Solicitar cita médica                    | [ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/14)                                                                          
| HU011 | Selección de especialidad                | [ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/15)                                                                         
| HU012 | Selección de fecha y hora                | [ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/16)                                                                         
| HU013 | Confirmación de cita                     | [ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/18)                                                                           
| HU014 | Cancelación de cita                      | [ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/20)                                                                         
| HU015 | Reagendar cita                           | [ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/22)                                                                         
| HU016 | Ver mis citas agendadas                  | [ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/24)                                                                          
| HU017 | Notificación de cita al médico           | [ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/25)                                                                          
| HU018 | Recordatorio de cita                     | [ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/26)                                                                          
| HU019 | Bloqueo de agenda del médico             | [ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/28)                                                                          
| HU020 | Registro de consulta médica              | [ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/29)                                                                          
| HU021 | Ingreso de síntomas del paciente         | [ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/30)                                                                          
| HU022 | Diagnóstico del paciente                 | [ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/31)                                                                          
| HU023 | Prescripción de medicamentos             | [ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/33)                                                                          
| HU024 | Historial clínico del paciente             | [ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/3)                                                                          
| HU025 | Historial de citas y consultas del paciente | [ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/8)                                                                          
| HU026 | Confirmación de asistencia               | [ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/23)                                                                          
| HU027 | Notificación de cancelación de cita      | [ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/27)                                                                           
| HU028 | Prescripción de medicamentos             | [ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/33)                                                                          
| HU029 | Generación de receta médica digital      | [ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/34)                                                                           
| HU030 | Código de verificación                   | [Ver issue](https://github.com/migueltovarb/ISWElectiva110202-5/issues/34) |

## 📌 2. Requisitos No Funcionales

### Seguridad
| ID      | Descripción |
|---------|-------------|
| RNF-001 | Los datos sensibles de los usuarios deben estar cifrados tanto en tránsito como en reposo |
| RNF-002 | Se deben registrar logs de acceso y modificaciones en los datos médicos |
| RNF-003 | El sistema debe bloquear una cuenta después de 5 intentos fallidos de inicio de sesión |
| RNF-004 | Debe implementarse autenticación multifactor (MFA) para médicos y administradores |
| RNF-005 | La API debe contar con protección contra ataques como inyección SQL, XSS y CSRF |

### Rendimiento
| ID      | Descripción |
|---------|-------------|
| RNF-006 | Las consultas de citas médicas deben responder en menos de 2 segundos |
| RNF-007 | El sistema debe soportar al menos 100 usuarios concurrentes sin degradación del rendimiento |
| RNF-008 | La infraestructura debe ser capaz de escalar automáticamente según la demanda |
| RNF-009 | El sistema debe manejar eficientemente grandes volúmenes de datos sin afectar el rendimiento |

### Usabilidad y Compatibilidad
| ID      | Descripción |
|---------|-------------|
| RNF-010 | La plataforma debe ser accesible desde dispositivos móviles y escritorio |
| RNF-011 | La navegación debe ser intuitiva, siguiendo principios de usabilidad como la norma ISO 9241 |
| RNF-012 | El sistema debe ser compatible con los navegadores Chrome, Firefox, Safari y Edge (últimas versiones) |

### Disponibilidad y Recuperación
| ID      | Descripción |
|---------|-------------|
| RNF-013 | El sistema debe estar disponible el 99.9% del tiempo (SLA) |
| RNF-014 | En caso de fallo, el sistema debe recuperarse en menos de 5 minutos |
| RNF-015 | Se deben realizar copias de seguridad automáticas cada 24 horas |
| RNF-016 | En caso de pérdida de datos, el sistema debe poder restaurarse en menos de 30 minutos |

### Mantenibilidad
| ID      | Descripción |
|---------|-------------|
| RNF-017 | El sistema debe permitir actualizaciones sin afectar el servicio |
| RNF-018 | Se debe garantizar compatibilidad con versiones anteriores hasta 2 años después de su lanzamiento |

## 📌 3. Objetivos de Negocio

- Optimizar la gestión de citas médicas para reducir tiempos de espera y mejorar la experiencia del paciente
- Facilitar la comunicación entre médicos y pacientes mediante recordatorios y notificaciones en tiempo real
- Asegurar el acceso seguro a la información médica, cumpliendo con normativas de privacidad y seguridad de datos
- Digitalizar y centralizar el historial clínico de los pacientes para un mejor seguimiento y continuidad del tratamiento
- Reducir ausencias en las citas médicas a través de recordatorios automatizados y confirmaciones previas
- Aumentar la disponibilidad de atención médica mediante una plataforma escalable y eficiente
- Mejorar la toma de decisiones mediante reportes y análisis de datos sobre el uso del sistema

## 📌 4. Restricciones

### Restricciones de Negocio
- **Cumplimiento legal**: La plataforma debe cumplir con normativas de protección de datos médicos
- **Política de cancelaciones**: No se pueden cancelar citas con menos de 24 horas de anticipación
- **Manejo de disponibilidad**: Médicos deben bloquear agenda con 48 horas de anticipación mínima
- **Acceso restringido**: Solo médicos y personal autorizado pueden acceder al historial clínico
- **Auditoría obligatoria**: Registro de todas las modificaciones en citas y expedientes médicos
- **Límites exportación**: Pacientes solo pueden exportar historial con autorización médica

### Restricciones Tecnológicas
- **Soporte multiplataforma**: Accesible desde navegadores web y dispositivos móviles
- **Base de datos**: PostgreSQL para manejo de historiales médicos y citas
- **Tecnologías**: 
  - Backend: Python con Django
  - Frontend: React
- **Rendimiento**: 
  - Soporte para 100+ usuarios concurrentes
  - Operaciones críticas en <2 segundos
- **Respaldo**: Copias de seguridad automáticas cada 24 horas
- **Escalabilidad**: Arquitectura preparada para integración futura
- **Almacenamiento**: Límite de 5MB por archivo adjunto en historial médico

## 📌 5. Escenarios de Calidad
## 5. Escenarios de Calidad Mejorados

### 5.1 Seguridad y Autenticación

| ID  | Historia Relacionada | Escenario | Medida de Calidad | Criterio de Éxito |
|-----|----------------------|-----------|-------------------|-------------------|
| SC-01 | HU001, HU002, HU020, HU021 | Registro seguro de usuarios | Cifrado de datos sensibles | 100% de datos personales almacenados con AES-256 |
| SC-02 | HU003 | Autenticación segura | Protección contra fuerza bruta | Bloqueo tras 5 intentos fallidos (100% efectivo) |
| SC-03 | HU004, HU005 | Recuperación de cuenta | Seguridad del proceso | Token de un solo uso con caducidad ≤15 minutos |
| SC-04 | HU007 | Cambio de contraseña | Validación de complejidad | 8+ caracteres, mayúsculas, números y símbolos |
| SC-05 | HU020 | Verificación médica | Validación de credenciales | 100% de médicos verificados con código único |

### 5.2 Rendimiento y Confiabilidad

| ID  | Historia Relacionada | Escenario | Medida de Calidad | Criterio de Éxito |
|-----|----------------------|-----------|-------------------|-------------------|
| RN-01 | HU006, HU010 | Agendamiento de citas | Tiempo de respuesta | <1.5 segundos para 100 usuarios concurrentes |
| RN-02 | HU016, HU028 | Consulta de historial | Rendimiento con grandes datasets | <2 segundos para historiales de 5+ años |
| RN-03 | HU017, HU029 | Notificaciones en tiempo real | Latencia de entrega | ≤30 segundos desde evento hasta notificación |
| RN-04 | HU012 | Disponibilidad de horarios | Actualización en tiempo real | 100% de slots mostrados actualizados |

### 5.3 Usabilidad y Experiencia

| ID  | Historia Relacionada | Escenario | Medida de Calidad | Criterio de Éxito |
|-----|----------------------|-----------|-------------------|-------------------|
| US-01 | HU010-HU015 | Flujo de agendamiento | Complejidad de pasos | ≤3 pasos para agendar cita (90% éxito primer intento) |
| US-02 | HU022, HU025 | Registro de consulta | Eficiencia para médicos | ≤5 minutos por consulta registrada |
| US-03 | HU018, HU019 | Recordatorios | Claridad de información | 100% de recordatorios con fecha, hora y especialista |
| US-04 | HU026, HU027 | Notificaciones | Accionabilidad | 100% con botones de acción directa (confirmar/cancelar) |

### 5.4 Integridad de Datos

| ID  | Historia Relacionada | Escenario | Medida de Calidad | Criterio de Éxito |
|-----|----------------------|-----------|-------------------|-------------------|
| ID-01 | HU024, HU028 | Historial clínico | Consistencia de datos | 0% de registros perdidos en 5 años |
| ID-02 | HU023, HU027 | Recetas médicas | Integridad documental | 100% de PDFs con firma digital válida |
| ID-03 | HU014, HU015 | Cancelaciones | Actualización de estado | ≤1 minuto para reflejar cambios en el sistema |

### 5.5 Disponibilidad

| ID  | Historia Relacionada | Escenario | Medida de Calidad | Criterio de Éxito |
|-----|----------------------|-----------|-------------------|-------------------|
| DIS-01 | Todas | Acceso 24/7 | Uptime del sistema | 99.95% disponibilidad mensual |
| DIS-02 | HU009, HU030 | Verificación en momentos pico | Resiliencia del sistema | ≤2 segundos delay durante peaks de 500+ usuarios |

### 5.6 Escalabilidad

| ID  | Historia Relacionada | Escenario | Medida de Calidad | Criterio de Éxito |
|-----|----------------------|-----------|-------------------|-------------------|
| ESC-01 | HU010, HU016 | Crecimiento de usuarios | Capacidad del sistema | Soporte para 10x aumento en usuarios sin degradación |
| ESC-02 | HU024, HU028 | Crecimiento de datos | Almacenamiento | ≤3 segundos de query con 1M+ registros médicos |

### 5.7 Casos Críticos Específicos

| ID  | Historia Relacionada | Escenario | Medida de Calidad | Criterio de Éxito |
|-----|----------------------|-----------|-------------------|-------------------|
| CC-01 | HU014 | Cancelación con <24h | Manejo de excepciones | 100% de notificaciones al médico en ≤5 minutos |
| CC-02 | HU018 | Recordatorios masivos | Distribución eficiente | 10,000+ notificaciones enviadas en ≤15 minutos |
| CC-03 | HU027 | Generación de recetas | Carga de documentos | PDF generado en ≤8 segundos con 10+ medicamentos |

## 📌 6. Arquitectura (Vistas 4+1)

### Vista de Contexto
[Vista de contexto](https://drive.google.com/file/d/16dSNiWdjB5zszQS4H8llWBJWnA8hR7jP/view?usp=sharing)

### Vista de Despliegue
[vista de despliegue](https://drive.google.com/file/d/1ZAATJp8oipsmJAQ2luGoXKeAxRLKgjZl/view?usp=sharing)

### Vista de Información
[vista de informacion](https://drive.google.com/file/d/1w25QOd9qiAzx4Wh7EMQUn1yTc9nEPbHk/view?usp=sharing)

### Vista de Desarrollo
[vista de desarrollo](https://drive.google.com/file/d/1Jy8cXh9rMNGZdKITuf7ddxsa4FX1Rfah/view?usp=sharing)

### Vista Funcional
[vista funcional](https://drive.google.com/file/d/1QGpYOjl4XPQTasXzLNWFnSj8wfL8T_rH/view?usp=sharing)

## 📌 7. User Story Mapping/Arbol de Utilidades 

- [User Story Mapping](https://miro.com/app/board/uXjVIYXWt0M=/?share_link_id=68635524069)
- [Árbol de Utilidades](https://acortar.link/RcPBhc)

## 📌 8. Medicion velocidad

[EXCEL VELOCIDAD](https://docs.google.com/spreadsheets/d/1sb5vMV5aZTw7aLDOf6mCVcdlbbDbuc5o/edit?usp=sharing&ouid=108559273346090897940&rtpof=true&sd=true)

## 📌 9. Videos weaklys, sprints y video FINAL 

[VIDEOS](https://drive.google.com/drive/folders/1pc-wi82P8J5yxUijhK_mM8XJmytt6vU_?usp=sharing)


