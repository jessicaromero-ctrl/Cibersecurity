# Ciberseguridad · Corte 03 · Prácticas

**Materia:** Ciberseguridad (Maestría en Ingeniería en Inteligencia Artificial, UPMH)
**Docente:** Dr. Antonio Cedillo Hernández
**Autora:** Jessica Melani Romero Lora (Mel)
**Periodo:** 2026

---

## 1. Contenido de esta carpeta

| Elemento | Tipo | Descripción |
|---|---|---|
| `virus-txt/` | Carpeta | Práctica EICAR: creación y verificación del archivo de prueba de antivirus |
| `Practica13.AES_Ciberseguridad.pdf` | Documento | Reporte de la práctica 13 (AES) |
| `readme.md` | Documento | Este índice con esquemas de organización |

---

## 2. Organización del corte

```mermaid
flowchart TD
    R[corte-03/] --> P[practicas/]
    P --> V[virus-txt/]
    P --> A[Practica13.AES_Ciberseguridad.pdf]
    P --> M[readme.md]
    V --> VR[readme.md de la práctica]
```

---

## 3. Flujo de trabajo para cada entrega

Cada práctica o archivo que se sube al repositorio cumple las siguientes reglas:

```mermaid
flowchart LR
    A[Elaborar práctica] --> B[Crear carpeta con nombre descriptivo]
    B --> C[Incluir readme.md con esquemas Mermaid]
    C --> D[git add solo los archivos de la práctica]
    D --> E[git commit con mensaje del corte]
    E --> F[git push a origin main]
    F --> G[Verificar en GitHub]
```

---

## 4. Práctica: Prueba EICAR (`virus-txt/`)

Verifica la protección antimalware de macOS con el archivo de prueba EICAR, sin usar código malicioso real.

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

Detalle completo en [`virus-txt/readme.md`](virus-txt/readme.md).

---

## 5. Práctica 13: AES (`Practica13.AES_Ciberseguridad.pdf`)

Reporte de la práctica 13 sobre el cifrado AES. El documento se conserva en formato PDF tal como se entregó.

```mermaid
flowchart LR
    E[Entrega] --> R[Reporte PDF]
    R --> D[Documento académico entregado]
```

---

## 6. Historial

| Fecha | Cambio |
|---|---|
| 2026-11-27 | Reubicación de la práctica EICAR desde corte-02 a corte-03 como `virus-txt/` |
| 2026-11-27 | Incorporación del reporte PDF de la práctica 13 |
| 2026-11-27 | Creación de este índice |
