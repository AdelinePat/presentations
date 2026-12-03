---
theme: default
title: CoreLab LMS
titleTemplate: '%s · CoreLab LMS'
info: |
    Soutenance de projet — CoreLab LMS
    Bachelor Informatique, troisième année
author: Équipe CoreLab
highlighter: shiki
lineNumbers: false
drawings:
    persist: false
transition: slide-left
mdc: true
fonts:
    sans: Inter
    mono: JetBrains Mono
themeConfig:
    primary: '#0F6B78'
---

<style>
@import './style.css';
</style>

<!--
ORAL — Ouverture
Présenter CoreLab comme un LMS conçu pour organiser l'apprentissage par classes,
cours, leçons et évaluations. Annoncer le fil conducteur : produit, conception,
qualité et recul critique.
-->

<div class="cover">
  <div class="cover-kicker">PROJET DE FIN DE CYCLE · BACHELOR INFORMATIQUE</div>
  <div class="cover-mark">C<span>·</span>L</div>
  <h1>CoreLab <span>LMS</span></h1>
  <p class="cover-subtitle">La plateforme qui structure l’apprentissage,<br>du premier cours au suivi des résultats.</p>
  <div class="cover-rule"></div>
  <div class="cover-meta">
    <span>PRÉSENTATION DU PROJET</span>
    <span>ÉQUIPE CORELAB</span>
    <span>2026</span>
  </div>
  <div class="cover-orb orb-one"></div>
  <div class="cover-orb orb-two"></div>
</div>

---

# Le problème à résoudre

<div class="grid-2 mt-8">
  <div class="panel panel-light">
    <div class="eyebrow">CÔTÉ ENSEIGNANT</div>
    <h2 class="panel-title">Organiser</h2>
    <p>Créer des classes, distribuer les cours, publier les leçons au bon moment et évaluer les étudiants.</p>
    <div class="tag-row"><span>Classes</span><span>Contenus</span><span>Évaluations</span></div>
  </div>
  <div class="panel panel-dark">
    <div class="eyebrow">CÔTÉ ÉTUDIANT</div>
    <h2 class="panel-title">Progresser</h2>
    <p>Accéder aux contenus disponibles, passer les QCM et comprendre où l'on en est dans son parcours.</p>
    <div class="tag-row"><span>Leçons</span><span>Résultats</span><span>Progression</span></div>
  </div>
</div>

<div class="statement mt-8">Un même espace pour <strong>piloter</strong> l'apprentissage et <strong>rendre visible</strong> la progression.</div>

<!--
ORAL
Expliquer le double enjeu : donner aux administrateurs des outils de pilotage,
et offrir aux étudiants un parcours simple et compréhensible.
-->

---

# CoreLab en un regard

<div class="metric-grid">
  <div class="metric-card"><strong>2</strong><span>rôles principaux</span><small>Administrateur · Étudiant</small></div>
  <div class="metric-card"><strong>2</strong><span>bases de données</span><small>MySQL · MongoDB</small></div>
  <div class="metric-card"><strong>80%+</strong><span>coverage serveur</span><small>Tests unitaires et intégration</small></div>
  <div class="metric-card"><strong>1</strong><span>parcours pédagogique</span><small>Classe → cours → leçon → QCM</small></div>
</div>

<div class="callout mt-8">
  <span class="callout-label">EN UNE PHRASE</span>
  CoreLab permet à un administrateur de construire et planifier un parcours de formation, puis à chaque étudiant de le suivre et d'en mesurer les résultats.
</div>

<!--
ORAL
Le taux est supérieur à 80 % selon les mesures du projet. Ne pas annoncer une
valeur plus précise sans le rapport de couverture à jour.
-->

---

# L'équipe & les contributions

<div class="team-grid">
  <div class="team-card team-featured">
    <div class="team-index">01</div>
    <div class="team-role">ARCHITECTURE · BACKEND</div>
    <h2>Adeline</h2>
    <ul>
      <li>Décisions d'architecture et environnement Docker</li>
      <li>Authentification, utilisateurs et classes</li>
      <li>Cours, leçons, publications et progression</li>
      <li>Schémas API / OpenAPI et documentation Swagger</li>
    </ul>
  </div>
  <div class="team-card">
    <div class="team-index">02</div>
    <div class="team-role">UX · FRONTEND · ÉVALUATIONS</div>
    <h2>Mohamed</h2>
    <ul>
      <li>Wireframes</li>
      <li>Frontend React dans son intégralité</li>
      <li>Examens et tentatives</li>
      <li>Brouillons et duplication des leçons</li>
    </ul>
  </div>
  <div class="team-card team-muted">
    <div class="team-index">03</div>
    <div class="team-role">CONCEPTION INITIALE DE L'API</div>
    <h2>Robin</h2>
    <ul>
      <li>Première conception de l'API</li>
      <li>A quitté la formation à la fin de la première semaine</li>
    </ul>
    <div class="small-note">Le projet a ensuite été poursuivi à deux.</div>
  </div>
</div>

<!--
ORAL
Rester factuel et bienveillant sur le départ du troisième membre. Préciser que
la répartition décrit les contributions principales, pas nécessairement chaque
échange ou décision collective.
-->

---

# Le parcours pédagogique

<div class="journey">
  <div class="journey-step"><b>01</b><strong>Classe</strong><span>Les étudiants sont regroupés.</span></div>
  <div class="journey-arrow">→</div>
  <div class="journey-step"><b>02</b><strong>Cours</strong><span>Un cours est attribué à la classe.</span></div>
  <div class="journey-arrow">→</div>
  <div class="journey-step"><b>03</b><strong>Leçon</strong><span>Le contenu devient disponible à sa date.</span></div>
  <div class="journey-arrow">→</div>
  <div class="journey-step journey-highlight"><b>04</b><strong>QCM</strong><span>L'étudiant vérifie ses acquis.</span></div>
</div>

