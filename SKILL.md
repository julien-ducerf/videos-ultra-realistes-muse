# Vidéos ultra réalistes

Skill pour Muse. Méthode adaptée, en formulation propre, du guide de Billel (@billelxyz) publié sur X le 19 décembre 2026 : [AI Realism using Muse 2 (FULL GUIDE)](https://x.com/billelxyz/article/2134231591895322866). Idée centrale de l'auteur : ne pas demander une belle image au modèle, mais un moment de vie réel, filmé par quelqu'un qui était là.

## Parcours collaboratif avec l’utilisateur

- Travaille toujours en étapes validées avec l’utilisateur, dans l'ordre ci-dessous. Ne passe jamais à l'étape suivante sans son accord explicite sur le livrable de l'étape en cours.

- Annonce au début du projet l'étape en cours, son livrable et ce qu'il aura à valider. Termine chaque étape en présentant ce livrable, puis demande sa validation ou ses corrections avant de continuer.

### Phase 0 : cadrage par questions

- Ouvre le projet par des questions courtes, posées en une ou deux fois, jamais en interrogatoire. Couvre seulement ce qui manque pour décider : le but de la vidéo et où elle sera montrée, le format et la durée visés, l'idée de départ ou l'envie à développer, les personnages, le lieu, l'objet ou le produit central, la langue des dialogues, et si un étiquetage IA est prévu.

- Reformule ses réponses en un mini-brief de quelques lignes et fais-le valider. Toute génération avant ce brief validé est interdite.

### Phase 1 : développement de l'idée

- Propose deux ou trois concepts courts et vraiment différents, chacun en trois lignes : la situation, qui filme, et le petit moment qui fait regarder jusqu'au bout.

- Laisse l’utilisateur choisir un concept ou en mixer deux, puis développe le concept retenu : déroulé de la scène, ton, répliques esquissées, et ce qui doit rester crédible.

- Fais valider le concept développé avant tout découpage.

### Phase 2 : découpage en plans

- Découpe la scène en plans numérotés, même pour une vidéo courte en un seul clip. Pour chaque plan, donne la durée, le cadrage et la position de l'opérateur, l'action physique, la réplique éventuelle, les sons de la pièce et le défaut de caméra prévu.

- Vérifie avec ce découpage que l'arc tient dans la durée totale, que chaque petit détail important a son gros plan, et que la fin coupe dans le mouvement.

- Présente le découpage sous forme de liste simple et fais-le valider plan par plan si l’utilisateur le demande. Aucune image de référence n'est générée avant ce feu vert.

### Phase 3 : images de référence des personnages

- Génère les fiches personnage selon l'étape 1 technique, en deux essais par personnage, à partir des descriptions validées en phase 1.

- Présente les fiches côte à côte, signale celle que tu recommandes et pourquoi, par exemple l'âge perçu ou la tenue. Laisse l’utilisateur choisir la fiche définitive de chaque personnage.

### Phase 4 : images de référence du décor et des objets

- Génère ou rassemble ensuite les références du décor : une vue d'ensemble du lieu avec sa lumière ordinaire et ses objets vivants, plus une image par objet ou produit central, et un gros plan par petit détail à conserver, selon l'étape 2 technique.

- Contrôle la cohérence entre décor, tenues des fiches et plans validés : mêmes objets, même lumière, même époque de l'année. Signale toute incohérence avant de continuer.

- Présente toutes les références numérotées dans l'ordre où elles seront jointes au prompt, et fais valider l'ensemble.

### Phase 5 : prompt final et génération

- Assemble le prompt en 10 blocs selon l'étape 3 technique, uniquement à partir des éléments validés aux phases précédentes. Montre le prompt complet et les réglages prévus à l’utilisateur avant de générer.

- Génère la vidéo selon l'étape 4 technique après son accord sur le prompt. Présente le résultat avec un contrôle honnête : fidélité aux fiches et aux références, plans respectés ou manquants, et défauts constatés.

- En cas de retouche, repars du plan ou du bloc fautif identifié avec l’utilisateur, corrige ce seul élément, et fais valider la nouvelle version du prompt avant de régénérer.

## Principe et règles de réalisme

- Décris une scène de vie prise sur le vif, jamais une publicité ni une présentation face caméra. Dès qu'un personnage joue pour l'objectif, l'illusion tombe.

- Donne un opérateur à la caméra. Remplace les formules vagues du type « caméra qui tremble un peu » par des défauts précis et datés dans la scène : cadrage qui réagit avec un léger retard, un zoom mal dosé, une mise au point qui cherche une fois à un moment nommé.

- Rends les détails spécifiques et usés. Évite « jolie », « cosy » et « peau réaliste ». Nomme au contraire les imperfections visibles : pull qui bouloche, vernis écaillé, mèches échappées, maquillage de la veille, rougeurs.

- Garde le décor vivant. Ajoute des objets ordinaires et un fond qui continue sans les personnages : papiers déchirés au sol, tasses oubliées, radiateur, télévision du voisin à peine audible. Termine ce bloc par la consigne de laisser le fond vivre sa vie.

- Construis le son à partir de la pièce. Aucune musique ni voix propre de publicité. Liste trois ou quatre bruits concrets du lieu, puis donne aux voix des hésitations, des souffles et des phrases qui se chevauchent.

- Verrouille le personnage par une fiche de référence avant toute vidéo, selon l'étape 1. Une description texte seule produit un visage moyen et trop lisse.

## Étape 1 : la fiche personnage

- Génère d'abord une fiche personnage, par exemple avec Soul 2.0 (Higgsfield) selon la source, ou avec l'outil image disponible dans la session.

- Compose une seule image sur fond gris uni, au format paysage, avec quatre vues de la même personne côte à côte : portrait serré, plein pied de face, plein pied de profil, et vue de trois quarts.

- Mets sur la fiche exactement la tenue portée dans la vidéo. Le modèle conserve alors le visage et les vêtements.

- Décris une personne ordinaire, comme quelqu'un croisé dans le métro, jamais une influenceuse. Détaille les traits asymétriques et les marques réelles : grain de beauté placé, sourcils légèrement différents, forme précise du nez et de la mâchoire, rougeurs, texture de peau naturelle non retouchée. Bannis « belle » et « sans défaut ».

- Désactive tout embellisseur ou « prompt enhancer », qui lisse ce que tu viens d'écrire.

- Génère deux fiches et garde celle dont l'âge perçu correspond au personnage visé.

- Utilise ce gabarit, à remplir avec tes propres détails : « Fiche de référence d'un personnage : une photographie sur fond studio gris uni sans couture, format 16:9. Quatre vues de la même personne en ligne, de gauche à droite : un portrait serré tête et épaules, une vue plein pied de face, une vue plein pied de profil et une vue de trois quarts. [Nationalité et âge]. [Cheveux : longueur, couleur, coiffure et mèches échappées]. [Visage : forme, nez, sourcils, marques et rougeurs, texture de peau naturelle]. [Tenue complète, avec ses signes d'usure]. Posture détendue, bras le long du corps, expression neutre. Lumière de studio douce et uniforme, photoréaliste, très détaillé. »

