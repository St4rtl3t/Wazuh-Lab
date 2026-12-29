# Detección de Fuerza Bruta SSH — Ubuntu-SRV 

## 📋 Resumen Ejecutivo 📋
Como parte de un laboratorio casero de SIEM, se realizó un ataque de fuerza bruta contra el servicio SSH de una VM Ubuntu Server ("Ubuntu-SRV"), utilizando Hydra desde Kali Linux. El objetivo fue validar que Wazuh detecta y correlaciona correctamente este tipo de ataque, identificando el salto desde eventos de autenticación fallida individuales hasta una alerta de fuerza bruta real.

## 🧪 Entorno de Laboratorio 🧪

| Componente       | Detalle                                      |
|------------------|-----------------------------------------------|
| Atacante         | Kali Linux (IP: 192.168.1.11/24)              |
| Víctima          | Ubuntu-SRV — Ubuntu Server, usuario `ubuntusrv` (IP: 192.168.1.15), con agente de Wazuh instalado |
| SIEM             | Wazuh-Server, instalación all-in-one (IP: 192.168.1.7) |
| Red              | Bridged, LAN doméstica                        |
| Herramienta      | Hydra v9.7                                    |

## 🎯 Objetivo 🎯 
Validar que Wazuh detecta y correlaciona correctamente eventos de fuerza bruta contra el servicio SSH de un host Linux, identificando el patrón completo: desde el evento de autenticación fallida individual hasta la regla de correlación que lo clasifica como ataque de fuerza bruta.

## ⚙️ Preparación ⚙️
- El Ubuntu-SRV cuenta con el **agente de Wazuh** instalado y reportando al Wazuh-Server, por lo que los eventos de sshd se analizan en tiempo real desde el manager.
- Reglas utilizadas: ruleset default de Wazuh para sshd (no se modificaron decoders ni reglas propias para esta prueba).
- Wordlist: primeras 20 contraseñas de `rockyou.txt` (contraseñas comunes como 123456, password, iloveyou, etc.), generada con:
  ```bash
  sudo head -n 20 /usr/share/wordlists/rockyou.txt > wordlistTest.txt
  ```

## 💥 Ejecución del Ataque 💥

**Secuencia de comandos en Kali:**

```bash
# Verificación de conectividad con el objetivo
ping 192.168.1.15

# Generación de wordlist de prueba (primeras 20 contraseñas de rockyou)
sudo head -n 20 /usr/share/wordlists/rockyou.txt > wordlistTest.txt

# Ataque de fuerza bruta SSH con Hydra
hydra -l ubuntusrv -P wordlistTest.txt -t 4 -V ssh://192.168.1.15
```

- `-l ubuntusrv` → usuario único objetivo
- `-P wordlistTest.txt` → wordlist de 20 contraseñas comunes
- `-t 4` → 4 hilos en paralelo (reducido del default de 16)
- `-V` → modo verbose, muestra cada intento en consola

**Resultado:** las 20 contraseñas fueron probadas sin éxito:

Resultado esperado, ya que la wordlist era una muestra chica de contraseñas comunes y no la contraseña real del usuario. El foco de la prueba era generar tráfico de ataque real, no comprometer la cuenta.

![Ataque con Hydra desde Kali](./Assets/Pasted%20image%2020261228203138.png)

-------------------------------------------------------------
## 🔍 Análisis en Wazuh
Durante el ataque, Wazuh registró dos tipos de eventos sobre Ubuntu-SRV:

| Regla | Nivel | Descripción |
|-------|-------|-------------|
| 5760  | 5     | `sshd: authentication failed` — un evento por cada intento fallido individual |
| 5763  | 10    | `sshd: brute force trying to get access to the system. Authentication failed` — regla de correlación que agrupa múltiples fallos en poco tiempo |

**Interpretación:** cada contraseña probada por Hydra generó un evento base (regla 5760, nivel 5). Cuando Wazuh detectó varios de estos eventos en una ventana corta de tiempo contra el mismo origen, escaló la clasificación a la regla 5763 (nivel 10), identificándolo como intento de fuerza bruta real y no solo fallos aislados.

![Alertas en el dashboard de Wazuh](./Assets/Pasted%20image%2020261228204443.png)

## 🧠 Conceptos Aplicados
- **MITRE ATT&CK:** T1110 - Brute Force, sub-técnica T1110.001 - Password Guessing
- **IOA (Indicator of Attack):** múltiples intentos de autenticación fallidos contra el mismo servicio en corto intervalo de tiempo, desde un mismo origen
- **IOC (Indicator of Compromise):** no hubo compromiso (0 contraseñas válidas encontradas), por lo que el caso quedó en nivel de intento detectado, no de incidente confirmado

## ✅ Conclusiones
Esta prueba me sirvió para entender mejor cómo trabaja Wazuh "por dentro" cuando detecta un ataque. Al principio pensé que iba a ver solo una alerta por cada contraseña fallida, pero lo interesante fue ver que además de eso (regla 5760, nivel 5), Wazuh junta esos eventos y los reclasifica como un ataque de fuerza bruta en sí (regla 5763, nivel 10). Ahí entendí la diferencia entre loguear algo y realmente *detectarlo*: no es lo mismo ver 20 líneas sueltas de "falló el login" que una sola alerta que te dice "che, esto es un ataque".

Como la contraseña no estaba en mi wordlist de prueba, el ataque no llegó a ningún lado (que era lo esperado), pero me quedó claro que el punto fuerte acá no es si Hydra logra entrar o no, sino si el sistema que estás monitoreando se entera a tiempo.

## **Cosas que me gustaría aplicar en el próximo lab**:
- Implementar **fail2ban** en el Ubuntu-SRV, para que no solo se detecte sino que también se corte la IP atacante después de cierta cantidad de intentos.
- Configurar que la regla 5763 (o cualquier alerta nivel 10+) me mande un aviso directo, en vez de tener que estar mirando el dashboard a cada rato.
- Probar con una wordlist más grande para ver cuánto tarda en saltar la regla de correlación, y entender mejor con qué cantidad de intentos Wazuh decide que ya es fuerza bruta y no solo errores sueltos.