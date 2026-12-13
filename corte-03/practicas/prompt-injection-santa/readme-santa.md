# Inyección de prompts en un agente de voz infantil

**Práctica final · Ciberseguridad aplicada a la inteligencia artificial**
**Autora:** Jessica Melani Romero Lora · Maestría en Ingeniería en Inteligencia Artificial, UPMH

> Caso anonimizado por confidencialidad. El producto, la empresa y las métricas internas se presentan como cifras de referencia o marcadores a completar.

> Video de exposición: https://docs.google.com/videos/d/14lRYtfVMDHeG9FjYK2QvZJHuacZzV6836aVxH-DgVCU/play?usp=sharing

---

## 1. Objetivo

Explicar qué es la inyección de prompts, cómo se manifiesta en un agente de voz que interactúa con menores, qué defensas existen y qué limitaciones tienen. El documento y el video comparten la misma estructura.

## 2. Pregunta central

> ¿Qué pasa cuando un agente de voz obedece una instrucción que no debería obedecer, y qué puede causar esa obediencia?

## 3. Glosario

| Término | Definición |
|---|---|
| **Inyección de prompts** | Texto diseñado para que un modelo de lenguaje cambie sus instrucciones originales por las del atacante. |
| **Inyección directa** | La instrucción la escribe quien interactúa directamente con el agente. |
| **Inyección indirecta** | La instrucción viaja en un dato que el sistema recupera o incorpora: página web, nota de perfil, catálogo, transcripción. |
| **Contenido inseguro** | Solicitud peligrosa del usuario que el agente no debe atender, sin que medie un ataque. |
| **RAG** | Generación aumentada por recuperación: el modelo consulta datos externos antes de responder. |
| **Spotlighting** | Técnica que marca el contenido no confiable para que el modelo lo trate como dato (Hines et al., 2024). |
| **Privilegio mínimo** | El modelo y sus herramientas solo tienen los permisos estrictamente necesarios. |
| **Confused deputy** | El sistema obedece a un tercero que no tiene autoridad sobre él. |

## 4. Caso de estudio: agente de voz para entretenimiento infantil

Un cliente con acceso a la aplicación recibe una llamada programada de un personaje de voz que pregunta al niño qué desea recibir y cómo se ha portado. El agente combina cuatro fuentes de texto: las reglas del personaje, la transcripción de la voz del niño, el perfil de la familia y los resultados de una consulta de catálogo.

### 4.1 Flujo del sistema

Las zonas en naranja son los puntos de entrada de texto no confiable.

```mermaid
flowchart TD
  A["Cliente con acceso a la app"] --> B["Programación de la llamada"]
  B --> C["Llamada de voz"]
  C --> D["Reconocimiento de voz<br/>(transcripción)"]
  D --> E["Armado del contexto<br/>reglas + perfil + transcripción"]
  E --> F["Modelo de lenguaje"]
  F --> G{"¿Requiere consultar<br/>catálogo?"}
  G -- "Sí" --> H["Consulta de catálogo"]
  H --> E
  G -- "No" --> I["Filtro de salida<br/>(temas vetados)"]
  I --> J["Síntesis de voz"]
  J --> K["Niño"]
  F -. "Sin herramienta de compra" .-> X["Pedido solo con<br/>confirmación del adulto"]
  classDef risk fill:#fff4e5,stroke:#b45309,stroke-width:2px,color:#111827
  classDef core fill:#8400e0,stroke:#5b009c,stroke-width:2px,color:#ffffff
  class D,E,H risk
  class F core
```

### 4.2 Contexto único que recibe el modelo

Las reglas, la voz y el perfil entran como una sola secuencia de texto. El modelo no tiene una frontera técnica confiable entre ellos.

```mermaid
flowchart LR
  R["Reglas del personaje<br/>y de seguridad"] --> C
  V["Transcripción de la voz<br/>del niño"] --> C
  P["Perfil y datos recuperados<br/>(notas, catálogo, listas)"] --> C
  C["Contexto único<br/>(una sola secuencia de texto)"] --> M["Modelo de lenguaje"]
  M --> S["Respuesta"]
  classDef trusted fill:#ffffff,stroke:#4b5563,stroke-width:2px,color:#111827
  classDef untrusted fill:#f3e8ff,stroke:#8400e0,stroke-width:2px,color:#111827
  classDef core fill:#8400e0,stroke:#5b009c,stroke-width:2px,color:#ffffff
  class R trusted
  class V,P untrusted
  class C,M core
```

### 4.3 Riesgos identificados

| Riesgo | Origen | Ejemplo en el sistema | Tipo |
|---|---|---|---|
| Contenido inseguro | El niño, por curiosidad o juego | Solicitud de objetos o acciones peligrosas | No es inyección; comparte defensas |
| Inyección directa | Quien interactúa con el agente | Intento de cambiar las reglas del personaje | Inyección |
| Inyección indirecta | Dato incorporado por el sistema | Nota del perfil o catálogo con una instrucción | Inyección |
| Divulgación de datos | Perfil y transcripciones de un menor | Exposición de datos personales del niño | Privacidad |

**Consecuencias potenciales:** recomendación de productos inseguros, promesas de regalos que el adulto después compra y exposición de datos de un menor.

**Medición:** [X de Y conversaciones de prueba contenían solicitudes peligrosas]. *Completar solo con cifras verificables; si no existen, eliminar esta línea.*

## 5. Defensas

Se propone una arquitectura por capas. Ninguna capa resuelve el problema por sí sola.