<div class="split-note mt-8">
  <div><span class="eyebrow">RÈGLE DE PROGRESSION</span><p>Une leçon est accessible si sa date de publication est atteinte et si le QCM précédent a été réussi.</p></div>
  <div><span class="eyebrow">SUIVI</span><p>Les tentatives et les résultats sont conservés pour suivre la progression dans le temps.</p></div>
</div>

<!--
ORAL
Insister sur la logique métier : la date de publication est définie par classe,
et la progression peut également dépendre de la réussite de l'évaluation précédente.
-->

---

# Côté administrateur

<div class="feature-layout">
  <div>
    <div class="eyebrow">CONFIGURER · PUBLIER · PILOTER</div>
    <h2 class="big-statement">Le contrôle<br>du parcours.</h2>
    <p class="muted-copy">L'administrateur organise les groupes, les contenus et le rythme d'apprentissage.</p>
  </div>
  <div class="feature-list">
    <div><b>01</b><span><strong>Gérer les utilisateurs</strong><small>Importer des utilisateurs (CSV), des leçons (HTML) et des examens (CSV) ; inviter ou renvoyer un lien.</small></span></div>
    <div><b>02</b><span><strong>Organiser les classes</strong><small>Créer, renommer, ajouter ou déplacer des étudiants.</small></span></div>
    <div><b>03</b><span><strong>Construire les cours</strong><small>Créer des cours, ajouter des leçons et des examens.</small></span></div>
    <div><b>04</b><span><strong>Planifier et évaluer</strong><small>Définir une date par classe et un seuil de réussite par examen.</small></span></div>
    <div><b>05</b><span><strong>Suivre les résultats</strong><small>Consulter la progression d'une classe ou d'un étudiant.</small></span></div>
  </div>
</div>

---

# Importer & inviter, sans mot de passe par défaut

<div class="eyebrow">UN PARCOURS DE PREMIÈRE CONNEXION PLUS SÛR</div>

```mermaid
flowchart LR
  A["Import CSV"] --> B["Validation"]
  B --> C["Création des comptes"]
  C --> D["Jeton d'invitation"]
  D --> E["Email avec lien"]
  E --> F["Choix du mot de passe"]
  F --> G["Compte activé"]
  classDef start fill:#0F6B78,color:#fff,stroke:#0F6B78
  classDef secure fill:#00A683,color:#fff,stroke:#00A683
  class A,G start
  class D,E,F secure
```

<div class="grid-2 mt-5">
  <div class="mini-panel">
    <strong>Format CSV</strong>
    <code>lastname;firstname;email;dateOfBirth;role</code>
    <p class="muted-copy">Le rôle est facultatif.</p>
  </div>
  <div class="mini-panel mini-panel-accent">
    <strong>Le principe</strong>
    <p>Un secret aléatoire est généré côté serveur. L'utilisateur reçoit un lien d'invitation à usage unique et choisit lui-même son mot de passe.</p>
  </div>
</div>

<!--
ORAL
Le mot de passe aléatoire initial n'est jamais communiqué. Le lien contient un
token temporaire. La base conserve son hash, pas sa valeur en clair.
Le schéma de séquence détaillé peut être montré en annexe si le jury le demande.
-->

---

# Côté étudiant

<div class="rc-row">
  <div class="rc-win">
    <div class="rc-bar"><i></i><i></i><i></i><span>/courses</span></div>
    <div class="rc-nav"><b>CORELAB</b><span class="on">My courses</span><span>My grades</span><span>Notifications <em>2</em></span><span class="rc-user">Camille Martin</span></div>
    <div class="rc-page">
      <h3>Welcome back, Camille</h3>
      <p class="rc-sub">Here is where you are in your courses.</p>
      <div class="rc-cards">
        <div class="rc-card">
          <div class="rc-banner">Fondamentaux</div>
          <h4>Fondamentaux</h4>
          <div class="rc-track"><i style="width:25%"></i></div>
          <p class="rc-mut">25 % · 1 of 4 lessons completed</p>
          <p><b>Next:</b> Variables et types</p>
          <div class="rc-btn">Continue</div>
        </div>
        <div class="rc-card">
          <div class="rc-banner">Architecture logicielle</div>
          <h4>Architecture logicielle</h4>
          <div class="rc-track"><i style="width:50%"></i></div>
          <p class="rc-mut">50 % · 2 of 4 lessons completed</p>
          <p class="rc-warn"><b>Step failed:</b> Les API REST (best 2/5)</p>
          <div class="rc-btn">Retry the step</div>
        </div>
      </div>
    </div>
  </div>
  <div class="rc-win">
    <div class="rc-bar"><i></i><i></i><i></i><span>/courses/1</span></div>
    <div class="rc-nav"><b>CORELAB</b><span class="on">My courses</span><span>My grades</span><span>Notifications</span><span class="rc-user">Camille Martin</span></div>
    <div class="rc-page">
      <p class="rc-crumb"><u>My courses</u> / Fondamentaux</p>
      <div class="rc-card rc-head">
        <h3>Fondamentaux</h3>
        <div class="rc-track"><i style="width:25%"></i></div>
        <p class="rc-mut">25 % · 1 of 4 lessons completed</p>
      </div>
      <div class="rc-lesson"><span class="rc-num done">1</span><div><b>Introduction</b><small>Best MCQ score: 4/5 points · 2 attempt(s)</small></div><span class="rc-badge b-pass">Passed</span><span class="rc-act">Review lesson</span></div>
      <div class="rc-lesson"><span class="rc-num">2</span><div><b>Variables et types</b><small>MCQ not taken yet</small></div><span class="rc-badge b-avail">Available</span><span class="rc-act p">Start lesson</span></div>
      <div class="rc-lesson"><span class="rc-num">3</span><div><b>Fonctions</b><small>Opens on 12 Jan 2027</small></div><span class="rc-badge b-sched">Scheduled</span><span class="rc-act off">Locked</span></div>
      <div class="rc-lesson"><span class="rc-num">4</span><div><b>Structures de données</b><small>Pass the MCQ of the lesson before to open it</small></div><span class="rc-badge b-lock">Locked</span><span class="rc-act off">Locked</span></div>
    </div>
  </div>
</div>

