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
    <h2>Moi</h2>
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
    <h2>Coéquipier B</h2>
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
    <h2>Coéquipier C</h2>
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

<div class="student-screen">
  <div class="screen-top"><span class="screen-dot"></span><span class="screen-dot"></span><span class="screen-dot"></span><span class="screen-title">MON ESPACE · CORELAB</span></div>
  <div class="screen-body">
    <div class="screen-sidebar"><div class="screen-logo">CL</div><span>Vue d'ensemble</span><span class="active">Mes cours</span><span>Mes résultats</span><span>Notifications</span></div>
    <div class="screen-main">
      <div class="screen-welcome">Bonjour ! <span>Voici votre progression.</span></div>
      <div class="screen-progress"><div><b>Votre parcours</b><strong>En cours</strong></div><div class="progress-track"><i></i></div><small>Progression représentée à titre illustratif</small></div>
      <div class="screen-course-row"><div class="course-tile">01</div><div><b>Fondamentaux</b><small>Leçon disponible · QCM à réussir</small></div><span class="status-pill">EN COURS</span></div>
      <div class="screen-course-row"><div class="course-tile tile-blue">02</div><div><b>Architecture logicielle</b><small>Prochaine leçon planifiée</small></div><span class="status-pill status-wait">À VENIR</span></div>
    </div>
  </div>
</div>

<div class="three-points mt-5">
  <div><b>01</b>Voir les cours de sa classe</div>
  <div><b>02</b>Lire les leçons disponibles</div>
  <div><b>03</b>Passer les QCM et retrouver son historique</div>
</div>

<div class="statement mt-5">Une interface pensée pour répondre vite à trois questions : <strong>quoi apprendre, quoi faire ensuite, où j'en suis ?</strong></div>

<!--
ORAL
La maquette est une illustration du parcours et non une capture réelle de l'application.
Si possible, remplacer cette slide par une capture d'écran réelle avant la soutenance.
-->

---

# Leçons : rédiger, préparer, publier

<div class="editor-grid">
  <div class="editor-visual">
    <div class="editor-toolbar"><span>↶</span><span>↷</span><i></i><b>H</b><b>B</b><i></i><span>☷</span><span>🔗</span></div>
    <div class="editor-paper">
      <div class="fake-label">LEÇON · BROUILLON</div>
      <h2>Comprendre les bases</h2>
      <div class="fake-line wide"></div><div class="fake-line"></div>
      <div class="fake-subtitle"></div>
      <div class="fake-line wide"></div><div class="fake-line mid"></div>
      <div class="fake-callout">Un contenu structuré, prêt à être publié.</div>
    </div>
    <div class="editor-caption">Illustration de l'éditeur de contenu</div>
  </div>
  <div class="editor-copy">
    <div class="eyebrow">TIPTAP · BROUILLONS · DUPLICATION</div>
    <h2 class="big-statement">Le contenu<br>reste vivant.</h2>
    <ul class="check-list">
      <li>Édition riche avec TipTap</li>
      <li>Sauvegarde automatique du brouillon</li>
      <li>Séparation entre brouillon et version publiée</li>
      <li>Publication contrôlée</li>
      <li>Duplication d'une leçon avec son examen</li>
    </ul>
  </div>
</div>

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

```mermaid
flowchart TB
  C["Client React"] --> R["Routes Fastify"]
  R --> V["Validation Zod<br/>+ droits d'accès"]
  V --> S["Service<br/>règles métier"]
  S --> P["Repository<br/>accès aux données"]
  P --> SQL[("MySQL<br/>données métier")]
  P --> MONGO[("MongoDB<br/>contenu & brouillons")]
  S --> MAIL["Mailer<br/>SMTP"]
  S --> NOTIF["Notifications<br/>WebSocket"]
  classDef app fill:#0F6B78,color:#fff,stroke:#0F6B78
  classDef logic fill:#00A683,color:#fff,stroke:#00A683
  classDef data fill:#95E1EF,color:#123,stroke:#95E1EF
  class C,R app
  class V,S,P logic
  class SQL,MONGO,MAIL,NOTIF data
```

<div class="architecture-caption">
  <div><b>Routes</b><span>Contrat HTTP, validation et autorisation</span></div>
  <div><b>Services</b><span>Règles métier et orchestration</span></div>
  <div><b>Repositories</b><span>Requêtes et persistance</span></div>
</div>

<!--
ORAL
Le sens de dépendance est volontairement simple : route → service → repository.
Les tests unitaires peuvent isoler les services grâce aux dépendances mockées.
Les accès SQL et MongoDB restent concentrés dans les repositories.
-->

---

# Pourquoi MySQL ET MongoDB ?

<div class="db-compare">
  <div class="db-card">
    <div class="db-symbol">SQL</div>
    <h2>MySQL</h2>
    <p class="db-purpose">Les relations et les transactions</p>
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
    <div class="db-symbol">JSON</div>
    <h2>MongoDB</h2>
    <p class="db-purpose">Le contenu éditorial flexible</p>
    <ul>
      <li>Contenu publié des leçons</li>
      <li>Brouillons de leçons</li>
      <li>Blocs de contenu versionnés</li>
      <li>Documents liés par lessonId</li>
    </ul>
    <div class="db-footer">DOCUMENTS FLEXIBLES</div>
  </div>
</div>

