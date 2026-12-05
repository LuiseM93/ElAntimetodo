---
layout: default
title: "RETO Aprendiendo CHINO"
image: /assets/chino-reto.png
description: "Explico cómo aprender chino con el Antimétodo"
---

<style>
.article-header-image {
  width: 100%;
  max-width: 700px;
  height: auto;
  border-radius: 10px;
  margin: 1rem auto 2rem auto;
  display: block;
  border: 3px solid var(--light-purple-color);
  box-shadow: 0 6px 18px rgba(0,0,0,0.1);
}
.article-subtitle {
  font-size: 1.2em;
  color: var(--secondary-color);
}
.article-section-title {
  font-family: var(--font-primary);
  color: var(--secondary-color);
  font-size: 1.3em;
  margin-top: 2rem;
  margin-bottom: 1rem;
}
.stage-marker {
  display: flex;
  align-items: center;
  gap: 0.9rem;
  margin: 2.4rem 0 1.1rem;
  color: var(--primary-color);
  font-family: var(--font-primary);
  font-size: 1.2em;
  font-weight: 700;
}
.stage-marker::before,
.stage-marker::after {
  content: "";
  flex: 1;
  border-top: 1px dashed var(--light-purple-color);
}
.stage-marker span {
  padding: 0.35rem 0.8rem;
  border-radius: 5px;
  background: #f1eaf7;
}
.key-phrase {
  color: var(--primary-color);
  font-weight: 700;
}
.key-emphasis {
  color: var(--secondary-color);
  font-style: italic;
  font-weight: 600;
}
.article-list {
  list-style: none;
  padding-left: 0;
}
.article-list li {
  padding-left: 2em;
  position: relative;
  margin-bottom: 0.7em;
  font-size: 1.05em;
}
.article-list li::before {
  content: '▶';
  position: absolute;
  left: 0;
  color: var(--secondary-color);
  font-weight: bold;
}
.article-quote {
  position: relative;
  margin: 2rem 0;
  padding: 1.5rem 1.7rem;
  border: 1px solid var(--light-purple-color);
  border-top: 5px solid var(--secondary-color);
  border-radius: 10px;
  background: linear-gradient(145deg, #fff 0%, #f1eaf7 100%);
  box-shadow: 0 8px 20px rgba(74, 20, 140, 0.12);
  color: var(--primary-color);
  font-family: var(--font-primary);
  font-size: 1.16em;
  line-height: 1.65;
}
.article-quote p {
  margin: 0;
  color: var(--primary-color);
}
.article-quote cite {
  display: block;
  margin-top: 1rem;
  color: var(--secondary-color);
  font-size: 0.82em;
  font-style: normal;
  font-weight: 600;
  text-align: right;
}
.study-table-wrap {
  overflow-x: auto;
  margin: 1.5rem 0 0.5rem;
  border-radius: 8px;
  box-shadow: 0 3px 10px rgba(0,0,0,0.08);
}
.study-table {
  width: 100%;
  min-width: 560px;
  border-collapse: collapse;
  background: var(--card-background);
  text-align: left;
}
.study-table caption {
  padding: 1rem;
  background: var(--primary-color);
  color: #fff;
  font-family: var(--font-primary);
  font-weight: 600;
  text-align: left;
}
.study-table th,
.study-table td {
  padding: 0.85rem 1rem;
  border-bottom: 1px solid var(--grey-border-color);
}
.study-table th {
  color: var(--primary-color);
  font-family: var(--font-primary);
  background: #f1eaf7;
}
.study-table tbody tr:last-child td {
  border-bottom: 0;
}
.study-note {
  color: var(--text-light-color);
  font-size: 0.88em;
  text-align: center;
}
.resource-list {
  list-style: none;
  padding: 0;
}
.resource-list li {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.25rem 0.5rem;
  margin-bottom: 0.8rem;
}
.resource-list .btn {
  margin: 0.25rem 0.2rem;
}
.article-link-button {
  margin: 0.5rem 0 1.2rem;
  text-align: center;
}
.article-link-button .btn {
  max-width: 100%;
}
@media (max-width: 600px) {
  .article-quote {
    padding: 1.2rem;
    font-size: 1.05em;
  }
  .resource-list li {
    align-items: flex-start;
  }
}
</style>

<main class="content-wrapper">
  <section style="text-align: center;">
    <h1>RETO Aprendiendo CHINO</h1>
    <p class="article-subtitle">Aplicación de El Antimétodo al Chino</p>
  </section>

  <img src="{{ '/assets/chino-reto.png' | relative_url }}" alt="RETO Aprendiendo CHINO" class="article-header-image">

  <section>
    <p>El chino mandarín es percibido como uno de los idiomas más difíciles del mundo, según una muestra universitaria:</p>

    <div class="study-table-wrap">
      <table class="study-table">
        <caption>Muestra universitaria estadounidense:</caption>
        <thead>
          <tr>
            <th scope="col">Tiempo de estudio</th>
            <th scope="col">Hablar mandarín</th>
            <th scope="col">Escuchar mandarín</th>
          </tr>
        </thead>
        <tbody>
          <tr><td>1 año (2 semestres)</td><td>Novice High</td><td>Novice Low</td></tr>
          <tr><td>2 años (4 semestres)</td><td>Novice High</td><td>Novice Mid</td></tr>
          <tr><td>3 años (6 semestres)</td><td>Intermediate Mid</td><td>Intermediate Low</td></tr>
          <tr><td>4 años (8 semestres)</td><td>Intermediate Mid</td><td>Sin dato</td></tr>
        </tbody>
      </table>
    </div>
    <p class="study-note">Muestra de cuatro semestres: 68 evaluaciones orales y 64 auditivas.</p>

    <p>Los estudiantes luego de incluso después de 4 años seguían en NIVELES BÁSICOS EN ENTENDIMIENTO, SIGUE SONANDO ALIENÍGENA PARA ELLOS LUEGO DE 4 AÑOS, es el resultado de una metodología y desfasada en mi opinión</p>

    <blockquote class="article-quote">
      <p>“La competencia nativelike es el resultado del input procesado de manera inconsciente, que de otra manera se llama adquisición y es una capacidad biológica universal que cuyo funcionamiento es contrario al aprendizaje”</p>
      <cite>El Creador de El Antimétodo</cite>
    </blockquote>

    <h3 class="article-section-title">Definiciones rápidas:</h3>
    <ul class="article-list">
      <li><strong>Adquisición:</strong> proceso inconsciente de aprendizaje del idioma, que resulta en una capacidad natural, instintiva, y espontánea del idioma.</li>
      <li><strong>Aprendizaje:</strong> Proceso consciente de aprendizaje de idioma, que toma en cuenta la metodología del aprendizaje para conocimiento y habilidades comunes.</li>
    </ul>

    <h3 class="stage-marker"><span>Etapa 1</span></h3>
    <p>El Antimétodo original parte de 4 etapas, para aprender chino mandarín durante la <strong class="key-phrase">primera etapa</strong>, es decir máximo los primeros mes a dos meses, para esto utilizaré (como es común) un mazo de Anki de 1000 palabras más frecuentes de REFOLD, de chino simplificado, esto permitirá más adelante con las palabras en la memoria con la inmersión y repetición adquirir inconscientemente aquellas palabras, formando una bola de nieve de palabras que cada vez crecerá más, esto solamente será <em class="key-emphasis">un puente a la inmersión</em>.</p>

    <p>Así también durante mi experiencia me he percatado que existen posiblemente cosas que sean difíciles de adquirir mediante pura inmersión, podría ser debido a que teniendo un idioma nativo existan vicios o categorías fonéticas ya establecidas. Para un hispanohablante en un comienzo puede ser casi imposible distinguir tsu (つ) y su (す) en japonés con solamente oírlos, y probablemente después de muchísimas horas lo siga siendo, deduzco que sea posible que los vicios de la lengua materna crean fuertes categorías fonéticas, por lo consecuente creo así que la mejor manera de evitar esto sea aprendiendo levemente a diferenciar los nuevos sonidos fonéticos, así como aprender a reproducirlos.</p>

    <h4 class="article-section-title">En fin, utilizaré para la etapa 1:</h4>
    <ul class="resource-list">
      <li><span>1-. </span><a class="btn" href="https://refold.la/decks/buy/fundamental-vocabulary-to-learn-mandarin" target="_blank" rel="noopener noreferrer">Mazo 1000 palabras comunes Refold Chino tradicional</a></li>
      <li><span>2-. </span><a class="btn" href="https://prod.refold.la/decks/buy/mandarin-minimal-pairs-trainer" target="_blank" rel="noopener noreferrer">Entrenamiento tonos</a></li>
    </ul>
    <p>Durante alrededor de un mes, mes y medio.</p>

    <h3 class="stage-marker"><span>Etapa 2</span></h3>
    <p>Luego para etapa 2 adquirir el idioma comenzaré a consumir <strong class="key-phrase">contenido inmersión con subtítulos en chino simplificado</strong>:</p>
    <p><em class="key-emphasis">Algunos recursos</em></p>
    <ul class="article-list">
      <li>Contenido inmersión principiante: <a href="https://zenith-raincoat-5cf.notion.site/Beginner-Immersion-Content-fb77202d5abc4409988ac42069bdad8f" target="_blank" rel="noopener noreferrer">https://zenith-raincoat-5cf.notion.site/Beginner-Immersion-Content-fb77202d5abc4409988ac42069bdad8f</a></li>
      <li>Recursos mandarín en general: <a href="https://zenith-raincoat-5cf.notion.site/Refold-Mandarin-Resources-d54bfade358b4d0a88b5600acb99582b" target="_blank" rel="noopener noreferrer">https://zenith-raincoat-5cf.notion.site/Refold-Mandarin-Resources-d54bfade358b4d0a88b5600acb99582b</a></li>
    </ul>

    <p>Cabe recalcar que va a tomar tiempo, y como es común incluso en idiomas más fáciles al comienzo será muy difícil incluso entender contenido sencillo, pero con el tiempo simplemente <em class="key-emphasis">hará click</em> y se sentirá el progreso repentino, por la <strong class="key-phrase">constancia</strong>.</p>

    <h3 class="stage-marker"><span>Etapa 3</span></h3>
    <div class="article-link-button">
      <a class="btn btn-primary" href="{{ '/etapas' | relative_url }}">Para la tercera etapa simplemente removeré subtítulos</a>
    </div>

    <h3 class="stage-marker"><span>Etapa 4</span></h3>
    <p>Para la <strong class="key-phrase">última etapa</strong> o entre medios utilizaré HelloTalk o tándem para <em class="key-emphasis">hablar con personas</em>.</p>

    <h3 class="article-section-title">EXTRAS.</h3>
    <p>Videos sobre los TONOS</p>
    <p>Chino tonos</p>
    <ul class="article-list">
      <li><a href="https://www.youtube.com/watch?v=3wV8B4bx1lM&amp;t=236s" target="_blank" rel="noopener noreferrer">https://www.youtube.com/watch?v=3wV8B4bx1lM&amp;t=236s</a></li>
      <li><a href="https://www.youtube.com/watch?v=WFcNEyC98nw" target="_blank" rel="noopener noreferrer">https://www.youtube.com/watch?v=WFcNEyC98nw</a></li>
    </ul>

    <p>Que proviene de Proviene de un informe técnico oficial de ACTFL (American Council on the Teaching of Foreign Languages), publicado el 2 de mayo de 2023.</p>
    <p><strong>Referencia exacta:</strong></p>
    <p>Erwin Tschirner (2023). <em>Assessing Evidence of Validity and Reliability of the ACTFL Listening Proficiency Test (LPT)</em>. Technical Report 2023/2-PUB-2.</p>
    <p>Fuente original</p>
    <p><a href="https://www.actfl.org/uploads/files/general/Documents/assessments/acereports/LPT_Report_ACE_2023.pdf" target="_blank" rel="noopener noreferrer">Descargar informe PDF de ACTFL</a></p>
    <p><strong>Dónde encontrarlo:</strong> página impresa 51, <strong>Table 27: Mean Listening Proficiency Levels of Chinese, German, and Spanish Students at U.S. Colleges and Universities.</strong></p>
  </section>
</main>
