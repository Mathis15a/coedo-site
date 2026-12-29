---
layout: default
title: "Page d'acceuil"
permalink: /
custom_css: /custom-assets/css/custom.css
---

<section class="hero">
  <div class="wrap hero-grid">
    <div class="hero-text">
      <h1>Un site web qui vous amène <span class="brush">des clients<svg aria-hidden="true" viewBox="0 0 300 18" preserveAspectRatio="none"><path d="M3 11C70 3 190 2 297 7C210 8 110 11 40 16" fill="none" stroke="#4F9CF9" stroke-width="6" stroke-linecap="round"/></svg></span></h1>
      <p class="hero-lead">Création de sites, référencement et relation client pour les entreprises d’Aix‑en‑Provence et d’ailleurs.</p>
      <div class="hero-actions">
        <button type="button" class="cta cta-light" data-cal-link="mathis-digital/30min" data-cal-namespace="30min" data-cal-config='{"layout":"month_view","theme":"auto"}'>Réserver mon audit gratuit</button>
        <a href="#realisations" class="cta cta-outline">Voir les réalisations</a>
      </div>
    </div>
    <div class="show">
      <div class="show-stage">
        <a class="show-slide on" id="site-rebornes" href="https://rebornes.fr/" target="_blank" rel="noopener" aria-label="Voir le site ReBornes">
          <img class="show-desktop" src="{{ site.baseurl }}/custom-assets/realisation-rebornes.webp" srcset="{{ site.baseurl }}/custom-assets/realisation-rebornes-800.webp 800w, {{ site.baseurl }}/custom-assets/realisation-rebornes.webp 1920w" sizes="(max-width: 900px) 88vw, 560px" width="1920" height="1200" fetchpriority="high" alt="Page d’accueil du site ReBornes">
          <img class="show-mobile" src="{{ site.baseurl }}/custom-assets/realisation-rebornes-mobile.webp" width="390" height="663" alt="">
        </a>
        <a class="show-slide" id="site-auc" href="https://www.aucmuaythaimma.fr/" target="_blank" rel="noopener" aria-label="Voir le site AUC Muay Thaï &amp; MMA">
          <img class="show-desktop" src="{{ site.baseurl }}/custom-assets/realisation-auc.webp" srcset="{{ site.baseurl }}/custom-assets/realisation-auc-800.webp 800w, {{ site.baseurl }}/custom-assets/realisation-auc.webp 1920w" sizes="(max-width: 900px) 88vw, 560px" width="1920" height="1200" loading="lazy" alt="Page d’accueil du site de l’AUC Muay Thaï et MMA">
          <img class="show-mobile" src="{{ site.baseurl }}/custom-assets/realisation-auc-mobile.webp" width="390" height="663" loading="lazy" alt="">
        </a>
      </div>
      <div class="show-tabs" role="group" aria-label="Choisir le site affiché">
        <button type="button" aria-pressed="true" data-site="site-rebornes">ReBornes</button>
        <button type="button" aria-pressed="false" data-site="site-auc">AUC Muay Thaï &amp; MMA</button>
      </div>
    </div>
  </div>
</section>

<section class="section" id="realisations">
  <div class="wrap">
    <h2>Nos réalisations</h2>
    <div class="works">
      <a class="work" href="https://rebornes.fr/" target="_blank" rel="noopener">
        <div class="work-frame"><img src="{{ site.baseurl }}/custom-assets/realisation-rebornes-800.webp" width="800" height="500" loading="lazy" alt=""></div>
        <h3>ReBornes</h3>
        <p>Site et simulateur d’aides, notre propre entreprise</p>
      </a>
      <a class="work" href="{{ site.baseurl }}{% for p in site.posts %}{% if p.url contains 'cas-client-AUC' %}{{ p.url | uri_escape }}{% endif %}{% endfor %}">
        <div class="work-frame"><img src="{{ site.baseurl }}/custom-assets/realisation-auc-800.webp" width="800" height="500" loading="lazy" alt=""></div>
        <h3>AUC Muay Thaï &amp; MMA</h3>
        <p>Site web du club, <span class="work-more">lire l’étude de cas</span></p>
      </a>
      <a class="work" href="https://www.instagram.com/lacalzoneria_aix/" target="_blank" rel="noopener">
        <div class="work-frame work-logo"><img src="{{ site.baseurl }}/custom-assets/Calzoneria.webp" width="290" height="290" loading="lazy" alt=""></div>
        <h3>La Calzoneria</h3>
        <p>Stratégie de communication et posts Instagram</p>
      </a>
    </div>
  </div>