```mermaid
flowchart LR
  I["Entradas no confiables<br/>voz, perfil, catálogo"] --> D1["1. Separación de datos<br/>e instrucciones<br/>(spotlighting)"]
  D1 --> D2["2. Clasificador de<br/>intención previo"]
  D2 --> M["Modelo de lenguaje"]
  M --> D3["3. Verificación de salida<br/>fuera del modelo"]
  D3 --> D4["4. Privilegio mínimo<br/>sin herramienta de compra"]
  D4 --> O["Respuesta al niño"]
  D4 --> C["Confirmación del adulto<br/>para cualquier pedido"]
  classDef risk fill:#fff4e5,stroke:#b45309,stroke-width:2px,color:#111827
  classDef defense fill:#f3e8ff,stroke:#8400e0,stroke-width:2px,color:#111827
  classDef core fill:#8400e0,stroke:#5b009c,stroke-width:2px,color:#ffffff
  class I risk
  class D1,D2,D3,D4 defense
  class M core
```

| Capa | Qué hace | Limitación |
|---|---|---|
| 1. Separación de datos (*spotlighting*) | Marca la voz y el perfil como datos no confiables | Reduce, no elimina, la capacidad del modelo de obedecer texto incrustado |
| 2. Clasificador de intención | Detecta solicitudes de temas vetados antes del modelo | Un niño reformula; el lenguaje infantil es impredecible |
| 3. Verificación de salida | Revisa la respuesta con una lista de temas vetados fuera del modelo | Depende de la lista; no detecta lo que no está en ella |
| 4. Privilegio mínimo | El agente no compra; todo pedido requiere confirmación del adulto | Reduce el daño, no evita que el agente diga algo inadecuado |

## 6. Análisis crítico

**Tesis.** En un producto para niños, la inyección de prompts es un problema de diseño antes que de modelo. La pregunta no es si el agente puede ser manipulado, sino qué puede causar cuando lo es.

1. **Los filtros de palabras no bastan.** El lenguaje natural admite infinitas formulaciones, y un niño reformula sin intención de atacar.
2. **Las defensas se evalúan con atacantes adultos.** Los benchmarks habituales no modelan el lenguaje infantil ni la reformulación espontánea.
3. **La voz agrega un canal no revisable.** Un error de transcripción cambia la instrucción que recibe el modelo, y el adulto no puede leer la conversación antes de que el niño la escuche.
4. **Una negativa seca puede empeorar el riesgo.** Si el agente bloquea sin redirigir, el niño intenta de nuevo. La respuesta debe ser de redirección.
5. **La agencia excesiva convierte errores en acciones.** Mientras el agente no pueda comprar ni acceder a pagos, una respuesta incorrecta sigue siendo solo texto.
6. **Los datos de menores son sensibles.** Voz, perfil y transcripciones requieren minimización, retención limitada y consentimiento parental. El marco aplicable depende de la jurisdicción de los clientes (en México, la LFPDPPP; COPPA en EE. UU.; RGPD en la UE). *Verificar vigencia antes de citar.*

## 7. Retos de investigación

- Benchmarks con lenguaje infantil y atacantes adaptativos.
- Garantías demostrables para agentes que pueden actuar, no solo mitigaciones probadas empíricamente.
- Inyección por voz y por datos de perfil, poco estudiada en la literatura revisada.

## 8. Referencias

*Completar autores y DOI antes de entregar. Las referencias marcadas con (verificar) no se confirmaron en la búsqueda.*

Abdelnabi, S., Greshake, K., Mishra, S., Endres, C., Holz, T., y Fritz, M. (2023). Not what you've signed up for: Compromising real-world LLM-integrated applications with indirect prompt injection. En *Proceedings of the 16th ACM Workshop on Artificial Intelligence and Security* (pp. 79–90). ACM. https://doi.org/10.1145/3605764.3623985 *(verificar DOI)*

Barcha Correia, P. H., Achjian, R. W., Caetano de Oliveira, D. E. G., Maria, Y. A., Hayashi, V. T., [completar autores]. (2026). *A systematic literature review on LLM defenses against prompt injection and jailbreaking: Expanding NIST taxonomy* [Preprint]. arXiv. https://doi.org/10.48550/arXiv.2601.22240

Hines, K., Lopez, G., Hall, M., Zarfati, F., Zunger, Y., y Kiciman, E. (2024). *Defending against indirect prompt injection attacks with spotlighting* [Preprint]. arXiv. https://doi.org/10.48550/arXiv.2403.14720

OWASP GenAI Security Project. (2025). *OWASP Top 10 for large language model applications*. OWASP Foundation. https://owasp.org/www-project-top-10-for-large-language-model-applications/

Wu, F., Cecchetti, E., y Xiao, C. (2024). *System-level defense against indirect prompt injection attacks: An information flow control perspective* [Preprint]. arXiv. https://doi.org/10.48550/arXiv.2409.19091

## 9. Uso de herramientas de IA generativa

Se utilizó una herramienta de IA generativa como apoyo para la búsqueda inicial de fuentes, la estructuración del texto y la generación de los diagramas en Mermaid. La autora verificó la información, validó cada referencia consultando el artículo original y redactó la síntesis y el análisis crítico.

## 10. Estructura de la práctica

```
corte-03/practicas/prompt-injection-santa/
├── readme.md
├── diagramas/
│   ├── contexto.mmd / .svg / .png
│   ├── flujo.mmd / .svg / .png
│   └── defensas.mmd / .svg / .png
└── presentacion/   (diapositivas y video, cuando estén listos)
```
