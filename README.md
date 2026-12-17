# Archipel SI-CIT · Les feux du port

Jeu d’ingénierie en trois dimensions pour une **classe de seconde**, sans compte,
sans collecte d’identités et sans lecture audio automatique. Huit ateliers
autour de la remise en service d’un port. Conception originale, dans la continuité
de l’[Archipel des ingénieurs](https://monsieurhage.github.io/option-si_cit/archipel/).
Aucun élément de Zelda n’est reproduit.

## Jouer localement ou publier

- **Prévisualiser** depuis la racine du dossier : `python -m http.server 8210 --directory site`
  puis ouvrir `http://localhost:8210/`. On peut aussi utiliser la page autonome si elle est fournie.
  La version en dossier attend un serveur HTTP pour l’accès aux GLB.
- **GitHub Pages** : publier le contenu de `site/` à la racine de la branche
  de publication d’un nouveau dépôt, ou placer ces fichiers dans `docs/` sur
  la branche principale et choisir cette branche et ce dossier dans **Settings → Pages**.
  Tous les chemins sont relatifs. Inclure le fichier vide `.nojekyll`.
- **Navigateurs** : WebGL2 recommandé pour la 3D. Si la vue n’est pas disponible,
  le plan et les huit ateliers restent accessibles. La régate requiert la 3D.
  Tester sur le matériel des élèves avant diffusion.
- **Édition** : les modèles sources (.blend), textures et générateurs Blender
  se trouvent dans `art/`. Le jeu charge les exports GLB de `site/assets/`.
  Le moteur Babylon.js et son chargeur sont fournis, sans dépendance de réseau à l’exécution publiée.

## Mise en œuvre en classe

- **Entrée** : tout élève peut ouvrir l’atelier indiqué dans le plan, sans contrôler un avatar.
- **Mission découverte** : faire une prédiction courte, tester un montage initial puis conserver
  un meilleur montage. Les données et appareils sont des modèles pédagogiques, pas des mesures
  effectuées sur du matériel réel.
- **Organisation** : huit ateliers d’environ 8–15 min selon l’accompagnement, plus mise en commun.
  Exemple : une première séance de 90 min pour quatre ateliers et la discussion des erreurs,
  puis une seconde pour quatre ateliers, passation et transfert. Le jeu ne remplace pas
  l’ensemble de la progression annuelle de 24 séances.
- **Aides** : plan ordonné, objectif visible, consigne en plusieurs étapes, deux indices sans pénalité,
  accès direct et fiches intégrées. Vidéos sous-titrées et transcription de chaque capsule.
- **Validation** : la machine valide que chaque situation passe avec le **même montage**.
  L’explication de l’élève n’est **pas corrigée automatiquement**. Proposer de comparer deux
  carnets : le constat est-il exact ? La preuve est-elle pertinente ? Le lien avec le choix est-il expliqué ?
- **Évaluation de transfert** : dans un hameau, l’éclairage doit durer **10 h** et le minimum est
  **12 lx**. Les trois puissances/éclairements sont ceux de l’atelier 2. Packs pleins 40/56/72 Wh.
  Demander un choix, son calcul et une limite du modèle. Repère attendu : 6 W → 60 Wh et 12 lx,
  pack 72 Wh ; l’autonomie réelle dépend d’autres paramètres. Évaluer séparément mesures,
  argumentation et limites. La réussite du jeu ne démontre pas à elle seule une progression.
- **Traces** : `Carnet → Exporter mon carnet`. Le JSON rassemble jusqu’à 30 essais par atelier,
  compte les aides ouvertes et conserve le montage validé et sa justification. La progression
  est mémorisée dans le navigateur, pas envoyée à l’enseignant. Utiliser un canal scolaire
  prévu pour récupérer le carnet ; éviter les noms dans les réponses et ne rien publier.
- **Récompense** : une régate à huit balises, sans question ni panneau de cours. Le temps de jeu
  n’entre pas dans l’évaluation.

## Correspondance avec les huit modules

| Module | Tâche et preuve observable |
|---|---|
| Analyse des systèmes | Distinguer et assembler chemins d’énergie et d’information (jour/nuit). |
| Énergie et puissance | Dimensionner lampe et batterie sur deux scénarios de charge. |
| Électricité | Vérifier un circuit parallèle à 12 V en isolant une branche. |
| Mesures et capteurs | Comparer un luxmètre à une référence, dans trois conditions. |
| Modélisation et simulation | Tester rigidité et masse avec deux charges ; discuter des limites. |
| Algorithmique et programmation | Composer condition et actions ; tester 24, 25, 26 lx. |
| Innovation et design | Arbitrer entre fermeture, protection, réparabilité et coût. |
| Communication et organisation | Planifier la réception, traiter un incident, argumenter une passation. |

Références : [programme officiel SI et CIT de seconde](https://eduscol.education.gouv.fr/sites/default/files/document/spe570annexe1062531pdf-84504.pdf) ;
huit modules du cahier des charges du dossier annuel SI_CIT_Seconde_2026-2027.
L’archive originale n’est pas incorporée au projet.

## Crédits

Décor, matériaux, écrans d’atelier, illustrations et capsules originaux. Les annonces
de licence du moteur sont dans `site/assets/vendor/`, les détails des médias dans
`site/assets/media/CREDITS.txt`. Aucun compte ou fichier interne d’établissement.

## Version 2 : la réparation se joue sur place

Glisser la souris fait tourner la vue autour du rover ; la molette change la
distance. Le déplacement suit la caméra. Le rover bute contre le décor et revient
sur la plateforme centrale s’il tombe à l’eau. La touche **E** ouvre un poste proche ;
le plan reste un accès direct pour les élèves qui ne souhaitent pas piloter.

Les consignes essentielles sont présentées dans le poste, une étape à la fois :
observer, régler, prédire et mesurer, puis garder une preuve. Un essai raté
indique le critère à revoir. Les détails et les médias restent facultatifs.
Au phare, la première panne est montrée avec un repère de câblage. Dans l’atelier
d’énergie, une nuit de neuf heures et une faible charge testent la robustesse du
montage. Dans l’atelier d’algorithmique, la règle est réessayée avec un seuil recalibré.

Repères de conception : [découverte guidée (Alfieri et al.)](https://doi.org/10.1037/a0021017),
[segmentation multimédia (Rey et al.)](https://doi.org/10.1007/s10648-018-9456-4),
[feedback explicite (Wisniewski et al.)](https://doi.org/10.3389/fpsyg.2019.03087),
[conception des jeux éducatifs (Clark et al.)](https://doi.org/10.3102/0034654315582065).
Ces travaux aident à concevoir le jeu, pas à établir son efficacité dans cette
classe. Pour un essai en classe, observer : le premier réglage autonome, la
révision après un échec et la justification individuelle sur une variante nouvelle.

## Version 3 : cours et validation de sortie

Chaque poste donne accès aux boutons **Cours**, **Vidéo** et **Indice** quel que
soit le moment de l’activité. Les capsules proposent une narration française
masculine et des sous-titres intégrés, avec transcription. La lecture ne démarre
pas automatiquement.

Le contrôle comporte trois étapes après le simulateur : glisser-déposer,
garder une preuve, puis passer le QCM. Le glisser-déposer est aussi utilisable en
sélectionnant une carte puis une case (au clavier, à la souris ou au toucher).
Trois questions par poste, dont une variante nouvelle, vérifient la compréhension.
Une erreur reçoit un retour explicatif et peut être corrigée. Le prochain poste
se débloque après validation du montage, du classement et des trois questions.
Les premières réponses, les nouvelles tentatives et la justification sont
disponibles dans l’export du carnet. Les postes déjà obtenus en V2 ne sont pas
retirés ; pour repasser le nouveau contrôle, ouvrir le poste et choisir
**Refaire le contrôle**. Le résultat corrigé n’est pas une note : pour vérifier
le transfert sans aide, donner une situation courte non encore rencontrée.

### Version 3.1 : déplacer les pièces qui changent l’essai

Quatre postes ont un banc de montage illustré : **phare** (câble, relais et
commande), **autonomie** (lampe et batterie), **distribution électrique** (platine
et disjoncteur) et **balise** (coque et fermeture). Déposer une pièce modifie la
configuration qui sera réellement testée. Un mauvais support ne change pas le
montage. On peut également choisir une pièce, puis sélectionner son support
au clavier ou au toucher. Le carnet garde la liste des assemblages essayés.
Les activités de classement conceptuel et les QCM restent distincts.

### Version 3.2 : icône du jeu

Le phare doré sur fond bleu nuit sert d’icône d’onglet et de repère dans l’en-tête.
Le SVG est intégré à la page autonome pour fonctionner sans connexion.