<div class="statement mt-6">Chaque base est utilisée pour ce qu'elle sait bien faire : <strong>relations et intégrité</strong> d'un côté, <strong>contenu structuré et évolutif</strong> de l'autre.</div>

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

# Ce qui fonctionne particulièrement bien

<div class="strength-grid">
  <div class="strength-card strength-large">
    <div class="strength-number">01</div>
    <div class="eyebrow">EXPÉRIENCE ÉTUDIANT</div>
    <h2>Un parcours<br>facile à suivre.</h2>
    <p>Les cours, les leçons disponibles, les résultats et la progression sont faciles à retrouver.</p>
  </div>
  <div class="strength-card">
    <div class="strength-number">02</div>
    <div class="eyebrow">ÉDITION</div>
    <h2>TipTap</h2>
    <p>Un éditeur riche qui rend la création et la modification des leçons plus confortables.</p>
  </div>
  <div class="strength-card">
    <div class="strength-number">03</div>
    <div class="eyebrow">ARCHITECTURE</div>
    <h2>Des responsabilités claires</h2>
    <p>Une séparation routes / services / repositories qui facilite la lecture et les tests.</p>
  </div>
  <div class="strength-card">
    <div class="strength-number">04</div>
    <div class="eyebrow">CONTRAT API</div>
    <h2>Moins de duplication</h2>
    <p>OpenAPI et génération de types pour mieux synchroniser backend et frontend.</p>
  </div>
</div>

---

# Les limites actuelles — et la suite

<div class="roadmap">
  <div class="roadmap-column">
    <div class="roadmap-heading"><span class="roadmap-dot dot-limit"></span>LIMITES IDENTIFIÉES</div>
    <div class="roadmap-item"><b>HTTPS / TLS non activé</b><p>Les échanges locaux actuels utilisent HTTP par défaut : le chiffrement du transport doit être activé et configuré en production.</p></div>
    <div class="roadmap-item"><b>Email en environnement de développement</b><p>Mailpit est utilisé pour tester les emails ; un service SMTP de production doit être configuré et vérifié.</p></div>
    <div class="roadmap-item"><b>Examens toujours retakables</b><p>L'administrateur ne peut pas encore choisir un examen non retakable.</p></div>
    <div class="roadmap-item"><b>Personnalisation visuelle limitée</b><p>Les leçons ne disposent pas encore d'un système de styles CSS personnalisables.</p></div>
  </div>
  <div class="roadmap-column roadmap-next">
    <div class="roadmap-heading"><span class="roadmap-dot dot-next"></span>PISTES D'ÉVOLUTION</div>
    <div class="roadmap-item"><b>Déploiement sécurisé</b><p>Activer TLS, configurer les cookies et les domaines selon l'environnement de production.</p></div>
    <div class="roadmap-item"><b>Fournisseur email réel</b><p>Brancher un service d'envoi vérifié via la configuration SMTP déjà isolée derrière le mailer.</p></div>
    <div class="roadmap-item"><b>Règles d'examen configurables</b><p>Ajouter le choix entre tentatives illimitées et tentative unique.</p></div>
    <div class="roadmap-item"><b>Leçons personnalisables</b><p>Proposer des thèmes ou options de mise en forme tout en gardant un rendu cohérent.</p></div>
  </div>
</div>

<!--
ORAL
Présenter ces éléments comme des limites connues, pas comme des fonctionnalités
cachées. Le code prévoit un mailer abstrait et une configuration SMTP : le passage
à un fournisseur réel nécessite néanmoins la configuration, les tests et la
validation du domaine. Ne pas prétendre que le déploiement est déjà sécurisé en TLS.
-->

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

# Annexe · Architecture du client

```mermaid
flowchart TB
  ROUTER["Router & guards"] --> LAYOUT["Layouts selon le rôle"]
  LAYOUT --> ADMIN["Fonctionnalités admin"]
  LAYOUT --> STUDENT["Fonctionnalités étudiant"]
  ADMIN --> HOOKS["Hooks TanStack Query"]
  STUDENT --> HOOKS
  HOOKS --> API["Couche API par feature"]
  API --> CLIENT["API client partagé"]
  CLIENT --> SERVER["Fastify API"]
  AUTH["AuthProvider"] --> CLIENT
  NOTIF["NotificationsProvider"] --> WS["WebSocket"]
  WS --> SERVER
```

<div class="footnote">Les guards React contrôlent l'accès à l'affichage. Le serveur reste responsable de l'authentification et des autorisations.</div>

---

# Annexe · Modèle de données, vue simplifiée

```mermaid
erDiagram
  USERS ||--o| CLASS_MEMBERS : appartient
  CLASSES ||--o{ CLASS_MEMBERS : contient
  CLASSES ||--o{ CLASS_COURSES : suit
  COURSES ||--o{ CLASS_COURSES : attribue
  COURSES ||--o{ LESSONS : contient
  LESSONS ||--o{ EXAMS : associe
  EXAMS ||--o{ QUESTIONS : contient
  QUESTIONS ||--o{ CHOICES : propose
  USERS ||--o{ EXAM_ATTEMPTS : passe
  EXAMS ||--o{ EXAM_ATTEMPTS : concerne
  LESSONS ||--o{ LESSON_RELEASE : planifie
  CLASSES ||--o{ LESSON_RELEASE : reçoit
```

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
