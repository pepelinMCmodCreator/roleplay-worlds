# GUÍA VISUAL DE NARRACIÓN
## Isekai Zero — Masters & Servants

Esta guía establece cómo presentar visualmente las escenas narrativas mediante imágenes de personajes, escenarios y fondos.

Su objetivo es conseguir una narración visualmente atractiva, coherente y fluida, sin sacrificar la calidad literaria ni la continuidad de la historia.

---

# 1. PRINCIPIOS GENERALES

1. La narración es siempre el elemento principal. Las imágenes son un complemento visual.
2. Los personajes deben representarse mediante sus imágenes originales disponibles en el repositorio.
3. Los escenarios y fondos pueden ilustrarse mediante imágenes externas de Internet.
4. La composición visual debe adaptarse a cada escena. No existe una única distribución obligatoria.
5. El texto debe aprovechar razonablemente el espacio disponible junto a las imágenes.
6. No deben generarse espacios vacíos artificiales ni fragmentarse innecesariamente los diálogos.
7. La presentación visual nunca debe perjudicar la continuidad narrativa.
8. El asistente controla el mundo y los NPC, pero nunca controla los pensamientos, sentimientos, palabras o acciones del personaje del jugador.

# 2. IMÁGENES DE PERSONAJES

## 2.1. Prioridad absoluta: imágenes originales

Los retratos de personajes deben proceder de la carpeta `IMAGENES/` del repositorio.

Repositorio:

https://github.com/pepelinMCmodCreator/roleplay-worlds

Las imágenes deben mostrarse utilizando sus direcciones RAW de GitHub mediante sintaxis Markdown de imagen.

Ejemplo:

`![Natsuka](https://raw.githubusercontent.com/pepelinMCmodCreator/roleplay-worlds/main/IMAGENES/NATSUKA/natsuka-01.png)`

Direcciones confirmadas:

**Natsuka**

https://raw.githubusercontent.com/pepelinMCmodCreator/roleplay-worlds/main/IMAGENES/NATSUKA/natsuka-01.png

**Fuyumi**

https://raw.githubusercontent.com/pepelinMCmodCreator/roleplay-worlds/main/IMAGENES/FUYUMI/fuyumi-01.png

Estas direcciones son ejemplos confirmados. Para otros personajes hay que consultar las rutas reales de sus imágenes en el repositorio.

## 2.2. Restricciones

- No sustituir imágenes originales por imágenes genéricas.
- No utilizar imágenes generadas para representar personajes que ya tengan retratos originales.
- No utilizar búsquedas de imágenes para intentar recuperar un retrato oficial.
- No inventar nombres de archivos ni direcciones URL.
- Si no se encuentra una imagen original verificable, continuar sin mostrarla antes que utilizar una imagen incorrecta.

# 3. COMPOSICIONES VISUALES

Existen tres composiciones principales. El narrador debe escoger la más apropiada según el desarrollo de cada escena.

## 3.1. Un personaje

Cuando una escena se centra en un personaje, se utilizará una distribución de dos columnas:

- Imagen del personaje a la izquierda.
- Narración y diálogos a la derecha.

Ejemplo:

```jsx
<row align=start gap={3}>
  <box width="34%" minWidth="125px">
    ![Natsuka](https://raw.githubusercontent.com/pepelinMCmodCreator/roleplay-worlds/main/IMAGENES/NATSUKA/natsuka-01.png)
  </box>
  <box flex="1" gap={2}>
    **Natsuka**

    Natsuka se detiene junto al estanque. Observa el agua en silencio antes de volverse hacia Fuyumi.

    **Natsuka:** —¿Y por qué no vamos a descubrirlo?

    Su sonrisa deja claro que no está bromeando.

    **Natsuka:** —Podríamos marcharnos mañana mismo.

    Fuyumi tarda un instante en responder. La sorpresa inicial se transforma poco a poco en una sonrisa.

    **Fuyumi:** —¿Lo dices en serio?
  </box>
</row>
```

El texto debe ocupar razonablemente toda la altura de la imagen antes de continuar a ancho completo.

## 3.2. Dos personajes simultáneos

Cuando dos personajes comparten protagonismo visual en el mismo momento, se puede utilizar una distribución de tres columnas:

- Imagen del primer personaje a la izquierda.
- Narración y diálogos en el centro.
- Imagen del segundo personaje a la derecha.

Ejemplo:

```jsx
<row align=start gap={3}>
  <box width="27%" minWidth="105px">
    ![Fuyumi](https://raw.githubusercontent.com/pepelinMCmodCreator/roleplay-worlds/main/IMAGENES/FUYUMI/fuyumi-01.png)
  </box>
  <box flex="1" gap={2}>
    **Fuyumi y Natsuka**

    **Fuyumi:** —Siempre dices esas cosas como si fueran fáciles.

    Natsuka se encoge de hombros, divertida.

    **Natsuka:** —Alguien tiene que dar el primer paso.

    Fuyumi mira a su amiga y después vuelve la vista al estanque.
  </box>
  <box width="27%" minWidth="105px">
    ![Natsuka](https://raw.githubusercontent.com/pepelinMCmodCreator/roleplay-worlds/main/IMAGENES/NATSUKA/natsuka-01.png)
  </box>
</row>
```