<div class="three-points mt-4">
  <div><b>01</b>Où j'en suis : progression et prochaine action par cours</div>
  <div><b>02</b>Quoi faire : leçons avec 6 statuts (réussie, échouée, lue, disponible, planifiée, verrouillée)</div>
  <div><b>03</b>Mesurer : QCM, My grades et notifications en direct</div>
</div>

<div class="footnote mt-3">Écrans reconstitués à partir des composants réels du client (données d'exemple).</div>

<!--
ORAL
Les deux écrans reprennent la vraie interface (libellés en anglais comme dans l'application).
Gauche : l'accueil étudiant. Chaque carte affiche la progression et UNE action :
"Continue", "Retry the step" si le dernier QCM est échoué, ou la date de la prochaine leçon.
Droite : la page d'un cours. Les statuts sont calculés côté client uniquement pour l'affichage ;
le serveur revérifie les règles à l'ouverture d'une leçon.
Précision : une leçon sans QCM ne bloque pas la suivante, et l'étudiant la marque "as read".
Les QCM sont repassables sans limite (limite connue, voir slide des limites).
Les notifications (badge orange) arrivent par WebSocket, pour les étudiants uniquement.
Idéal : remplacer par de vraies captures avant la soutenance.
-->

<style>
.rc-row{display:grid;grid-template-columns:1fr 1fr;gap:16px;margin-top:10px}
.rc-win{background:#f8fafc;border:1px solid #cbd5e1;border-radius:10px;overflow:hidden;box-shadow:0 8px 24px rgba(15,107,120,.14);font-size:11px;line-height:1.3;color:#0f172a;text-align:left}
.rc-win p,.rc-win h3,.rc-win h4{margin:0}
.rc-bar{display:flex;gap:5px;align-items:center;padding:5px 10px;background:#e2e8f0;font-size:9px;color:#64748b}
.rc-bar i{display:block;width:7px;height:7px;border-radius:50%;background:#94a3b8}
.rc-bar span{margin-left:8px;font-family:monospace}
.rc-nav{display:flex;gap:3px;align-items:center;background:#fff;border-bottom:1px solid #e2e8f0;padding:5px 9px;font-size:9.5px;font-weight:500}
.rc-nav b{color:#0F6B78;letter-spacing:.06em;font-size:11px;margin-right:6px}
.rc-nav span{padding:3px 7px;border-radius:5px;color:#334155;white-space:nowrap}
.rc-nav span.on{background:#0F6B78;color:#fff}
.rc-nav span.rc-user{margin-left:auto;padding:0;color:#475569;font-weight:400}
.rc-nav em{font-style:normal;background:#FE8E3D;color:#0f172a;border-radius:99px;padding:0 5px;font-size:8.5px;font-weight:700;margin-left:3px}
.rc-page{padding:9px 11px;height:238px;display:flex;flex-direction:column;gap:6px}
.rc-page h3{font-size:14px;font-weight:600}
.rc-sub{color:#475569;font-size:10px}
.rc-cards{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:2px}
.rc-card{background:#fff;border:1px solid #e2e8f0;border-radius:8px;padding:8px;display:flex;flex-direction:column;gap:5px}
.rc-head{gap:4px}
.rc-banner{height:30px;background:#0F6B78;color:#fff;border-radius:5px;padding:4px 7px;display:flex;align-items:flex-end;font-weight:600;font-size:10px}
.rc-card h4{font-size:11.5px;font-weight:600}
.rc-track{height:6px;border-radius:99px;background:#e2e8f0;overflow:hidden}
.rc-track i{display:block;height:100%;background:#00A683;border-radius:99px}
.rc-mut{color:#475569;font-size:9.5px}
.rc-warn{border:1px solid #FE8E3D;background:rgba(254,142,61,.15);border-radius:5px;padding:3px 5px;font-size:9.5px}
.rc-btn{border:1px solid #94a3b8;border-radius:5px;padding:4px;text-align:center;font-weight:500;margin-top:auto;font-size:10px}
.rc-crumb{font-size:9.5px;color:#475569}
.rc-lesson{display:flex;align-items:center;gap:7px;background:#fff;border:1px solid #e2e8f0;border-radius:7px;padding:5px 8px}
.rc-lesson>div{flex:1;min-width:0}
.rc-lesson b{display:block;font-size:10.5px;font-weight:600}
.rc-lesson small{display:block;font-size:8.5px;color:#475569}
.rc-num{display:flex;align-items:center;justify-content:center;width:20px;height:20px;border-radius:50%;border:1px solid #94a3b8;font-size:10px;font-weight:600;flex:none}
.rc-num.done{background:#0F6B78;border-color:#0F6B78;color:#fff}
.rc-badge{border:1px solid;border-radius:99px;padding:1px 7px;font-size:8.5px;font-weight:500;white-space:nowrap}
.b-pass{background:rgba(0,166,131,.15);color:#064e3b;border-color:#00A683}
.b-avail{background:rgba(149,225,239,.3);color:#0f172a;border-color:#95E1EF}
.b-sched{background:rgba(238,232,169,.5);color:#1e293b;border-color:#EEE8A9}
.b-lock{background:#f1f5f9;color:#475569;border-color:#cbd5e1}
.rc-act{width:62px;text-align:center;border:1px solid #94a3b8;border-radius:5px;padding:3px 0;font-size:8.5px;font-weight:500;flex:none}
.rc-act.p{background:#0F6B78;border-color:#0F6B78;color:#fff}
.rc-act.off{border-color:#cbd5e1;color:#64748b}
</style>

---

# Leçons : rédiger, préparer, publier

<div class="rc-edgrid">
  <div class="rc-win">
    <div class="rc-bar"><i></i><i></i><i></i><span>/admin/courses/1/lessons/1</span></div>
    <div class="rc-ed-head">Edit the content</div>
    <div class="rc-info">Your changes are kept as a draft: the students see them only after “Publish”.</div>
    <div class="rc-tb">
      <span class="t">↶</span><span class="t">↷</span><i class="rc-sep"></i>
      <span class="t">H1</span><span class="t a">H2</span><span class="t">H3</span><i class="rc-sep"></i>
      <span class="t"><b>B</b></span><span class="t"><em>I</em></span><span class="t"><u>U</u></span><span class="t"><s>S</s></span><span class="t">&lt;&gt;</span><span class="t">🔗</span><i class="rc-sep"></i>
      <span class="rc-sw">Text color <i style="background:#dc2626"></i><i style="background:#ea580c"></i><i style="background:#16a34a"></i><i style="background:#2563eb"></i><i style="background:#9333ea"></i><i style="background:#6b7280"></i></span><i class="rc-sep"></i>
      <span class="rc-sw">Highlight <i style="background:#fef08a"></i><i style="background:#bbf7d0"></i><i style="background:#bfdbfe"></i><i style="background:#fbcfe8"></i><i style="background:#fed7aa"></i></span><i class="rc-sep"></i>
      <span class="t">• List</span><span class="t">1. List</span><span class="t">{ }</span><i class="rc-sep"></i>
      <span class="t">Image</span><span class="t">Video</span><span class="t">Embed</span><span class="t">Table</span>
    </div>
    <div class="rc-paper">
      <h2>Comprendre les bases</h2>
      <p>Une variable associe un <b>nom</b> à une valeur. <mark>Retenir : le type détermine les opérations possibles.</mark></p>
      <p class="rc-slash">/ta<span class="rc-caret"></span></p>
      <div class="rc-menu"><b>Table</b><small>A 3 × 3 table with a header row</small></div>
    </div>
    <div class="rc-foot">
      <span class="rc-save">Draft saved at 14:32.</span>
      <span class="rc-b p">Publish</span><span class="rc-b">Discard draft</span><span class="rc-b">Close</span>
    </div>
  </div>
  <div class="rc-copy">
    <div class="eyebrow">TIPTAP · BROUILLONS · DUPLICATION</div>
    <h2 class="big-statement">Le contenu<br>reste vivant.</h2>
    <ul class="check-list">
      <li>Éditeur riche TipTap : titres, listes, code, tableaux, images, couleurs</li>
      <li>Menu « / » pour insérer un bloc</li>
      <li>Brouillon sauvegardé 2 s après la dernière frappe</li>
      <li>Aperçu avant publication ; les étudiants ne voient que la version publiée</li>
      <li>Duplication d'une leçon avec son QCM actuel</li>
    </ul>
  </div>
</div>
 
<!--
ORAL
La maquette reprend la vraie barre d'outils de l'éditeur : annuler/rétablir, H1-H3,
gras/italique/souligné/barré/code/lien, couleurs de texte et de surlignage, listes,
bloc de code, image, vidéo, embed, tableau. Le menu "/" filtre les blocs
(ici "/ta" propose Table).
L'étudiant ne voit que la version publiée. Sur la page admin, un bandeau signale
qu'un brouillon est en attente ("Continue the draft").
La sauvegarde automatique intervient 2 secondes après la dernière frappe ; "Close"
envoie immédiatement les changements en attente.
"Publish" envoie tout le contenu avec la version de départ : si quelqu'un a publié
entre-temps, le serveur refuse (409) et l'admin doit écarter son brouillon.
Les vidéos, embeds et blocs conservés à l'import sont des boîtes grises : déplaçables
ou supprimables, pas modifiables.
Duplication : la copie reçoit le contenu et le QCM actuel, titrée "(copy)" et placée
en dernier dans le cours choisi ; les dates de publication et les résultats ne sont
pas copiés.
-->
 
<style>
.rc-edgrid{display:grid;grid-template-columns:1.3fr 1fr;gap:28px;align-items:center;margin-top:14px}
.rc-win{background:#f8fafc;border:1px solid #cbd5e1;border-radius:10px;overflow:hidden;box-shadow:0 8px 24px rgba(15,107,120,.14);font-size:11px;line-height:1.35;color:#0f172a;text-align:left}
.rc-win p,.rc-win h2{margin:0}
.rc-bar{display:flex;gap:5px;align-items:center;padding:5px 10px;background:#e2e8f0;font-size:9px;color:#64748b}
.rc-bar i{display:block;width:7px;height:7px;border-radius:50%;background:#94a3b8}
.rc-bar span{margin-left:8px;font-family:monospace}
.rc-ed-head{background:#fff;padding:8px 12px 2px;font-size:13px;font-weight:600}
.rc-info{background:#fff;padding:0 12px 8px}
.rc-info{font-size:9.5px;color:#334155}
.rc-tb{display:flex;flex-wrap:wrap;align-items:center;gap:1px;background:#f8fafc;border-top:1px solid #e2e8f0;border-bottom:1px solid #e2e8f0;padding:4px 6px;font-size:10px}
.rc-tb .t{min-width:18px;padding:2px 5px;border-radius:4px;text-align:center;color:#1e293b}
.rc-tb .t.a{background:#0F6B78;color:#fff}
.rc-sep{display:block;width:1px;height:14px;background:#cbd5e1;margin:0 4px}
.rc-sw{display:inline-flex;gap:2px;align-items:center;font-size:8px;color:#64748b}
.rc-sw i{display:block;width:10px;height:10px;border-radius:2px;border:1px solid #cbd5e1}
.rc-paper{position:relative;background:#fff;padding:10px 14px;height:128px;display:flex;flex-direction:column;gap:7px}
.rc-paper h2{font-size:15px;font-weight:600}
.rc-paper p{font-size:10.5px}
.rc-paper mark{background:#fef08a;color:inherit;border-radius:2px;padding:0 2px}
.rc-slash{color:#334155}
.rc-caret{display:inline-block;width:1px;height:11px;background:#0F6B78;margin-left:1px;vertical-align:middle}
.rc-menu{position:absolute;left:14px;bottom:10px;width:190px;background:#fff;border:1px solid #cbd5e1;border-radius:6px;box-shadow:0 6px 16px rgba(15,23,42,.18);padding:5px 8px;background:#eaf8fb}
.rc-menu b{display:block;font-size:10px}
.rc-menu small{display:block;font-size:8.5px;color:#475569}
.rc-foot{display:flex;align-items:center;gap:6px;padding:7px 12px;border-top:1px solid #e2e8f0;background:#fff}
.rc-save{margin-right:auto;font-size:9.5px;color:#475569}
.rc-b{border:1px solid #94a3b8;border-radius:5px;padding:4px 9px;font-size:9.5px;font-weight:500;background:#fff}
.rc-b.p{background:#0F6B78;border-color:#0F6B78;color:#fff}
</style>

<!--
ORAL
Point important : l'étudiant ne voit que la version publiée. Les brouillons restent
du côté administrateur. La sauvegarde automatique intervient après une pause de
deux secondes. La publication protège contre l'écrasement d'une version modifiée
entre-temps grâce à un contrôle de version.
-->

---

# Une stack cohérente, deux stockages complémentaires

<div class="stack-columns">
  <div class="stack-col stack-back">
    <div class="stack-label">BACKEND</div>
    <h2>Node.js<br>+ TypeScript</h2>
    <div class="stack-chip">Fastify · REST API</div>
    <div class="stack-chip">Zod · validation</div>
    <div class="stack-chip">Swagger / OpenAPI</div>
    <div class="stack-chip">WebSocket</div>
  </div>
  <div class="stack-col stack-front">
    <div class="stack-label">FRONTEND</div>
    <h2>React<br>+ TypeScript</h2>
    <div class="stack-chip">Vite · build</div>
    <div class="stack-chip">Tailwind CSS</div>
    <div class="stack-chip">TanStack Query</div>
    <div class="stack-chip">React Router · Hook Form</div>
  </div>
  <div class="stack-col stack-data">
    <div class="stack-label">DONNÉES & OUTILS</div>
    <h2>Deux bases<br>spécialisées</h2>
    <div class="stack-chip">MySQL · données relationnelles</div>
    <div class="stack-chip">MongoDB · contenus de leçons</div>
    <div class="stack-chip">Docker Compose</div>
    <div class="stack-chip">Vitest · Testing Library</div>
  </div>
</div>

<div class="footnote mt-5">Les versions exactes des dépendances sont définies dans les package.json du client et du serveur.</div>

---

# Architecture serveur : une responsabilité par couche

<div class="arch-layout">
  <div>
    <div class="eyebrow">DANS CHAQUE MODULE · SENS UNIQUE</div>
    <div class="arch-chain">
      <div><b>Routes</b><span>Contrat HTTP, schémas Zod, documentation OpenAPI</span></div>
      <div><b>Services</b><span>Règles métier et orchestration</span></div>
      <div><b>Repositories</b><span>Requêtes MySQL et MongoDB</span></div>
      <div><b>Mappers</b><span>Lignes de base → objets de l'API</span></div>
    </div>
    <div class="architecture-caption">
      <div><b>Avant les modules</b><span>Plugins Fastify, JWT, cookies, middleware d'authentification et de rôle</span></div>
      <div><b>Temps réel</b><span>WebSocket et notification-hub, alimentés par le notifier de leçons (60 s)</span></div>
      <div><b>E-mails</b><span>Interface Mailer, SMTP derrière (Mailpit en dev)</span></div>
    </div>
  </div>
  <ZoomImage src="https://raw.githubusercontent.com/AdelinePat/corelab/refs/heads/main/docs/architecture/server-architecture-diagram.png" alt="Architecture du serveur Fastify" height="385px" />
</div>

<!--
ORAL
Le schéma complet est à droite : cliquer dessus l'ouvre en grand (Esc pour fermer,
"Open in a new tab" pour le voir dans un onglet).
Lire le schéma de haut en bas : le client appelle /api/* ou ouvre un WebSocket ;
les plugins Fastify préparent la requête ; le middleware vérifie le token et le rôle ;
puis chaque module (courses, lessons, classes, progress, exams, users, auth,
notifications) suit la même chaîne routes → service → repository → mapper.
Les services s'appuient sur des outils partagés (erreurs, imports CSV, conversion
HTML → blocs, configuration). Les repositories parlent à MySQL et MongoDB.
Le Mailer est une interface : seule l'implémentation nodemailer parle SMTP.
-->

<style>
.arch-layout { display:grid; grid-template-columns:1fr auto; gap:34px; align-items:center; margin-top:8px; }
.arch-chain { display:flex; flex-direction:column; gap:8px; margin:12px 0 16px; }
.arch-chain > div { display:flex; align-items:baseline; gap:14px; background:white; border:1px solid #E1E9E6; border-left:4px solid var(--jade); border-radius:10px; padding:9px 14px; }
.arch-chain > div:nth-child(1) { border-left-color:var(--ocean); }
.arch-chain b { flex:0 0 105px; color:var(--ocean); font-size:14px; }
.arch-chain span { color:var(--muted); font-size:12px; }
</style>

---

# Pourquoi MySQL ET MongoDB ?

<div class="db-compare">
  <div class="db-card">
    <div class="db-head">
      <div class="db-symbol">SQL</div>
      <div><h2>MySQL</h2><p class="db-purpose">Les relations et les transactions</p></div>
    </div>
    <ul>
      <li>Utilisateurs et rôles</li>
      <li>Classes et inscriptions</li>
      <li>Cours, leçons et examens</li>
      <li>Tentatives, réponses et progression</li>
      <li>Tokens de session et de mot de passe</li>
    </ul>
    <div class="db-footer">STRUCTURE RELATIONNELLE</div>
  </div>
  <div class="db-card db-card-mongo">
    <div class="db-head">
      <div class="db-symbol">JSON</div>
      <div><h2>MongoDB</h2><p class="db-purpose">Le contenu éditorial flexible</p></div>
    </div>
    <ul>
      <li>Contenu publié des leçons</li>
      <li>Brouillons de leçons</li>
      <li>Blocs de contenu versionnés</li>
      <li>Documents liés par lessonId</li>
    </ul>
    <div class="db-footer">DOCUMENTS FLEXIBLES</div>
  </div>
</div>

<div class="statement mt-4">Chaque base est utilisée pour ce qu'elle sait bien faire : <strong>relations et intégrité</strong> d'un côté, <strong>contenu structuré et évolutif</strong> de l'autre.</div>

<style>
.db-compare { margin-top:12px; gap:16px; }
.db-card { padding:16px 22px; }
.db-head { display:flex; align-items:center; gap:14px; }
.db-card h2 { font-size:1.5rem; margin:0; line-height:1.1; }
.db-purpose { margin:2px 0 0; }
.db-card ul { margin:12px 0 0; font-size:12.5px; line-height:1.35; }
.db-card li { margin:3px 0; }
.db-footer { margin-top:10px; padding-top:8px; }
.statement { font-size:1rem; padding:10px 16px; }
</style>

---

# Le contrat API : une seule source de vérité

<div class="api-flow">
  <div class="api-box"><span>01</span><b>Schémas Zod</b><small>Validation des entrées</small></div>
  <div class="api-arrow">→</div>
  <div class="api-box api-box-highlight"><span>02</span><b>OpenAPI</b><small>Documentation Swagger</small></div>
  <div class="api-arrow">→</div>
  <div class="api-box"><span>03</span><b>Types client</b><small>Générés depuis l'API</small></div>
</div>

<div class="api-benefits">
  <div><b>Moins de duplication</b><p>Le contrat n'est pas réécrit manuellement dans le frontend.</p></div>
  <div><b>Moins d'écarts</b><p>Les types client suivent la description de l'API.</p></div>
  <div><b>Meilleure collaboration</b><p>Frontend et backend partagent une référence documentée.</p></div>
</div>

<div class="callout mt-6"><span class="callout-label">À RETENIR</span>Les schémas Zod servent à valider les requêtes et alimentent la documentation OpenAPI. Les types du client sont générés à partir de cette documentation.</div>

---

# Architecture client

<div class="arch-layout">
  <div>
    <div class="eyebrow">DANS CHAQUE FEATURE · DU HAUT VERS LE BAS</div>
    <div class="arch-chain">
      <div><b>Pages</b><span>Affichage (.tsx), logique pure isolée dans helpers.ts</span></div>
      <div><b>Hooks</b><span>useQuery / useMutation : cache TanStack Query</span></div>
      <div><b>*-api.ts</b><span>Un appel HTTP par fonction, types générés depuis OpenAPI</span></div>
      <div><b>api-client</b><span>Token en mémoire, refresh partagé, erreurs ApiError</span></div>
      <div><b>Serveur</b><span>Fastify : /api/* et WebSocket de notifications</span></div>
    </div>
    <div class="architecture-caption">
      <div><b>Accès</b><span>Router, guards (auth, rôle) et layout selon le rôle</span></div>
      <div><b>Providers</b><span>Query, Auth et Notifications (WebSocket + Toaster)</span></div>
      <div><b>Éditeur</b><span>TipTap ⇄ blocs de leçon, brouillon sauvegardé après 2 s</span></div>
    </div>
  </div>
  <ZoomImage src="https://raw.githubusercontent.com/AdelinePat/corelab/refs/heads/main/docs/architecture/client-architecture-diagram.png" alt="Architecture du client React" height="360px" />
</div>

<div class="footnote mt-3">Les guards React contrôlent l'accès à l'affichage. Le serveur reste responsable de l'authentification et des autorisations.</div>

<!--
ORAL (annexe : à montrer seulement si le jury le demande)
Cliquer sur le schéma pour l'ouvrir en grand.
Le routeur décide quel écran correspond à quelle URL ; les guards (RequireAuth,
RequireRole, PublicOnly) redirigent selon la session et le rôle, et le layout affiche
le menu de l'administrateur ou de l'étudiant. Les pages publiques sont /login,
/forgot-password et /set-password (le lien de l'e-mail, avec le token).
Chaque feature suit la même chaîne : une page affiche, un hook TanStack Query charge
ou modifie les données, un fichier *-api.ts fait un appel HTTP, et tout passe par
lib/api-client : token d'accès en mémoire, refresh partagé via le cookie httpOnly,
erreurs normalisées en ApiError. Les types des réponses sont générés depuis OpenAPI.
Les providers entourent l'application : cache de requêtes, session, notifications.
Le détail de l'éditeur de leçons (RichTextEditor, tiptap-convert, autosave) est à part.
-->

<style>
.arch-layout { display:grid; grid-template-columns:1fr auto; gap:34px; align-items:center; margin-top:8px; }
.arch-chain { display:flex; flex-direction:column; gap:6px; margin:10px 0 14px; }
.arch-chain > div { display:flex; align-items:baseline; gap:14px; background:white; border:1px solid #E1E9E6; border-left:4px solid var(--jade); border-radius:10px; padding:6px 14px; }
.arch-chain > div:first-child { border-left-color:var(--ocean); }
.arch-chain > div:last-child { border-left-color:var(--tangerine); }
.arch-chain b { flex:0 0 95px; color:var(--ocean); font-size:13px; }
.arch-chain span { color:var(--muted); font-size:11.5px; }
</style>

---

# Sécurité : plusieurs couches de protection

<div class="security-grid">
  <div class="security-item"><div class="security-icon">01</div><b>Mots de passe</b><p>Hachage Argon2, conçu pour rendre les attaques par force brute plus coûteuses.</p></div>
  <div class="security-item"><div class="security-icon">02</div><b>Authentification</b><p>JWT d'accès à durée de vie courte, conservé en mémoire côté client.</p></div>
  <div class="security-item"><div class="security-icon">03</div><b>Sessions</b><p>Refresh token dans un cookie httpOnly ; seule son empreinte SHA-256 est stockée en base.</p></div>
  <div class="security-item"><div class="security-icon">04</div><b>Autorisations</b><p>Vérification du token et du rôle côté serveur à chaque requête protégée.</p></div>
  <div class="security-item"><div class="security-icon">05</div><b>Invitations</b><p>Tokens hachés, temporaires, à usage unique et séparés des tokens de session.</p></div>
  <div class="security-item"><div class="security-icon">06</div><b>Validation</b><p>Schémas Zod pour contrôler les données reçues par l'API.</p></div>
</div>

<!--
ORAL
Ne pas dire que les guards React sécurisent les données : ils contrôlent l'affichage.
La véritable autorisation est faite côté serveur. Expliquer le couple access token /
refresh token et le stockage hashé des refresh tokens.
-->

---

# Un flux d'invitation pensé pour limiter les risques

```mermaid
sequenceDiagram
  autonumber
  actor Admin
  participant API as API Fastify
  participant DB as MySQL
  participant Mail as Mailer
  actor Student as Étudiant

  Admin->>API: Import CSV
  API->>DB: Crée les utilisateurs
  API->>DB: Stocke le hash du token
  API->>Mail: Envoie le lien d'invitation
  Mail-->>Student: Email avec lien temporaire
  Student->>API: Définit son mot de passe
  API->>DB: Vérifie et consomme le token
  API->>DB: Enregistre le hash Argon2
  API-->>Student: Session ouverte
```

<div class="security-foot">
  <div><b>Token en clair</b><span>Uniquement dans le lien envoyé par email.</span></div>
  <div><b>Token en base</b><span>Empreinte hashée, expiration et date d'utilisation.</span></div>
  <div><b>Usage unique</b><span>La consommation est vérifiée atomiquement en base.</span></div>
</div>

---

# Qualité : tester le comportement ET les intégrations

<div class="testing-layout">
  <div class="coverage-card">
    <div class="coverage-number">80<span>%+</span></div>
    <div class="coverage-label">COVERAGE SERVEUR</div>
    <div class="coverage-bar"><i></i></div>
    <p>Couverture supérieure à 80 % selon le rapport du projet. Barre indicative.</p>
  </div>
  <div class="testing-types">
    <div class="testing-type">
      <div class="testing-badge">UNIT</div>
      <div><b>Tests unitaires</b><p>Services testés avec des mocks pour vérifier les règles métier et les cas limites, sans dépendre des bases.</p></div>
    </div>
    <div class="testing-type">
      <div class="testing-badge testing-badge-alt">DB</div>
      <div><b>Tests d'intégration</b><p>Vérification des comportements réels des repositories et des appels aux bases MySQL / MongoDB.</p></div>
    </div>
    <div class="testing-type">
      <div class="testing-badge testing-badge-soft">UI</div>
      <div><b>Tests client</b><p>Vitest et Testing Library pour les tests du frontend.</p></div>
    </div>
  </div>
</div>

<div class="callout mt-5"><span class="callout-label">NOTRE APPROCHE</span>Isoler la logique pour tester les comportements rapidement, puis vérifier séparément que la persistance fonctionne réellement.</div>

<!--
ORAL
Ne pas confondre coverage et qualité totale : un pourcentage élevé ne prouve pas
à lui seul que tous les scénarios fonctionnels sont bien couverts. Si le jury
demande le détail, ouvrir le rapport de couverture et présenter les métriques
par fichier ou module.
-->

---

# Pensé pour être repris et exploité

<div class="strength-grid">
  <div class="strength-card strength-feature">
    <div class="strength-head"><span class="strength-number">01</span><span class="eyebrow">INTÉGRATION CONTINUE</span></div>
    <h2>Des tests à chaque push</h2>
    <p>Sur preprod et main : typecheck et tests du serveur (unitaires et intégration, bases vides), lint, tests et build du client. Un tag publie l'image de production.</p>
  </div>
  <div class="strength-card">
    <div class="strength-head"><span class="strength-number">02</span><span class="eyebrow">DOCUMENTATION</span></div>
    <h2>Une API toujours documentée</h2>
    <p>Swagger généré depuis les schémas Zod et disponible sur /api/docs : la documentation suit le code, elle ne se périme pas.</p>
  </div>
  <div class="strength-card">
    <div class="strength-head"><span class="strength-number">03</span><span class="eyebrow">OUTILLAGE</span></div>
    <h2>Une collection Bruno</h2>
    <p>Toutes les requêtes de l'API sont rangées dans le dépôt, avec un environnement configurable : un nouveau développeur peut les rejouer tout de suite.</p>
  </div>
  <div class="strength-card">
    <div class="strength-head"><span class="strength-number">04</span><span class="eyebrow">FIABILITÉ</span></div>
    <h2>Des erreurs claires</h2>
    <p>Les erreurs métier deviennent des statuts HTTP cohérents. À l'import CSV, l'administrateur lit précisément : « Line 3: email duplicated ».</p>
  </div>
</div>

<div class="statement mt-3">Le tout se lance avec <strong>docker compose up</strong> et se retrouve dans un <strong>README complet</strong> : installation, tests, release, dépannage.</div>

<!--
ORAL
Message : nous avons pensé à ceux qui reprendront le projet et à son exploitation.
Ne pas dire "prêt pour la production" : la slide suivante montre honnêtement ce qui reste
(certificat TLS réel, fournisseur d'e-mail). Ici on parle de qualité de l'outillage.
01 : la CI lance typecheck, tests unitaires et d'intégration du serveur (avec Docker
Compose et bases vides), puis lint, tests et build du client. Un tag vX.Y.Z posé sur main
construit l'image avec Dockerfile.prod, la publie sur GitHub Packages et crée la release.
02 : les mêmes schémas Zod valident les requêtes, alimentent Swagger et servent à générer
les types du client.
03 : la collection Bruno n'est pas encore exécutée en CI : le dire si on pose la question.
04 : le serveur répond avec message, code et détails ; le client affiche ces messages dans
des zones d'alerte, et un message dédié si le serveur est injoignable. Pour les imports CSV,
le serveur renvoie 422 avec les lignes en erreur.
-->

<style>
.strength-grid { grid-template-columns:1fr 1fr; grid-template-rows:auto; gap:14px; margin-top:14px; }
.strength-card { padding:14px 20px; }
.strength-head { display:flex; align-items:baseline; gap:10px; }
.strength-number { font-size:1.2rem; }
.strength-card h2 { font-size:1.25rem; margin:6px 0 5px; line-height:1.1; }
.strength-card p { font-size:12.5px; line-height:1.45; margin:0; }
.strength-feature { background:var(--ocean); color:white; }
.strength-feature .eyebrow { color:var(--sky); }
.strength-feature h2 { color:white; }
.strength-feature p { color:rgba(255,255,255,.8); }
.statement { font-size:.95rem; padding:9px 16px; }
</style>

---

# Les limites actuelles — et la suite

<div class="roadmap">
  <div class="roadmap-column">
    <div class="roadmap-heading"><span class="roadmap-dot dot-limit"></span>LIMITES IDENTIFIÉES</div>
    <div class="roadmap-item"><b>Pas de certificat HTTPS de production</b><p>L'API tourne en HTTPS en local grâce à mkcert, mais aucun vrai certificat n'est installé : un déploiement public n'est pas encore chiffré.</p></div>
    <div class="roadmap-item"><b>E-mails uniquement en développement</b><p>Mailpit sert à tester les invitations et la réinitialisation de mot de passe ; aucun service SMTP de production n'est configuré.</p></div>
    <div class="roadmap-item"><b>QCM toujours repassables</b><p>L'administrateur ne peut pas encore limiter un QCM à une seule tentative.</p></div>
    <div class="roadmap-item"><b>Édition de leçon limitée</b><p>Pas de styles personnalisés ; les vidéos et pages intégrées restent des blocs déplaçables mais non modifiables.</p></div>
  </div>
  <div class="roadmap-column roadmap-next">
    <div class="roadmap-heading"><span class="roadmap-dot dot-next"></span>PISTES D'ÉVOLUTION</div>
    <div class="roadmap-item"><b>Déploiement sécurisé</b><p>Obtenir un certificat (par exemple Let's Encrypt), activer TLS et adapter cookies et domaines à l'environnement de production.</p></div>
    <div class="roadmap-item"><b>Fournisseur e-mail réel</b><p>Brancher un service d'envoi vérifié via la configuration SMTP déjà isolée derrière le mailer.</p></div>
    <div class="roadmap-item"><b>Règles de QCM configurables</b><p>Choisir entre tentatives illimitées et tentative unique, par QCM.</p></div>
    <div class="roadmap-item"><b>Leçons plus riches</b><p>Thèmes ou options de mise en forme, et blocs intégrés modifiables, en gardant un rendu cohérent.</p></div>
  </div>
</div>

<!--
ORAL
Présenter ces éléments comme des limites connues, pas comme des fonctionnalités cachées.
HTTPS : le serveur sait fonctionner en HTTPS (variable TLS=true, certificats mkcert en local),
mais c'est un usage de développement. Il n'y a pas de certificat de production, donc ne pas
dire que le déploiement est sécurisé. Le client reste en HTTP en local.
E-mail : le code prévoit un mailer abstrait et une configuration SMTP ; le passage à un
fournisseur réel demande configuration, tests et validation du domaine.

Autres limites à connaître si le jury pose la question :
- Les notifications ne sont pas conservées : elles s'affichent tant que l'application est ouverte.
- Cas connu : un QCM avec un seuil de 0 débloque la leçon suivante côté serveur, mais le client
  l'affiche encore comme verrouillée (la progression ne transmet pas le seuil).
- La collection Bruno n'est pas encore exécutée en CI.
- L'accessibilité a été soignée dans le code mais n'a pas été auditée.
-->

<style>
.roadmap-item { padding:8px 0; }
.roadmap-item p { font-size:10.5px; }
</style>

---

# Ce que nous retenons du projet

<div class="takeaway-grid">
  <div><span>01</span><h2>Concevoir avant de coder</h2><p>Les choix d'architecture et le découpage des responsabilités ont structuré le développement.</p></div>
  <div><span>02</span><h2>Penser aux vrais parcours</h2><p>Les règles de publication, d'invitation et de progression donnent sa cohérence au produit.</p></div>
  <div><span>03</span><h2>Tester les frontières</h2><p>Les mocks isolent le métier ; les tests d'intégration vérifient les interactions avec les bases.</p></div>
  <div><span>04</span><h2>Assumer les compromis</h2><p>Le projet est fonctionnel, mais le déploiement sécurisé et certaines options restent à finaliser.</p></div>
</div>

<div class="closing-line">Un socle solide, des choix assumés,<br><strong>et une plateforme prête à évoluer.</strong></div>

---

<div class="end-slide">
  <div class="end-mark">C<span>·</span>L</div>
  <div class="eyebrow">CORELAB LMS · MERCI</div>
  <h1>Des questions ?</h1>
  <p>Merci pour votre attention.</p>
  <div class="end-bottom">BACHELOR INFORMATIQUE · 2026</div>
</div>

<!--
ORAL — Conclusion
Remercier le jury et ouvrir sur les questions. Pour les questions techniques,
préparer notamment : pourquoi deux bases, pourquoi les tokens sont hashés,
comment fonctionne le refresh, comment sont isolés les tests et ce que signifie
exactement le coverage supérieur à 80 %.
-->

---

# Annexe · Modèle de données, vue simplifiée

<ZoomImage src="https://raw.githubusercontent.com/AdelinePat/corelab/refs/heads/main/docs/corelab-sql-diagram.png" alt="Diagramme UML de la base SQL" height="360px" />

<div class="footnote">Le contenu publié et les brouillons de leçons sont stockés séparément dans MongoDB. Les entités métier et les tentatives sont stockées dans MySQL.</div>

---

# Annexe · Commandes utiles du projet

```bash
# Démarrer l'environnement de développement
cp .env.template .env
touch queries.sql
docker compose up

# Lancer les tests unitaires
docker compose exec server npm run test
docker compose exec client npm run test

# Lancer les tests d'intégration serveur
docker compose exec server npm run test:integration

# Vérifications frontend
docker compose exec client npm run lint
docker compose exec client npm run build
```

<div class="footnote">Le projet est conçu pour être lancé avec Docker Compose : les dépendances et services sont gérés dans les conteneurs.</div>
