# Cahier des charges du correcteur automatique

| Élément | Valeur |
| --- | --- |
| Produit | Students Lab Checker |
| Dépôt | ActualAcademie/Students-Lab-Checker |
| Version | 0.1 |
| Statut | Cadrage du prototype autonome |
| Date | 1 décembre 2026 |
| Document lié | Cahier des charges de la plateforme Students Lab |

## Sommaire

1. [Objet du document](#1-objet-du-document)
2. [Contexte et vision](#2-contexte-et-vision)
3. [Périmètre du prototype](#3-périmètre-du-prototype)
4. [Rôles et responsabilités](#4-rôles-et-responsabilités)
5. [Parcours de soumission](#5-parcours-de-soumission)
6. [Contrat d’exercice et dépôts étudiants](#6-contrat-dexercice-et-dépôts-étudiants)
7. [Moteur de correction](#7-moteur-de-correction)
8. [Règles de notation et de progression](#8-règles-de-notation-et-de-progression)
9. [Résultats et retours à l’étudiant](#9-résultats-et-retours-à-létudiant)
10. [Interface et API](#10-interface-et-api)
11. [Sécurité et isolation](#11-sécurité-et-isolation)
12. [Performance et disponibilité](#12-performance-et-disponibilité)
13. [Données, traçabilité et confidentialité](#13-données-traçabilité-et-confidentialité)
14. [Architecture et maintenabilité](#14-architecture-et-maintenabilité)
15. [Déploiement par phases](#15-déploiement-par-phases)
16. [Critères d’acceptation du prototype](#16-critères-dacceptation-du-prototype)
17. [Décisions à préciser en conception technique](#17-décisions-à-préciser-en-conception-technique)
18. [Glossaire](#18-glossaire)

## 1. Objet du document

### 1.1 Objectif

Ce document décrit les besoins fonctionnels et techniques du correcteur automatique Students Lab
Checker.

Il sert à :

- Définir le prototype autonome.
- Fixer les règles de réception et d’évaluation des dépôts étudiants.
- Encadrer l’exécution de code non fiable dans un environnement isolé.
- Préparer une intégration ultérieure avec la plateforme Students Lab.

### 1.2 Principes de lecture

- Les décisions déjà confirmées sont formulées comme des exigences.
- Les choix qui dépendent de l’exercice pilote restent ouverts.
- Les règles de la plateforme sont identifiées lorsqu’elles ne relèvent pas directement du
  correcteur.

## 2. Contexte et vision

### 2.1 Contexte

La plateforme Students Lab prévoit des exercices pratiques rendus dans des dépôts GitHub créés par
les étudiants. Le correcteur doit examiner le dépôt attendu, lancer les vérifications définies par
l’exercice et produire un résultat exploitable par l’étudiant et, à terme, par la plateforme.

### 2.2 Vision

Students Lab Checker est un service autonome qui reçoit une demande de correction et évalue le code
étudiant dans un environnement contrôlé.

Il doit :

- Tester la conformité du dépôt avec le contrat de l’exercice.
- Vérifier le comportement du code sur plusieurs cas.
- Détecter les écarts de structure ou de motifs attendus lorsqu’ils sont pertinents.
- Produire un score reproductible et des retours compréhensibles.
- Pouvoir être utilisé seul pendant le prototypage.
- Exposer une interface stable pour une intégration future.

### 2.3 Objectifs

- Donner un retour rapide après une soumission.
- Vérifier la robustesse et la polyvalence des scripts, pas seulement un cas nominal.
- Permettre de définir les contrôles selon chaque exercice.
- Réduire les corrections répétitives sans empêcher une évaluation humaine lorsque le cursus la
  prévoit.
- Garder le moteur de correction indépendant de la plateforme pédagogique.

### 2.4 Hors périmètre du correcteur

Le correcteur ne devient pas le système de référence pour :

- La gestion des comptes étudiants, mentors ou administratifs.
- La gestion des campus, cohortes, calendriers et cursus.
- La gestion des quiz pédagogiques.
- La validation manuelle d’un exercice.
- La moyenne générale et les coefficients du cursus.
- La clôture administrative d’un cursus ou d’un trimestre.

Ces responsabilités relèvent de la plateforme. Le correcteur fournit les résultats techniques
nécessaires à leur application.

## 3. Périmètre du prototype

### 3.1 Livrable autonome

Le prototype est exploitable indépendamment de la plateforme. Il comprend :

- Un service de correction doté d’une API.
- Une interface minimaliste dédiée aux tests de soumission et à la consultation des résultats.
- Des contrats d’exercice séparés du code du moteur.
- Un environnement d’exécution isolé et temporaire.
- Une documentation d’installation, d’utilisation et d’ajout d’exercices.

La plateforme pédagogique officielle sera développée séparément et se connectera au checker par API.
Le terminal Linux intégré appartient à la plateforme et ne fait pas partie du prototype autonome du
checker. Le checker évalue les dépôts GitHub.

### 3.2 Fonctionnement initial

- L’étudiant ou l’appelant déclenche chaque correction à la demande.
- Aucun test n’est lancé automatiquement à chaque nouveau commit GitHub.
- Les dépôts étudiants peuvent être publics ou privés.
- L’accès passe par une GitHub App installée uniquement sur les dépôts autorisés, avec des droits de
  lecture minimaux.
- Le prototype est lancé localement avec Docker. Le choix de l’hébergement final est reporté à la
  préparation de l’intégration.
- Les notifications de progression des corrections utilisent WebSocket dès le prototype.

### 3.3 Environnements pris en charge

Le support est ajouté progressivement :

| Phase | Environnements |
| --- | --- |
| Prototype et première phase | HTML/CSS, JavaScript, TypeScript, Python et Markdown |
| Phase suivante | C, SQL, MongoDB et Docker |

- HTML et CSS sont évalués ensemble lorsque l’exercice porte sur une page web.
- Markdown est contrôlé de manière statique selon les règles de structure et de formatage de
  l’exercice.
- Docker comprend la vérification, la construction et le lancement isolé des conteneurs nécessaires
  aux exercices.
- Les versions d’exécution sont fixées dans le contrat de chaque exercice. Leur mise à jour est
  contrôlée et ne se fait pas automatiquement.

### 3.4 Capacité cible à terme

L’architecture doit pouvoir évoluer vers une charge de référence de :

- 100 à 500 étudiants.
- Plusieurs milliers d’exécutions de tests par jour.

Ces valeurs sont des objectifs de dimensionnement pour la solution reliée à la plateforme. Elles ne
constituent pas une mesure de capacité déjà démontrée par le prototype.

## 4. Rôles et responsabilités

### 4.1 Étudiant

L’étudiant peut :

- Autoriser l’accès au dépôt qu’il soumet.
- Lancer une correction lorsque l’exercice l’autorise.
- Consulter les résultats des soumissions qu’il a effectuées.
- Corriger son dépôt et soumettre à nouveau un exercice encore ouvert.

### 4.2 Mentor

Dans la plateforme intégrée, le mentor peut :

- Définir le type de correction applicable à chaque tâche.
- Configurer les critères de validation lorsque la tâche utilise le correcteur.
- Autoriser ou débloquer manuellement un exercice lorsqu’un incident ou un blocage de la plateforme
  le nécessite.
- Forcer manuellement une décision automatique bloquée ou erronée, avec un motif et une trace dans
  l’historique.
- Gérer les exceptions pédagogiques dans la plateforme.

Le prototype isolé ne gère pas à lui seul les comptes et les habilitations pédagogiques. Ces droits
sont fournis par la plateforme lors de l’intégration.

### 4.3 Responsable pédagogique et administration

Le correcteur ne remplace pas les permissions de la plateforme. La plateforme reste la source de
vérité pour les rôles, les autorisations d’accès, les échéances et les décisions pédagogiques ou
administratives.

## 5. Parcours de soumission

### 5.1 Soumission standard

1. L’appelant identifie l’exercice et l’étudiant.
2. L’étudiant associe un dépôt GitHub autorisé.
3. Le correcteur vérifie que le dépôt est accessible.
4. Le correcteur sélectionne la révision à évaluer, selon la règle définie pour l’exercice.
5. Le dépôt est récupéré dans un espace temporaire.
6. La structure et les fichiers requis sont vérifiés.
7. Les tests sont exécutés dans l’environnement correspondant à l’exercice.
8. Le score et les retours sont enregistrés pour cette soumission.
9. L’appelant récupère l’état et le résultat de la correction.

### 5.2 Soumissions répétées

- Les exercices acceptent un nombre illimité de soumissions tant qu’ils restent ouverts.
- Chaque soumission constitue une tentative distincte avec sa révision, son résultat et son
  horodatage.
- Dans la plateforme, la dernière soumission dont la correction a abouti détermine le score courant
  de l’exercice.
- Une erreur d’infrastructure ne remplace pas le dernier résultat pédagogique valide.
- La plateforme ferme l’exercice lorsque le score brut atteint 100 %.
- Le correcteur ne décide pas seul de la fermeture de l’exercice.

### 5.3 Correction en attente ou interrompue

Le système doit distinguer au minimum les états suivants :

- Demande reçue.
- En attente d’un exécuteur.
- En cours de correction.
- Terminée.
- Échouée pour une erreur du dépôt ou des tests.
- Interrompue pour une limite de temps, de mémoire ou une erreur d’infrastructure.
- Annulée par un acteur autorisé.

Un incident technique ne doit pas être présenté comme un échec pédagogique du code.

## 6. Contrat d’exercice et dépôts étudiants

### 6.1 Contrat d’exercice

Chaque exercice possède une configuration YAML versionnée qui décrit au minimum :

- Un identifiant stable et une version du contrat.
- Le langage et la version de l’environnement.
- Les chemins, fichiers, dossiers et points d’entrée attendus.
- La commande d’exécution et les dépendances autorisées.
- Les validations à lancer et leurs critères.
- Le barème des contrôles automatiques, pour un total de 100 points.
- Les limites de temps et de ressources.
- Les consignes et critères visibles à l’étudiant.
- Les contrôles et cas de test masqués.
- Les retours autorisés pour chaque contrôle.

Le YAML est validé par un schéma commun avant toute exécution. Le schéma et les exemples
d’utilisation sont documentés dans le dépôt. Les tests masqués, les entrées privées et le barème
complet restent côté checker. Ils ne sont jamais placés dans le dépôt étudiant ni retournés par
l’API.

### 6.2 Convention GitHub

- Chaque étudiant utilise un dépôt GitHub par cursus.
- Le nom du dépôt suit une convention fondée sur un identifiant étudiant stable et un identifiant de
  cursus. Ces identifiants ne contiennent pas le nom ou l’adresse personnelle de l’étudiant.
- Le contrat de chaque exercice précise le chemin relatif du projet ou de la tâche ainsi que les
  dossiers, fichiers et points d’entrée requis.
- Une erreur de nommage ou un fichier manquant produit un diagnostic précis.
- Si le dépôt ne peut pas être traité sûrement, son code n’est pas exécuté.
- Le dépôt et la révision évalués sont associés à chaque résultat.

### 6.3 Révision du dépôt évaluée

Le correcteur évalue le dernier commit de la branche par défaut au moment où l’étudiant soumet son
travail. Le SHA du commit est figé au début de la correction et retourné dans le résultat afin de
permettre sa reproduction.

## 7. Moteur de correction

### 7.1 Types de contrôle

Le moteur doit pouvoir combiner selon l’exercice :

- Des contrôles de présence et de structure de fichiers.
- Des contrôles statiques de syntaxe ou de configuration.
- Des vérifications de motifs de code lorsqu’un motif est explicitement requis.
- Des tests unitaires ou fonctionnels.
- Plusieurs jeux de données pour vérifier des entrées différentes.
- Des cas limites et des cas invalides.
- Des contrôles de sortie, de valeur de retour ou d’effet attendu.

Un contrôle de motif ne doit pas remplacer un test comportemental quand le besoin porte sur le
résultat du programme.

### 7.2 Robustesse et polyvalence

Les tests doivent couvrir, selon la nature de l’exercice :

- Le cas nominal.
- Plusieurs valeurs ou formes d’entrée.
- Les limites numériques ou textuelles pertinentes.
- Les données vides ou absentes si elles sont autorisées.
- Les erreurs prévisibles.
- Les cas limites annoncés dans les consignes.

La liste complète des cas privés reste masquée à l’étudiant afin de préserver la valeur pédagogique
de l’exercice.

### 7.3 Exécution reproductible

Pour une même version du contrat, un même commit et un même environnement, le correcteur doit
produire un résultat cohérent.

Le résultat précise :

- La version du contrat d’exercice.
- Le commit ou la révision du dépôt.
- L’environnement de test utilisé.
- La date et l’identifiant de la correction.

### 7.4 Échec des tests

Le système différencie :

- Un test exécuté et échoué.
- Un test non exécuté parce qu’une étape précédente est bloquante.
- Un échec de préparation ou de compilation.
- Une limite de ressources atteinte.
- Une panne du service de correction.

Les erreurs d’infrastructure sont séparées des points pédagogiques perdus. Les tests indépendants
continuent lorsqu’un test échoue. Seuls les contrôles dépendants d’une étape bloquante sont omis,
avec une explication dans le résultat.

## 8. Règles de notation et de progression

### 8.1 Résultat automatique

- Le correcteur calcule et retourne un score brut sur 100.
- Les critères automatiques et leurs points sont définis par exercice, pour un total de 100 points.
- Le résultat inclut les points obtenus et le maximum pour chaque critère ou groupe de tests.
- Les échecs n’interrompent pas les tests indépendants. Les tests dépendants d’une étape impossible
  à réaliser sont indiqués comme non exécutés.
- Les pondérations entre checker et mentor sont définies pour chaque tâche dans la configuration
  pédagogique de la plateforme.

### 8.2 Pénalité de retard

La règle pédagogique existante applique un coefficient de 0,65 au score de toute activité notée
remise après son échéance, sans période de grâce par défaut.

- Le correcteur retourne le score automatique brut sur 100.
- La plateforme détermine le retard et applique la pénalité au score retourné par le correcteur.
- Le correcteur ne calcule pas la pénalité et ne décide pas si l’activité est en retard.
- Toute exception à la règle est décidée et tracée dans la plateforme par un rôle autorisé.

### 8.3 Clôture de l’exercice

- La plateforme laisse l’exercice soumissible jusqu’à la fin de la période d’accès du cursus.
- L’exercice est clôturé lorsque le score brut atteint 100 %.
- Un score final réduit par la pénalité de retard ne bloque pas la clôture lorsque le score brut
  atteint 100 %.
- Le correcteur retourne le score brut. La plateforme applique la règle de clôture.

### 8.4 Activité jamais remise

Si aucune soumission n’est reçue avant la fin de la période du cursus, la plateforme comptabilise
l’activité notée à zéro dans le score global.

## 9. Résultats et retours à l’étudiant

### 9.1 Informations affichées

L’interface du checker affiche :

- L’état de la correction.
- Le score automatique brut.
- Les résultats par test ou groupe de tests.
- Les points obtenus et les points possibles.
- Les erreurs de structure ou de lancement.
- La révision Git évaluée.
- Des indices limités pour comprendre l’échec sans révéler les cas masqués.

Après intégration, la plateforme calcule et affiche le score après pénalité à partir du score brut
retourné par le checker.

### 9.2 Informations masquées

Avant la soumission :

- L’étudiant voit les consignes et les critères de validation.
- Aucun exemple de résultat attendu n’est fourni par défaut.
- Les détails des cas de test complets restent masqués.

Après la soumission :

- Le checker fournit un résultat par test et des indices limités.
- Les données sensibles du barème ou les entrées privées ne sont pas révélées.

### 9.3 Erreurs compréhensibles

Les messages doivent distinguer un problème de structure, de syntaxe, de comportement, de limite
d’exécution et de disponibilité du service. Ils doivent proposer une piste de correction limitée
lorsqu’elle ne révèle pas le test caché.

## 10. Interface et API

### 10.1 Interface du prototype

L’interface du prototype est minimaliste et dédiée aux tests. Elle permet de :

- Choisir ou identifier un exercice de démonstration.
- Connecter un dépôt GitHub public ou privé.
- Déclencher une correction à la demande.
- Voir l’état d’une correction en cours.
- Consulter le score brut et les retours de chaque test.
- Revoir les résultats précédents associés au même utilisateur de démonstration.

La plateforme disposera de sa propre interface pédagogique, conçue séparément.

### 10.2 API

L’API permet à un client autorisé de :

- Créer une demande de correction.
- Obtenir l’état d’une demande.
- Consulter le résultat détaillé d’une correction.
- Annuler une demande encore en attente ou en cours lorsque cela est possible.

Les routes, statuts et formats d’erreur sont décrits dans une spécification OpenAPI pendant la
conception technique.

### 10.3 Identifiants et sécurité des échanges

- Dans le prototype local, l’API est protégée par une clé stockée dans les variables
  d’environnement.
- Lors de l’intégration, la plateforme et le checker utilisent une authentification dédiée de
  service à service.
- Les secrets et jetons sont transmis par un canal sécurisé et ne sont jamais inclus dans les
  résultats destinés à l’étudiant.
- Les opérations de soumission acceptent une clé d’idempotence afin d’éviter les corrections en
  double après une répétition réseau.
- Chaque réponse comprend un identifiant unique de correction et un état explicite.
- L’API peut être intégrée à la plateforme sans dépendre de son interface interne.

## 11. Sécurité et isolation

### 11.1 Code non fiable

Le code étudiant est considéré comme non fiable. Le correcteur doit exécuter chaque soumission dans
un environnement isolé et temporaire.

### 11.2 Mesures d’isolation

L’environnement d’exécution doit :

- Être séparé du service API et des autres exécutions.
- Ne pas fonctionner avec des privilèges administrateur.
- Limiter le processeur, la mémoire, la durée et l’espace disque.
- Ne pas partager les fichiers d’une autre soumission.
- Désactiver l’accès réseau sortant par défaut. Les communications entre conteneurs d’un même
  exercice utilisent un réseau privé éphémère.
- Pour les exercices Docker, ne jamais exposer le socket Docker de l’hôte et ne pas autoriser les
  conteneurs privilégiés.
- Construire les images Docker avec un mécanisme rootless isolé et des images de base approuvées.
- Ne recevoir que les secrets nécessaires au téléchargement du dépôt.
- Révoquer ou supprimer les informations d’accès après récupération.
- Être détruit après la correction, y compris en cas d’erreur.

Toute exception réseau doit être justifiée par l’exercice et configurée de manière explicite.

### 11.3 Protection des secrets

- Les jetons GitHub ne sont jamais intégrés au dépôt cloné ni affichés dans les logs.
- Les sorties de programme sont filtrées pour éviter la divulgation accidentelle de secrets.
- Les droits GitHub sont limités aux dépôts autorisés et aux opérations indispensables.
- Les journaux ne contiennent ni mot de passe ni contenu de jeton.

### 11.4 Défense contre les abus

Le service limite :

- Le nombre de corrections simultanées par utilisateur.
- La fréquence des demandes.
- La taille des dépôts téléchargés.
- Le temps d’exécution et les processus lancés.
- Les téléchargements ou dépendances non autorisés.

## 12. Performance et disponibilité

### 12.1 Traitement asynchrone et notifications

Les corrections pouvant dépasser le temps d’une requête HTTP, leur exécution est asynchrone :

1. L’API accepte la demande.
2. Une file de travaux la transmet à un exécuteur disponible.
3. Le serveur envoie à l’interface les changements d’état au moyen de WebSocket.
4. Le client récupère le résultat détaillé par l’API authentifiée à partir de l’identifiant de
   correction.

Les événements WebSocket transmettent uniquement l’identifiant de correction et les changements
d’état. Les scores et détails de tests sont récupérés par l’API authentifiée.

### 12.2 Charge cible

L’architecture doit permettre d’ajouter des exécuteurs indépendamment du service API afin de
soutenir la charge cible définie en section 3.4.

### 12.3 Limites et reprise

- Une correction dispose d’un délai maximal configurable par exercice.
- Une demande échouée pour une cause d’infrastructure est distinguée d’un échec du code.
- Les tentatives automatiques de reprise ne créent pas plusieurs résultats pédagogiques pour une
  même demande.
- Les limites de capacité et les erreurs temporaires sont visibles pour l’intégration.
- Les limites de durée, mémoire, processeur, disque et taille du dépôt sont définies par
  environnement, ajustables par exercice et fixées au développement.
- Une limite configurable de corrections simultanées par utilisateur est déterminée après mesure de
  charge.

## 13. Données, traçabilité et confidentialité

### 13.1 Données conservées

Pour chaque correction, le service conserve les métadonnées nécessaires :

- L’identifiant de correction.
- L’exercice et sa version de contrat.
- L’utilisateur ou l’identifiant d’appelant pseudonymisé.
- Le dépôt, la branche ou le commit évalué.
- Les dates de demande et de fin.
- L’état d’exécution.
- Les scores et résultats détaillés.
- La cause technique d’un échec, si nécessaire.

### 13.2 Conservation minimale

- Les copies de travail du dépôt sont supprimées à la fin de l’exécution.
- Les journaux ne conservent pas le code complet quand ce n’est pas indispensable.
- Les durées de conservation des résultats et journaux sont fixées dans la conception technique et
  la politique RGPD.
- Les données sont supprimées automatiquement à l’échéance retenue.
- L’étudiant ne consulte que les corrections auxquelles son compte a droit.

### 13.3 Traçabilité

Les opérations d’administration technique et les changements de configuration d’exercice sont
historisés. Les journaux servent au diagnostic sans exposer les secrets GitHub.

## 14. Architecture et maintenabilité

### 14.1 Principes d’architecture

Le service privilégie :

- Des responsabilités séparées entre API, orchestration, exécuteurs et stockage des résultats.
- Des composants réutilisables.
- Des interfaces explicites entre le moteur et les environnements de langage.
- Des configurations YAML d’exercice versionnées et validées par un schéma commun.
- Une séparation entre le service de correction et la plateforme.
- Une conception permettant l’ajout de langages sans réécrire le cœur du moteur.

### 14.2 Évolutivité

Le prototype doit pouvoir évoluer vers :

- Plusieurs environnements et versions de langage.
- Plusieurs types de tests.
- L’ajout de tâches de correction et de rapports.
- Des appels depuis la plateforme via une API versionnée.
- Une file de traitement et plusieurs exécuteurs.

### 14.3 Documentation technique

Le dépôt doit documenter :

- L’installation locale.
- Les variables de configuration.
- Le lancement du service et des exécuteurs.
- La définition d’un exercice.
- Les règles d’isolation.
- Les appels API et exemples de réponses.
- Le diagnostic des erreurs courantes.

## 15. Déploiement par phases

### 15.1 Phase 1 : prototype autonome

- Dépôt indépendant ActualAcademie/Students-Lab-Checker.
- Exercice pilote conçu autour de la création d’une page de profil responsive en HTML/CSS.
- Vérifications de structure HTML, de règles CSS attendues et de rendu sur plusieurs tailles
  d’écran, sans imposer une correspondance pixel par pixel.
- Support de HTML/CSS, JavaScript, TypeScript, Python et Markdown.
- Contrats et tests définis dans des fichiers YAML versionnés.
- Dépôt GitHub unique par étudiant et par cursus, avec un nom standardisé à partir des identifiants
  étudiant et cursus.
- Révision évaluée : dernier commit de la branche par défaut, figé au moment de la soumission.
- Soumission GitHub manuelle à la demande.
- Barème configurable sur 100 points. Les tests indépendants continuent après un échec.
- Interface minimaliste pour tester les dépôts, les corrections et leurs résultats.
- Notifications WebSocket limitées aux changements d’état. Les détails sont récupérés par l’API
  authentifiée.
- API protégée localement par une clé stockée dans les variables d’environnement.
- Lancement local avec Docker, exécution isolée et limites de ressources.
- Documentation d’installation et de création d’un exercice.

### 15.2 Phase 2 : extension des environnements

- Ajouter la prise en charge de C, SQL, MongoDB et Docker.
- Pour Docker, vérifier, construire et lancer les conteneurs nécessaires en isolation, sans socket
  Docker de l’hôte et sans privilège.
- Pour SQL et MongoDB, préparer des services de test éphémères et isolés par correction.

### 15.3 Phase 3 : robustesse et capacité

- File d’exécution et montée en charge horizontale.
- Mesures de capacité adaptées à 100 à 500 étudiants et plusieurs milliers de corrections par jour.
- Politique complète de conservation et de supervision.
- Amélioration du suivi des erreurs, de l’observabilité et de la reprise.
- Validation de sécurité de l’exécution des dépôts non fiables.

### 15.4 Phase 4 : intégration à la plateforme

- Authentification dédiée entre la plateforme et le checker.
- Transmission de l’exercice, du dépôt et de la révision à tester.
- Retour du score brut et du détail des tests. La plateforme applique la pénalité de retard.
- Notifications d’état par WebSocket.
- Respect des permissions, de la progression et de la clôture gérées par la plateforme.

## 16. Critères d’acceptation du prototype

Le prototype est accepté lorsque les points suivants sont démontrés :

- Un utilisateur autorisé peut soumettre un dépôt public ou privé accessible par la GitHub App.
- Un étudiant peut utiliser un dépôt par cursus, avec un nom standardisé et des chemins d’exercice
  définis dans le contrat.
- Le correcteur valide la structure attendue avant de lancer les tests.
- L’exercice pilote de profil responsive est testé sur plusieurs tailles d’écran et plusieurs
  critères HTML/CSS.
- Les environnements de première phase incluent HTML/CSS, JavaScript, TypeScript, Python et
  Markdown.
- Les critères et leur barème configurable totalisent 100 points.
- Les tests indépendants continuent après un échec. Les contrôles dépendants d’une étape bloquante
  sont indiqués comme non exécutés.
- Un dépôt non conforme produit des résultats par test et des indices limités.
- Les tests masqués ne sont pas accessibles depuis le résultat étudiant.
- Le résultat identifie la révision du code évaluée.
- La demande peut être suivie pendant l’exécution avec WebSocket.
- Une erreur d’infrastructure est distinguée d’un échec du code.
- Le score brut est retourné par le checker. La pénalité de retard est appliquée par la plateforme.
- Le code s’exécute dans un environnement isolé avec des limites configurées.
- Les soumissions répétées créent des résultats distincts sans écraser l’historique.
- Les copies temporaires et les secrets sont nettoyés après la correction.
- Le service expose une API documentée, utilisable sans dépendre de l’interface de la plateforme.
- La configuration YAML permet d’ajouter un nouvel exercice sans modifier le cœur du moteur.

## 17. Décisions à préciser en conception technique

Les principes fonctionnels suivants sont décidés. Les valeurs concrètes et spécifications techniques
restent à documenter au moment de leur mise en œuvre :

- **Exercice pilote :** Écrire les consignes, les chemins de fichiers, les critères et les cas de
  test de la page de profil responsive.
- **Versions des environnements :** Choisir et figer les versions utilisées pour chaque exercice.
- **Barème pilote :** Attribuer les points aux critères du premier exercice, pour un total de 100.
- **Schéma YAML :** Définir et documenter le schéma commun de configuration.
- **Limites d’exécution :** Mesurer puis fixer les plafonds par environnement et le nombre de
  corrections simultanées.
- **Conservation :** Fixer les durées dans la politique RGPD et mettre en place la suppression
  automatique.
- **Hébergement final :** Choisir l’hébergement et le stockage avant le raccordement à la
  plateforme.
- **Authentification de service :** Définir le mécanisme de service à service avant l’intégration.
- **API et événements :** Documenter le contrat OpenAPI, les statuts et les messages WebSocket.
- **Images Docker :** Définir les images de base autorisées et leur procédure de mise à jour
  contrôlée.
- **Nommage GitHub :** Formaliser la convention utilisant les identifiants pseudonymisés du cursus
  et de l’étudiant.

Les choix d’environnement, de ressources et de tests du pilote seront documentés dans son contrat
plutôt que laissés comme règles implicites du moteur.

## 18. Glossaire

| Terme | Définition |
| --- | --- |
| Contrat d’exercice | Configuration versionnée des dépôts, environnements et règles de correction |
| Correction | Exécution complète des contrôles automatiques d’une demande |
| Cas de test | Entrée ou scénario utilisé pour vérifier le comportement du code |
| Score brut | Résultat calculé par les contrôles avant pénalité de retard |
| Score après pénalité | Résultat calculé par la plateforme après application du coefficient de retard |
| Exécuteur | Composant isolé qui prépare et lance le code étudiant |
| Révision évaluée | Commit précis récupéré depuis le dépôt étudiant |
| Test masqué | Contrôle dont les données complètes ne sont pas montrées à l’étudiant |
| Idempotence | Propriété empêchant une même demande réseau répétée de créer plusieurs corrections |