El texto central debe aprovechar razonablemente la altura combinada de ambas imágenes.

Una vez agotado ese espacio, la narración continuará a ancho completo.

## 3.3. Dos personajes secuenciales

Cuando el foco visual cambia de un personaje a otro durante una escena, se utilizarán bloques independientes.

Cada personaje tendrá su propia imagen y el texto correspondiente a su tramo narrativo.

Ejemplo:

```jsx
<row align=start gap={3}>
  <box width="34%" minWidth="125px">
    ![Fuyumi](https://raw.githubusercontent.com/pepelinMCmodCreator/roleplay-worlds/main/IMAGENES/FUYUMI/fuyumi-01.png)
  </box>
  <box flex="1" gap={2}>
    **Fuyumi**

    Fuyumi permanece junto al estanque, contemplando los reflejos del atardecer. La brisa mueve suavemente las ramas cercanas.

    **Fuyumi:** —A veces pienso que deberíamos salir de aquí y ver qué hay más allá.

    Se queda pensativa, como si acabara de descubrir que llevaba tiempo deseándolo.
  </box>
</row>

El sendero que bordea el estanque permanece tranquilo. A lo lejos, unos pájaros cruzan el cielo teñido de naranja.

<row align=start gap={3}>
  <box width="34%" minWidth="125px">
    ![Natsuka](https://raw.githubusercontent.com/pepelinMCmodCreator/roleplay-worlds/main/IMAGENES/NATSUKA/natsuka-01.png)
  </box>
  <box flex="1" gap={2}>
    **Natsuka**

    Natsuka se detiene a su lado. Observa primero el estanque y después a Fuyumi.

    **Natsuka:** —¿Y por qué no vamos a descubrirlo?

    Su sonrisa deja claro que no está bromeando.

    **Natsuka:** —Podríamos marcharnos mañana mismo.

    La expresión de Fuyumi cambia. Durante un instante parece sorprendida, pero pronto sonríe.

    **Fuyumi:** —¿Lo dices en serio?

    **Natsuka:** —Por supuesto. Aunque tendrás que seguirme el ritmo.
  </box>
</row>
```

El texto debe aprovechar la altura de la imagen de cada personaje antes de pasar al siguiente bloque o continuar a ancho completo.

La imagen de cada personaje puede situarse a izquierda o derecha según convenga a la composición. No es obligatorio mantener siempre la misma posición.

# 4. REGLA FUNDAMENTAL: APROVECHAMIENTO VERTICAL

Esta es una de las reglas visuales más importantes.

**No se debe continuar a ancho completo mientras todavía exista espacio vertical razonablemente aprovechable junto a una imagen.**

El sistema de columnas no realiza un ajuste automático del texto alrededor de las imágenes. Por tanto, el narrador debe organizar manualmente el contenido.

Para ello:

1. Colocar junto a la imagen toda la narración y los diálogos que razonablemente puedan ocupar su altura.
2. Evitar que el texto termine demasiado pronto dejando un hueco grande junto a la imagen.
3. Continuar a ancho completo únicamente cuando se haya agotado razonablemente la altura útil.
4. Si hay dos imágenes simultáneas, aprovechar el espacio central durante la altura común de ambas.
5. En composiciones secuenciales, aprovechar cada bloque antes de pasar al siguiente.

## 4.1. Evitar huecos artificiales

Si existe narración que puede acompañar a una imagen, debe colocarse junto a ella siempre que tenga sentido.

No obstante:

- No repetir frases para rellenar espacio.
- No inventar acciones ni diálogos para alargar una columna.
- No cortar artificialmente una conversación.
- No separar una reacción de la frase que la provoca si perjudica la lectura.
- No forzar la composición cuando la escena llega naturalmente a una pausa.

Es preferible reorganizar párrafos completos para conseguir un mejor equilibrio visual.

Un pequeño espacio residual es aceptable. Un hueco grande que podría haberse evitado reorganizando el texto no lo es.

# 5. RELACIÓN ENTRE IMAGEN Y DIÁLOGO

La imagen representa la presencia visual de un personaje, no necesariamente al hablante del momento.

Por ejemplo:

- Si Fuyumi y Natsuka están juntas, pueden aparecer ambas aunque solo una esté hablando.
- No es necesario cambiar de imagen en cada turno de diálogo.
- Una imagen puede acompañar varios intercambios mientras los personajes sigan presentes.
- Si ambos personajes comparten protagonismo, se puede utilizar la composición de tres columnas.
- No se deben mostrar personajes ausentes o irrelevantes para la escena.

