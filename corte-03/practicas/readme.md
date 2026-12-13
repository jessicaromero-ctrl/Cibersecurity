# Ciberseguridad: Corte 03, Prácticas

**Maestría en Ingeniería en Inteligencia Artificial** · Universidad Politécnica Metropolitana de Hidalgo
**Asignatura:** Ciberseguridad
**Docente:** Dr. Antonio Cedillo Hernández
**Autora:** Jessica Melani Romero Lora
**Periodo:** 2026

---

## Contenido

| Práctica | Ubicación | Descripción |
|---|---|---|
| Prueba EICAR | [`virus-txt/`](virus-txt/readme.md) | Verificación de la protección antimalware de macOS con el archivo de prueba EICAR |
| Práctica 13: AES | [`Practica13.AES_Ciberseguridad.pdf`](Practica13.AES_Ciberseguridad.pdf) | Reporte de la práctica 13 sobre cifrado AES |

---

## Práctica 1: Prueba EICAR

### Objetivo

Comprobar el funcionamiento de la protección antimalware de un equipo macOS mediante el archivo de prueba EICAR, sin utilizar código malicioso real.

### Marco teórico

La prueba EICAR (*EICAR Standard Anti-Virus Test File*) es una cadena de texto ASCII definida por el European Institute for Computer Antivirus Research. Los motores antivirus la reconocen por firma y la clasifican como malware de prueba. Su longitud es de 68 caracteres, y su contenido no es ejecutable.

En macOS, la protección nativa se compone de:

- **XProtect:** bloquea firmas conocidas de malware. Su versión de firmas se consulta en el atributo `CFBundleShortVersionString` del archivo `Info.plist` del paquete `XProtect.bundle`.
- **Gatekeeper:** verifica la firma y el origen de las aplicaciones y archivos descargados. Su estado se consulta con `spctl --status`.

Un hash criptográfico SHA-256 identifica de forma inequívoca un archivo. Para un archivo $F$, su huella es $H(F) = \text{SHA-256}(F)$, y dos archivos son idénticos byte por byte si y solo si sus huellas coinciden.

### Material

- Equipo MacBook Air con macOS y Terminal (zsh).
- Navegador web (Google Chrome).
- Acceso a VirusTotal (https://www.virustotal.com) y al sitio de EICAR (https://www.eicar.org).

### Procedimiento

**1. Verificar la ausencia de antivirus de terceros**

```bash
ls /Applications | grep -i -E "avast|norton|bitdefender|malwarebytes|intego|mcafee|kaspersky|eset|sophos|avg" || echo "No se encontró antivirus de terceros en /Applications"
```

**2. Verificar XProtect**

```bash
ls /Library/Apple/System/Library/CoreServices/XProtect.bundle && defaults read /Library/Apple/System/Library/CoreServices/XProtect.bundle/Contents/Info.plist CFBundleShortVersionString
```

**3. Verificar Gatekeeper**

```bash
spctl --status
```

**4. Crear el archivo de prueba**

Se utiliza un *heredoc* con delimitador entre comillas simples, lo que impide que la shell interprete los caracteres especiales de la cadena:

```bash
cat > ~/Desktop/virus.txt << 'EOF'
X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*
EOF
```

**5. Verificar el tamaño y el contenido**

```bash
wc -c ~/Desktop/virus.txt && cat ~/Desktop/virus.txt
```

**6. Calcular la huella SHA-256**

```bash
shasum -a 256 ~/Desktop/virus.txt
```

**7. Analizar el archivo en línea**

Se sube `virus.txt` a VirusTotal y se registra el número de motores que lo identifican como malicioso.

**8. Verificar la descarga desde EICAR**

```bash
curl -sI https://www.eicar.org/download/eicar.com | head -n 1
curl -sI https://www.eicar.org/download/eicar.com | grep -i location
```

Posteriormente, se intenta la descarga desde el navegador en la dirección `http://www.eicar.org/download/eicar.com` y se verifica:

```bash
ls -l ~/Downloads/eicar.com 2>/dev/null || echo "No se descargó eicar.com"
```

### Resultados

| Verificación | Resultado |
|---|---|
| Antivirus de terceros en `/Applications` | No encontrado |
| Versión de firmas de XProtect (`CFBundleShortVersionString`) | 5377 |
| Valor de `CFBundleVersion` | 1 |
| Estado de Gatekeeper | `assessments enabled` |
| Tamaño de `virus.txt` | 69 bytes |
| SHA-256 de `virus.txt` | `131f95c51cc819465fa1797f6ccacf9d494aaaff46fa3eac73ae63ffbdfd8267` |
| Detecciones en VirusTotal | 62 de 66 motores |
| Respuesta HTTP de `eicar.org/download/eicar.com` | `301 Moved Permanently` |
| Destino de la redirección | `https://www.eicar.org/download/eicar.com/` |
| Descarga del archivo | No realizada; `eicar.com` no existe en Descargas |

La longitud del archivo se explica por la cadena y el salto de línea final:

$$
|\text{virus.txt}| = |\text{cadena EICAR}| + |\text{salto de línea}| = 68 + 1 = 69 \text{ bytes}
$$

La tasa de detección observada en VirusTotal es:

$$
r = \frac{d}{n} = \frac{62}{66} \approx 0.939
$$

donde $d$ es el número de motores que detectan el archivo y $n$ el número de motores analizados.

### Análisis

El valor de `CFBundleVersion` (1) no corresponde a la versión de las firmas, por lo que la referencia válida es `CFBundleShortVersionString` (5377).

Durante la práctica no se observó ninguna alerta de XProtect ni de Gatekeeper al crear `virus.txt`. La detección de 62 de 66 motores corresponde a un análisis externo realizado en VirusTotal, por lo que no debe atribuirse a la protección local del equipo.

La descarga no se completó. La página de EICAR mostró el mensaje *"Download does not exist"*, y la terminal confirmó que el archivo no fue descargado. La redirección `301` indica que el servidor respondió, pero no permite determinar si el mensaje se debe a la ruta solicitada o a una decisión del servidor.

### Diagrama de interacción

```mermaid
sequenceDiagram
    actor U as Usuario
    participant T as Terminal
    participant V as VirusTotal
    participant E as eicar.org

    U->>T: Crear virus.txt (69 bytes)
    U->>T: Calcular SHA-256
    U->>V: Subir virus.txt
    V-->>U: 62 de 66 motores lo detectan
    U->>T: curl a eicar.org
    E-->>T: 301 Moved Permanently
    U->>E: Intento de descarga en navegador
    E-->>U: Página sin archivo, sin descarga
```

---

## Práctica 13: AES

El reporte de la práctica 13 sobre cifrado AES se encuentra en el archivo [`Practica13.AES_Ciberseguridad.pdf`](Practica13.AES_Ciberseguridad.pdf), en formato PDF.

---

## Referencias

1. European Institute for Computer Antivirus Research (EICAR). *EICAR Standard Anti-Virus Test File*. https://www.eicar.org
2. VirusTotal. https://www.virustotal.com
3. Apple. Documentación de soporte sobre Gatekeeper y la protección de software en macOS.
4. Souppaya, M., y Scarfone, K. (2013). *Guide to Malware Incident Prevention and Handling for Desktops and Laptops*. NIST SP 800-83 Rev. 1.
| Inyección de prompts en agente de voz infantil | [`prompt-injection-santa/`](prompt-injection-santa/readme.md) | Práctica final: riesgos, defensas y análisis crítico de un agente de voz para menores |
