# Auditorías de tiendas con IA de visión: caso de estudio

[English version](README.en.md)

Un sistema en Python (≈6.400 líneas) que prepara auditorías de puntos de venta a partir de las fotos de cada tienda: **modelos de visión arman un borrador, reglas en Python lo validan, una persona confirma lo dudoso y un script llena la encuesta en la app del celular con adb + uiautomator, supervisado con scrcpy.**

> **Proyecto real para un cliente confidencial** (una consultora de investigación de mercados). Por contrato, aquí no aparecen el nombre del cliente, su app, sus marcas ni las fotos de las tiendas. El celular del video es una ilustración, no la app real. El código es privado.

![El script llenando la encuesta y deteniéndose ante una pregunta nueva](media/llenado_celular.gif)

## Video: cómo funciona, de las fotos a la encuesta llena · 44 s

https://github.com/user-attachments/assets/7aad08b1-82e4-4d3e-aa58-c286aa578064

[Archivo del video](https://loaisigager.github.io/auditorias-ia-caso-de-estudio/media/videos/automatizacion_es.mp4) · [English version](https://loaisigager.github.io/auditorias-ia-caso-de-estudio/media/videos/automatizacion_en.mp4)

## El problema

Cada auditoría exige revisar muchas fotos de una tienda (fachada, neveras, estantes, precios) y responder una encuesta larga en una app de celular, a mano. Es lento, repetitivo y fácil de equivocarse. Una pregunta mal respondida puede invalidar la auditoría entera.

## Cómo funciona

```mermaid
flowchart LR
    A["1 · Descarga<br/>fotos y datos de la nube<br/>verificados con MD5"] --> B["2 · Filtro<br/>canal correcto y GPS<br/>a menos de 100 m"]
    B --> C["3 · Borrador con IA<br/>modelos de visión<br/>varias lecturas + consenso"]
    C --> D["4 · Validador<br/>reglas en Python<br/>sin IA"]
    D --> E["5 · Revisión humana<br/>solo lo dudoso"]
    E --> F["6 · Llenado en el celular<br/>adb + uiautomator<br/>supervisado con scrcpy"]
```

1. **Descarga.** Baja las fotos y las respuestas del auditor desde el almacenamiento en la nube y verifica cada archivo con MD5. Si ya existe idéntico, no lo vuelve a bajar.
2. **Filtro.** Confirma el canal de venta y mide la distancia entre el GPS de la toma y la tienda.
3. **Borrador con IA.** Un modelo de visión revisa la validez de la visita (fachada, selfie, panorámicas) y responde cada punto de exhibición. Los conteos de productos se leen más de una vez: si las lecturas coinciden (±1), se aceptan; si no, quedan marcados **REVISAR**.
4. **Validador.** Un script sin IA revisa la coherencia del resultado: puertas contra tipo de nevera, conteos contra participación en estante, productos duplicados, precios de productos que no están, comentarios vacíos y coordenadas fuera del país.
5. **Revisión humana.** Una persona confirma lo marcado y decide en los casos dudosos.
6. **Llenado en el celular.** Un script lee cada pantalla de la app con `uiautomator dump`, responde desde el archivo revisado, toca y escribe con `adb shell input`, y **comprueba cada respuesta después de marcarla**.

## El script del celular: detenerse en vez de adivinar

- **Se detiene ante lo que no conoce:** una pregunta u opción que no está en el plan, un aviso de la app, un producto que no aparece. Guarda el estado y retoma desde ahí cuando la persona decide.
- **El último paso lo da una persona:** el script no envía la encuesta; se detiene en la pantalla final.
- **Modo `plan`:** muestra todo lo que va a cargar antes de tocar el celular.
- **Lo que costó aprender:**
  - `adb` no escribe tildes;
  - uiautomator agrega signos y espacios de ancho cero que hay que normalizar antes de comparar textos;
  - algunas fotos exigen el celular de pie;
  - la IP del celular cambia y hay que reconectarlo.

## Evaluación de modelos

Comparé modelos de visión con las mismas auditorías, por calidad y por costo de cada auditoría completa:

| Modelo | Costo por auditoría | Lo que hace bien | Dónde falla |
|---|---|---|---|
| claude-haiku-5-5 | ≈0,06–0,13 USD | El mejor de los baratos: valida bien la visita y detecta cancelaciones | Conteos de frentes, tamaños y algunas marcas; repite puntos de exhibición |
| kimi-k3 | ≈1,20 USD | El mejor en preguntas de criterio | Demasiado caro para el volumen |
| qwen3.8-flash | ≈0,05 USD | Barato | Acceso, primera posición y clasificación de neveras |
| glm-5.3-flash | ≈0,27 USD | Ve las fotos | Inventa precios (7 de 10 mal), se contradice, coordenadas fuera de rango |
| glm-5.3-flash-free | Gratis (por tiempo limitado) | Algunas preguntas generales | Confunde marcas parecidas; puertas y participación en estante |

Además descarté siete modelos que no aceptan imágenes (entre ellos deepseek-v4-pro, glm-5.3 y minimax-m2.7).

**Conclusión:** ningún modelo cuenta frentes de forma confiable con fotos oscuras o con reja. Ese punto siempre pasa por revisión humana, y el sistema está diseñado para eso.

### Fallas típicas que el sistema detecta

- **Precios inventados** que parecen razonables.
- **Coordenadas fuera de rango** al marcar zonas en la foto: se ajustan o se descartan, nunca pasan en silencio.
- **Respuestas contradictorias** entre el comentario y las preguntas.
- **Razonamiento que agota `max_tokens`:** con un límite de 900 tokens, un modelo gastó todo en razonar y no devolvió respuesta. Hay que darle margen y bajar el esfuerzo de razonamiento.

## Control de costos

- **Una llamada directa contra un equipo de agentes:** para la misma auditoría, 5 agentes con herramientas usaron ≈4,8 millones de tokens de entrada (85 % en caché), unas **20 veces** más que una llamada directa por pregunta, con un resultado parecido. Me quedé con las llamadas directas.
- **Límite por llamada:** con todas las fotos, cada llamada rondaba los 97.000 tokens, cerca del umbral donde el precio sube. Reducir el tamaño de las imágenes la mantiene debajo.
- **Reutilizar respuestas:** si una consulta no cambió, se usa la respuesta guardada; si cambió, la anterior se aparta para no mezclar datos viejos.
- **Nada de pago sin aprobación:** cada prueba con un modelo nuevo empieza con 3 o 4 fotos (≈0,01 USD) antes de correr una auditoría completa.

## Stack

Python 3 (openpyxl, Pillow, NumPy, OpenCV) · APIs de modelos de visión (formato Anthropic y chat completions) · adb + uiautomator · scrcpy · Excel como formato de intercambio · entorno reproducible con Nix (devenv).

---

**German Ernesto Loáisiga Medina** · Desarrollo web, bases de datos, IA y automatización · Managua, Nicaragua · [github.com/loaisigager](https://github.com/loaisigager)