</section>

<section class="section section-tint" id="offres">
  <div class="wrap offers">
    <h2>Trois façons de vous aider</h2>
    <div class="offers-list">
      <div class="offer" id="Web">
        <h3>Site web</h3>
        <div>
          <p>Vitrine, landing page ou e‑commerce, conçu sur mesure et pensé pour le mobile.</p>
          <a href="#Formulaire">Je crée mon site</a>
        </div>
      </div>
      <div class="offer" id="SEO">
        <h3>Référencement</h3>
        <div>
          <p>Technique, structure et contenu retravaillés pour que vos clients vous trouvent sur Google.</p>
          <a href="#Formulaire">Je booste ma visibilité</a>
        </div>
      </div>
      <div class="offer" id="CRM">
        <h3>Relation client</h3>
        <div>
          <p>Un CRM choisi et installé pour vous, avec les tâches répétitives automatisées.</p>
          <a href="#Formulaire">J’optimise mon suivi</a>
        </div>
      </div>
    </div>
  </div>
</section>

<section class="section" id="nos-clients">
  <div class="wrap">
    <h2>Ils en parlent</h2>
    <div class="quotes">
      <figure>
        <blockquote>« Nous avons fait confiance à Coedo pour le site web de notre club, et le rendu final est parfait ! »</blockquote>
        <figcaption><img src="{{ site.baseurl }}/custom-assets/AUC.webp" width="56" height="56" loading="lazy" alt=""><span><strong>Yannick B.</strong>Coach MMA</span></figcaption>
      </figure>
      <figure>
        <blockquote>« Nous avons mis en place une stratégie de communication ainsi qu’une série de posts Instagram, au top ! »</blockquote>
        <figcaption><img src="{{ site.baseurl }}/custom-assets/Calzoneria.webp" width="56" height="56" loading="lazy" alt=""><span><strong>Antonio P.</strong>Restauration</span></figcaption>
      </figure>
      <figure>
        <blockquote>« Mathis a fait preuve de belles compétences, notamment dans la création de contenus web et l’optimisation SEO. »</blockquote>
        <figcaption><img src="{{ site.baseurl }}/custom-assets/Logo-dagoma.webp" width="56" height="56" loading="lazy" alt=""><span><strong>Adrien D.</strong>Responsable marketing</span></figcaption>
      </figure>
    </div>
  </div>
</section>

<section class="section contact" id="Formulaire">
  <div class="wrap contact-grid">
    <div>
      <h2>À votre tour, parlons de votre projet</h2>
      <p>30 minutes pour faire le point, sans engagement.</p>
    </div>
    <form action="https://formspree.io/f/mvgkolqg" method="POST" class="contact-form">
      <div class="field"><label for="prenom">Prénom</label><input id="prenom" type="text" name="prenom" autocomplete="given-name" required></div>
      <div class="field"><label for="email">E‑mail</label><input id="email" type="email" name="email" autocomplete="email" required></div>
      <div class="field field-full"><label for="message">Votre projet</label><textarea id="message" name="message" rows="5" required></textarea></div>
      <button type="submit" class="cta cta-accent">Envoyer</button>
    </form>
  </div>
</section>

<script>
  (function () {
    const show = document.querySelector('.show');
    const tabs = [...show.querySelectorAll('.show-tabs button')];
    let timer;
    const select = (tab) => tabs.forEach((t) => {
      t.setAttribute('aria-pressed', t === tab);
      document.getElementById(t.dataset.site).classList.toggle('on', t === tab);
    });
    const stop = () => clearInterval(timer);
    // Défilement automatique, arrêté dès que le visiteur interagit
    if (!matchMedia('(prefers-reduced-motion: reduce)').matches) {
      timer = setInterval(() => select(tabs[(tabs.findIndex((t) => t.getAttribute('aria-pressed') === 'true') + 1) % tabs.length]), 5000);
    }
    tabs.forEach((t) => t.addEventListener('click', () => { stop(); select(t); }));
    ['pointerenter', 'focusin'].forEach((e) => show.addEventListener(e, stop));
  })();
</script>
