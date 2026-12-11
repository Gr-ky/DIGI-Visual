# Ejercicios UF4 - Cloud Computing

## EC4.1 ¿IaaS, PaaS o SaaS?

| Nº | Servicio | IaaS | PaaS | SaaS |
|---|---|:---:|:---:|:---:|
| 1 | Amazon EC2 | X | | |
| 2 | Google Workspace | | | X |
| 3 | Heroku | | X | |
| 4 | GitHub | | | X |
| 5 | Salesforce | | | X |
| 6 | Azure Virtual Machines | X | | |
| 7 | Microsoft 365 | | | X |
| 8 | Google App Engine | | X | |

## EC4.2 Modelos de despliegue

- Cloud pública: servicios ofrecidos por un proveedor a diferentes clientes.
- Cloud privada: infraestructura de uso exclusivo de una organización.
- Cloud híbrida: combinación de cloud pública y privada.
- Cloud comunitaria: infraestructura compartida por organizaciones con necesidades comunes.
- Multi-cloud: utilización de varios proveedores cloud.

| Escenario | Modelo |
|---|---|
| Una pyme TIC contrata Google Workspace. | Cloud pública |
| Una consultoría aloja una aplicación bancaria en AWS manteniendo los datos en la UE. | Cloud pública en una región europea |
| Varios hospitales públicos catalanes comparten una plataforma médica. | Cloud comunitaria |
| Una empresa distribuye su servicio entre AWS y Azure. | Multi-cloud |

## EC4.3 ¿Qué gestiona el cliente?

| Nivel | Qué gestiona el cliente | Qué gestiona el proveedor |
|---|---|---|
| IaaS | Sistema operativo, aplicaciones y datos. | Servidores, almacenamiento, redes y virtualización. |
| PaaS | Aplicaciones y datos. | Infraestructura, sistema operativo y entorno de ejecución. |
| SaaS | Sus datos, usuarios y configuración de la aplicación. | Aplicación, plataforma e infraestructura. |

## EC4.4 Funciones principales de la cloud

| Función | Ejemplo |
|---|---|
| Procesamiento de datos | AWS Lambda |
| Intercambio de información | CloudFront CDN |
| Ejecución de aplicaciones | Azure App Service |
| Almacenamiento | Amazon S3 |

## EC4.5 ¿Edge o cloud?

| Escenario | Edge | Cloud | Justificación |
|---|:---:|:---:|---|
| Un coche autónomo detecta un peligro y debe frenar. | X | | Necesita reaccionar inmediatamente. |
| Una web recomienda productos según el historial del cliente. | | X | Permite analizar los datos de los clientes de forma centralizada. |
| Gafas AR que reconocen objetos en menos de 50 ms. | X | | Necesitan una respuesta con muy poca latencia. |
| Entrenamiento mensual de un modelo de IA. | | X | Requiere capacidad de procesamiento y almacenamiento. |
| Sensor de fábrica que filtra lecturas y solo envía alarmas. | X | | Reduce los datos enviados a la nube. |
| Dispositivo médico que debe funcionar aunque falle la red. | X | | Debe funcionar localmente sin depender de Internet. |

## EC4.6 Cloud vs. edge vs. fog vs. mist

| Actividad | Nivel | Justificación |
|---|---|---|
| Control de un brazo robótico en tiempo real. | Edge | Necesita una respuesta inmediata cerca de la máquina. |
| Agregación de datos de 50 sensores de una nave. | Fog | Una pasarela local reúne los datos de varios sensores. |
| Cálculo mensual de KPIs de producción. | Cloud | Permite analizar grandes cantidades de datos de forma centralizada. |
| Filtrado de temperatura dentro del propio sensor. | Mist | El procesamiento se realiza directamente en el sensor. |
| Entrenamiento de un modelo de IA con un año de datos. | Cloud | Requiere gran capacidad de cálculo y almacenamiento. |
| Pasarela dentro de un clúster de dispositivos IoT. | Fog | Actúa como intermediaria entre los dispositivos y la nube. |

## EC4.7 Ventajas de la cloud en sistemas conectados

La empresa IoT Broker SL puede obtener las siguientes ventajas al migrar a una cloud pública:

1. Escalabilidad: puede aumentar los recursos cuando crece el número de sensores.
2. Elasticidad: puede adaptar automáticamente los recursos cuando se producen picos repentinos de datos.
3. Reducción de costes: paga según los recursos utilizados sin comprar tantos servidores propios.
4. Disponibilidad: puede utilizar servicios redundantes para reducir las interrupciones.
5. Gestión centralizada: permite recibir, almacenar y analizar los datos de los sensores distribuidos por Europa desde una misma plataforma.

## EC4.8 Arquitectura híbrida para una consultora IT

### 1. Dónde va cada componente

- Edge: situado cerca de las máquinas industriales para procesar datos urgentes y reaccionar rápidamente.
- Fog: situado en las instalaciones del cliente para reunir y filtrar los datos de diferentes dispositivos.
- Cloud privada: almacena y procesa información confidencial de los clientes que necesitan infraestructura exclusiva. Se ubica en la UE cuando sea obligatorio.
- Cloud pública: permite almacenar datos, realizar análisis y ofrecer servicios de monitorización remota. Se utilizan regiones europeas cuando el cliente lo requiere.

### 2. Diagrama de la arquitectura

```mermaid
flowchart TD
    A[Sensores y maquinas industriales] --> B[Edge: procesamiento inmediato]
    B --> C[Fog: filtrado y agrupacion]
    C --> D[Cloud privada]
    C --> E[Cloud publica]
    D --> F[Plataforma de monitorizacion]
    E --> F
```

### 3. Qué datos viajan entre capas

Los sensores envían datos al edge, donde se procesan las situaciones urgentes. Después, el fog reúne y filtra la información. Los datos confidenciales se envían a la cloud privada y los datos autorizados pueden enviarse a la cloud pública para su almacenamiento y análisis.

### 4. Ventajas de la combinación

- Menor latencia en las operaciones industriales.
- Reducción del tráfico de red.
- Mayor control sobre los datos confidenciales.
- Capacidad de aumentar los recursos según las necesidades.
- Adaptación a los requisitos de cada cliente.

### 5. Riesgo principal y solución

El principal riesgo es que se produzca un acceso no autorizado a los datos durante la comunicación entre las diferentes capas.

Para reducir este riesgo se utilizará cifrado de datos, conexiones seguras, controles de acceso y actualizaciones de seguridad.