## Étape 2 : les images de référence

- Fournis une image par élément qui doit rester fidèle, et un gros plan dédié pour chaque petit détail à conserver. Sans gros plan, un petit objet se déforme ou se simplifie.

- Numérote les images dans l'ordre d'envoi et nomme chacune dans le prompt, avec ce qu'elle doit garantir, par exemple « conserve [l'objet] exactement comme dans @Image1 ».

- Pour la fiche personnage, précise qu'elle ne sert qu'à l'identité : même visage, mêmes yeux, même peau, mêmes cheveux et même tenue, en ignorant le fond gris et la multiplication des vues. Sinon le modèle peut recopier le fond ou dédoubler le personnage.

- Adapte la syntaxe des références à la plateforme : balises du type @Image1 sur fal, simple ordre des images sur Revana, ou nom de fichier ailleurs. Vérifie la syntaxe en vigueur avant de générer.

## Étape 3 : le prompt vidéo en 10 blocs

- Assemble le prompt final en un seul texte, dans cet ordre précis. Chaque bloc a un travail :

  1. Ouverture documentaire : une phrase qui pose un court moment de vie réelle et spontanée, filmé au téléphone par la personne présente dans la scène, en nommant le geste filmé.
  2. Lieu et moment précis : une ville, un type de jour, une saison ou un mois, et la taille du lieu. Jamais un décor générique « cosy ».
  3. Personnage : prénom, âge, renvoi à sa fiche, tenue, et ses détails usés.
  4. Qui filme : identité et position de l'opérateur, hors champ, et nature honnête de la prise de vue au téléphone.
  5. Produit ou objet central : chaque image référencée, avec la consigne de le conserver exactement.
  6. Décor vivant : lumière ordinaire du lieu plutôt qu'éclairage de studio, objets en désordre crédible, et consigne de laisser le fond vivre.
  7. Défauts de caméra et absence de jeu : les défauts nommés à l'étape des règles, puis l'interdiction explicite de poser, de présenter à la caméra ou de jouer une performance.
  8. Son : les bruits de la pièce en liste courte, puis les voix distinguées, avec leur distance au micro et leur volume relatif.
  9. Découpage temporel : trois segments qui couvrent la durée totale. Dans chaque segment, une action physique et une courte réplique entre guillemets, inachevée comme une vraie phrase parlée, jamais un texte récité.
  10. Fin ouverte : les personnages continuent ce qu'ils faisaient quand l'enregistrement s'arrête, avec un mouvement naturel, une exposition ordinaire et aucun fondu final.