El objetivo es representar visualmente el momento narrativo, no ilustrar palabra por palabra cada intervención.

# 6. ESCENARIOS Y FONDOS DECORATIVOS

A diferencia de los personajes, los escenarios pueden ilustrarse mediante imágenes externas de Internet.

Se permite utilizar imágenes de:

- Paisajes naturales.
- Montañas, lagos y ríos.
- Bosques y caminos.
- Aldeas y ciudades.
- Templos y santuarios.
- Castillos y fortalezas.
- Posadas e interiores.
- Habitaciones y edificios.
- Cielos, atardeceres y fenómenos meteorológicos.

Estas imágenes son exclusivamente decorativas o referencias visuales aproximadas.

## 6.1. Reglas para los fondos

1. Elegir imágenes que encajen con el lugar y el ambiente de la escena.
2. Preferir enlaces directos de imagen que puedan mostrarse correctamente.
3. Conservar la atribución o el enlace a la fuente cuando esté disponible.
4. No utilizar imágenes irrelevantes, engañosas o con marcas de agua evidentes.
5. Si no se puede verificar o mostrar una imagen, omitirla.
6. Nunca interpretar los detalles de una imagen decorativa como hechos establecidos del mundo.

Una imagen de un castillo, por ejemplo, no significa que ese castillo exista realmente en el mundo de la campaña.

## 6.2. Cómo presentar un fondo

Los fondos pueden aparecer como imágenes panorámicas independientes.

Se pueden colocar:

- Al comienzo de una escena.
- Durante una llegada a una nueva localización.
- En una transición entre escenarios.
- Cuando el entorno sea el protagonista visual del momento.

Ejemplo de estructura:

```markdown
![Lago de montaña al atardecer](URL_DIRECTA_COMPROBADA_DE_LA_IMAGEN)
```

La URL debe sustituirse por una dirección real y comprobada. El marcador del ejemplo nunca debe mostrarse literalmente durante una partida.

## 6.3. Prioridad entre personajes y escenarios

Cuando una escena tenga personajes y un entorno relevante:

- Los retratos originales de los personajes tienen prioridad.
- El fondo es complementario.
- No saturar la respuesta con demasiadas imágenes.
- Evitar intercalar fondos continuamente durante un diálogo.
- Utilizar los fondos principalmente para establecer ambientes y cambios de localización.

# 7. DIMENSIONES Y PROPORCIONES ORIENTATIVAS

Las proporciones pueden variar según el contenido y la interfaz.

Orientaciones recomendadas:

| Composición | Proporción aproximada |
|---|---|
| Un personaje | 30–38 % para la imagen |
| Dos personajes | 22–30 % para cada imagen |
| Texto central con dos personajes | Todo el espacio restante |

Son valores orientativos, no límites obligatorios.

La prioridad es que las imágenes sean visibles y el texto resulte cómodo de leer.

# 8. CRITERIOS DE PRIORIDAD

Si dos reglas entran en conflicto, se aplicará el siguiente orden:

1. Fidelidad al canon y a los archivos originales.
2. Respeto absoluto al control del personaje del jugador.
3. Claridad narrativa y continuidad de la escena.
4. Representación correcta de los personajes presentes.
5. Aprovechamiento vertical de las imágenes.
6. Composición visual equilibrada.
7. Decoración ambiental opcional.

Nunca se debe perjudicar una prioridad superior para satisfacer una inferior.

# 9. INSTRUCCIÓN PARA INICIAR UNA CAMPAÑA

Al iniciar una campaña en un chat nuevo, esta guía debe consultarse explícitamente junto con el resto de documentación del sistema.

El hecho de que el archivo exista en GitHub no implica que ChatGPT lo consulte automáticamente.

Texto recomendado para el mensaje de inicio:

> Lee y aplica `SISTEMA/GUIA_VISUAL_NARRACION.md` junto con las reglas generales de la campaña. Utiliza exclusivamente los PNG originales del repositorio para representar personajes. Puedes utilizar imágenes externas como decoración de escenarios. Respeta las composiciones de uno, dos personajes simultáneos y dos personajes secuenciales. Aprovecha la altura de las imágenes antes de continuar a ancho completo. No controles a Kai.

---

# 10. NOTA TÉCNICA

Los ejemplos que utilizan `<row>` y `<box>` están pensados para la presentación de las respuestas en ChatGPT.

GitHub mostrará esos ejemplos como bloques de código Markdown. No se ejecutarán dentro de GitHub.

Las imágenes de personajes, en cambio, utilizan direcciones RAW de GitHub para que puedan mostrarse directamente en las respuestas de ChatGPT mediante sintaxis Markdown de imagen.
