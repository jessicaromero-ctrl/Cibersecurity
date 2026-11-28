# Práctica: Prueba EICAR (Software malicioso)

**Materia:** Ciberseguridad (Corte 02)
**Tema:** Software malicioso, detección por firmas y verificación de antivirus
**Sistema operativo de trabajo:** macOS (equipo MacBook Air, Terminal con zsh)
**Autor:** Jessica Melani Romero Lora (Mel)
**Docente:** Dr. Antonio Cedillo Hernández

---

## 1. Objetivo

Comprobar el funcionamiento de la protección antimalware de un equipo mediante el archivo de prueba **EICAR Standard Anti-Virus Test File**, sin utilizar código malicioso real, y documentar cada paso con evidencia verificable.

### Objetivos específicos

1. Verificar la existencia y estado de la protección antimalware del equipo.
2. Crear el archivo de prueba EICAR y comprobar su integridad mediante una huella digital (hash).
3. Analizar el archivo con un motor antivirus en línea (VirusTotal).
4. Intentar la descarga del archivo desde el sitio oficial de EICAR y documentar el resultado.
5. Distinguir entre detección local (en el equipo) y detección en línea (en servicios externos).

---

## 2. Alcance

| Incluido | Excluido |
|---|---|
| Verificación de XProtect y Gatekeeper en macOS | Análisis de malware real |
| Creación y verificación del archivo `virus.txt` | Modificación de la configuración de seguridad del sistema |
| Análisis en VirusTotal | Ejecución de software de origen desconocido |
| Intento de descarga desde eicar.org | Pruebas en equipos de terceros |

---

## 3. Requisitos

- macOS con Terminal (zsh).
- Navegador web (Safari o Chrome).
- Conexión a Internet.
- Acceso a https://www.virustotal.com.
- Acceso a http://www.eicar.org.

---

## 4. Estructura del repositorio

```
corte-02/
└── practicas/
    └── eicar-prueba-antivirus/
        ├── readme.md          # Documento principal (este archivo)
        ├── glosario.md        # Definiciones de términos
        ├── conceptos.md       # Marco conceptual de EICAR, firmas y hashes
        ├── logica.md          # Lógica de la práctica y criterios de decisión
        ├── ejercicios.md      # Procedimiento paso a paso con comandos y verificaciones
        └── visualizaciones.md # Diagramas de flujo, secuencia y estado
```

---

## 5. Resumen del procedimiento

```mermaid
flowchart TD
    A[Inicio] --> B[Verificar protección del equipo]
    B --> C{¿Hay antivirus de terceros?}
    C -- No --> D[Usar XProtect y Gatekeeper nativos]
    C -- Sí --> E[Registrar producto y estado]
    D --> F[Crear virus.txt con la cadena EICAR]
    E --> F
    F --> G[Verificar tamaño: 69 bytes]
    G --> H[Calcular hash SHA-256]
    H --> I[Subir a VirusTotal y registrar detecciones]
    I --> J[Intentar descarga desde eicar.org]
    J --> K{¿Se descargó?}
    K -- Sí --> L[Intentar abrir y registrar aviso]
    K -- No --> M[Registrar bloqueo o error]
    L --> N[Redactar resultados y conclusiones]
    M --> N
    N --> O[Fin]
```

---

## 6. Resultados esperados

| Prueba | Resultado esperado | Fuente de la evidencia |
|---|---|---|
| Antivirus de terceros | Ninguno instalado | `ls /Applications` |
| XProtect | Activo, con número de versión | `defaults read` sobre `XProtect.bundle` |
| Gatekeeper | `assessments enabled` | `spctl --status` |
| Tamaño de `virus.txt` | 69 bytes (68 de la cadena + salto de línea) | `wc -c` |
| Hash SHA-256 | Coincide con el de VirusTotal | `shasum -a 256` |
| Detecciones en VirusTotal | Mayoría de motores la marcan como virus EICAR | Captura de VirusTotal |
| Descarga desde eicar.org | Redirección 301 a la ruta con barra final | `curl -sI` y `grep -i location` |

---

## 7. Evidencias

Cada evidencia se guarda en la carpeta `evidencias/` (no incluida en el repositorio si contiene datos personales) con el siguiente nombre:

`NN_paso_descripcion.png` (por ejemplo, `03_wc_tamano_virus_txt.png`)

---

## 8. Nota de seguridad

La cadena EICAR es una secuencia de caracteres ASCII de 68 bytes reconocida por los antivirus como archivo de prueba. **No es código ejecutable ni contiene carga maliciosa.** Su única función es activar la detección de firma en los motores antivirus. Aun así, el archivo no debe ejecutarse en equipos sin protección activa.

---

## 9. Referencias

- EICAR, *EICAR Standard Anti-Virus Test File*: https://www.eicar.org
- VirusTotal: https://www.virustotal.com
- Apple, *Gatekeeper y protección de software en macOS*: documentación oficial de Apple Support.
- NIST, *Guide to Malware Incident Prevention and Handling* (SP 800-83).

---

## 10. Documentos relacionados

- [Glosario](glosario.md)
- [Conceptos](conceptos.md)
- [Lógica](logica.md)
- [Ejercicios](ejercicios.md)
- [Visualizaciones](visualizaciones.md)