- Garde cette structure intacte d'une vidéo à l'autre. Ne change que le lieu, le personnage, l'objet et les trois répliques.

## Étape 4 : génération et paramètres

- Pars des réglages de la source à titre de point de départ, puis vérifie les réglages réellement proposés par la plateforme utilisée : format vertical 9:16, 720p, 15 secondes, son activé, et les images de référence jointes.

- Génère avec l'outil vidéo disponible dans la session quand il existe, ou via la plateforme choisie par l'utilisateur. Présente le prompt complet et le coût estimé, puis obtiens son accord avant toute génération payante ou engageante.

- Prévois deux ou trois essais pour un résultat précis. Le modèle garde une part d'aléatoire et un premier essai raté ne disqualifie pas la méthode.

- Contrôle chaque résultat sur ces points : le personnage reste le même que sur sa fiche, l'objet et ses petits détails sont fidèles aux références, personne ne joue face caméra, les défauts de caméra sont présents sans devenir caricaturaux, le fond reste vivant, et la fin coupe dans le mouvement.

- Corrige un seul bloc du prompt par itération, celui qui correspond au défaut vu, plutôt que de réécrire tout le prompt.

## Validation

- Méthode testée avec succès le 1er janvier 2027 sur une scène originale de refuge de montagne : fiche personnage générée en deux essais, vidéo verticale de 15 secondes fidèle à la fiche et à l'arc en trois temps. Le résultat a été validé tel quel.

## Limites connues

- Les petits objets restent petits à l'écran. Un texte gravé ou imprimé ne sera en général pas lisible : montre le détail qui doit être lu en gros plan ou en image fixe.

- Le réalisme du prompt ne remplace pas une bonne idée de scène. C'est la situation, souvent une interaction simple entre deux personnes, qui fait regarder la vidéo.

- Les coûts cités par la source datent de décembre 2026 et varient selon la plateforme : fiche personnage quasi gratuite, et vidéo de 15 secondes facturée à la seconde. Revérifie le tarif en vigueur avant de générer.

- Signale clairement qu'une vidéo est générée par IA dès qu'elle dépasse la présentation d'un produit, ou dès qu'elle pourrait être prise pour un témoignage réel.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [X, article source de Billel](https://x.com/billelxyz/article/2134231591895322866) pour relire le guide d'origine avant une variante importante de la méthode.

- [fal](https://fal.ai/) pour générer avec des références nommées @Image1, @Image2, et suivantes. Vérifie le modèle vidéo proposé, sa syntaxe de références et son tarif à la seconde avant de lancer.

- [Higgsfield](https://higgsfield.ai/) pour la fiche personnage avec Soul 2.0 selon la source. Vérifie la disponibilité de l'outil et l'option d'embellissement à désactiver.
