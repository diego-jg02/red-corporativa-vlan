# Red corporativa con VLAN en Cisco Packet Tracer

Diseño, configuración y pruebas de la red de una empresa ficticia con cuatro departamentos y 20 computadoras. Cada departamento tiene su propia VLAN y un equipo desconocido no puede conectarse. Proyecto final de Redes de Computadoras, Universidad Tecnológica de Panamá, 2026.

![Topología en Cisco Packet Tracer](docs/topologia.png)

## Mi parte

Configuré los cinco switches: las cuatro VLAN, los puertos de acceso de cada departamento y los cinco enlaces troncales hacia el switch principal y el router. Comprobé el resultado con `show vlan brief` y `show interfaces trunk`.

## Diseño

Equipos: un router Cisco 2911 y cinco switches Cisco 2960. Las subredes salen de 10.10.10.0/24 con VLSM, para dar a cada departamento solo las direcciones que necesita.

| VLAN | Departamento | Computadoras | Subred | Puerta de enlace |
| --- | --- | --- | --- | --- |
| 10 | Administración | 8 | 10.10.10.0/28 | 10.10.10.1 |
| 20 | Contabilidad | 6 | 10.10.10.16/28 | 10.10.10.17 |
| 30 | Recursos Humanos | 4 | 10.10.10.32/29 | 10.10.10.33 |
| 40 | Informática | 2 | 10.10.10.40/29 | 10.10.10.41 |

Las VLAN se comunican con Router-on-a-Stick: un solo cable entre el router y el switch principal lleva el tráfico de las cuatro.

![Recorrido de un paquete entre dos VLAN](docs/router-on-a-stick.png)

## Pruebas

| Prueba | Resultado |
| --- | --- |
| Ping entre la VLAN 10 y la VLAN 40 | Cuatro respuestas, 0 % de pérdida |
| Equipo desconocido en un puerto protegido | El switch lo detecta y apaga el puerto |
| Equipo desconocido en un puerto sin uso | Sin conexión, 100 % de pérdida |
| Regreso del equipo autorizado | Recupera la conexión al rehabilitar el puerto |

## Archivos

- [`red-corporativa-grupo4.pkt`](red-corporativa-grupo4.pkt): la red completa. Descárgala y ábrela con Cisco Packet Tracer.
- [`configuraciones/`](configuraciones): comandos de cada switch y del router, transcritos del informe.
- Informe completo con las capturas de cada paso: [parte 1](docs/informe-final-parte1.pdf) y [parte 2](docs/informe-final-parte2.pdf).

## Equipo

| Integrante | Aporte |
| --- | --- |
| Diego González | Switches, VLAN y enlaces troncales |
| Marjory Rodríguez | Investigación de Router-on-a-Stick |
| Carlos Abadía | Seguridad de puertos |
| Leonardo Castro y Alcibiades Reyes | Integrantes del grupo |
