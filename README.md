# 🛡️ Wazuh-Lab

Laboratorio casero de SIEM armado con **Wazuh** para practicar detección de ataques, análisis de logs y conceptos de threat hunting (IOC, IOA, MITRE ATT&CK) de forma práctica.

## 📖 Sobre este proyecto

Este repo documenta las pruebas que vengo haciendo en un entorno virtualizado propio, simulando ataques reales contra distintos sistemas y analizando cómo los detecta Wazuh. La idea es ir sumando casos a medida que pruebo cosas nuevas, como una especie de bitácora técnica.

## 🧪 Entorno del laboratorio

| Componente    | Rol                                      | Detalle                              |
|---------------|-------------------------------------------|----------------------------------------|
| Wazuh-Server  | SIEM (indexer + manager + dashboard)       | Ubuntu Server 24.04 LTS, instalación all-in-one |
| Kali Linux    | Atacante                                   | Herramientas de pentesting (Hydra, etc.) |
| Ubuntu-SRV    | Víctima (endpoint Linux con agente Wazuh)  | Ubuntu Server 24.04 LTS                |
| Windows 10    | Víctima (endpoint Windows con agente Wazuh)| Edición Home                           |

Todo corre en VirtualBox, en modo **Bridged**, sobre una red doméstica.

## 📂 Informes

| Informe | Descripción |
|---------|-------------|
| [`Detección de Fuerza Bruta SSH — Ubuntu-SRV.md`](./Detección%20de%20Fuerza%20Bruta%20SSH%20—%20Ubuntu-SRV.md) | Ataque de fuerza bruta SSH con Hydra contra un endpoint Linux, análisis de la correlación de reglas en Wazuh |

*(se va a ir actualizando con nuevos casos a medida que avance el laboratorio)*

## 🎯 Objetivo del laboratorio

Practicar de forma hands-on:
- Interpretación de logs y alertas de Wazuh
- Identificación de IOC / IOA
- Mapeo de técnicas a MITRE ATT&CK
- Fundamentos de detección y respuesta ante incidentes

## 🛠️ Herramientas utilizadas

- Wazuh (SIEM/XDR)
- Kali Linux
- Hydra
- VirtualBox

## 👤 Autor

Pablo Núñez — Técnico de Soporte IT, estudiante de Seguridad Informática y Ciberseguridad.
