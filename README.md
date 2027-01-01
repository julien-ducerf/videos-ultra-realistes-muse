# Vidéos ultra réalistes — Skill pour Muse

Un skill pour **Muse** (l'assistant personnel de Meta), au format `SKILL.md` + `skill.yaml`, qui génère des **vidéos IA ultra réalistes** : pas des publicités léchées, mais des moments de vie filmés au téléphone par quelqu'un qui était là.

> **Spécifique à Muse** : ce dépôt utilise le format de skill de Muse et son parcours de validation par étapes. La méthode de prompt, elle, est indépendante de l'outil et peut être adaptée à d'autres assistants.

> Don't ask the model for a beautiful image. Ask it for a moment of real life, filmed by someone who was there.

## Le principe

Le réalisme ne vient pas du modèle ni des réglages, mais du prompt. La méthode repose sur six règles :

1. **Personne ne joue pour la caméra** — le personnage vit la scène, il ne la présente pas.
2. **La caméra a un opérateur** — des défauts précis (cadrage en retard, zoom mal dosé, autofocus qui cherche), pas un vague « caméra qui tremble ».
3. **Les détails sont spécifiques et usés** — pull qui bouloche, vernis écaillé, rougeurs. Le neuf et le propre font faux.
4. **Le décor reste vivant** — objets ordinaires, fond qui continue sans les personnages.
5. **Le son est celui de la pièce** — bruits concrets du lieu, voix hésitantes, aucune musique de pub.
6. **Le personnage est verrouillé par une fiche de référence** — jamais par une simple description texte.

## Le parcours en 6 phases

Le skill se déroule **avec l'utilisateur**, chaque étape étant validée avant de passer à la suivante :

| Phase | Livrable |
|---|---|
| 0. Cadrage | Questions courtes, puis un mini-brief validé |
| 1. Idée | 2 à 3 concepts, un concept développé et validé |
| 2. Plans | Découpage en plans numérotés (durée, cadrage, action, réplique, sons) |
| 3. Personnages | Fiches de référence en 4 vues, choix validé |
| 4. Décor et objets | Références du lieu et des objets, gros plans des détails |
| 5. Génération | Prompt en 10 blocs montré en entier, puis génération et contrôle |

## Contenu du dépôt

- [`SKILL.md`](SKILL.md) — la méthode complète : parcours collaboratif, règles de réalisme, fiche personnage, images de référence, structure de prompt en 10 blocs, génération, limites connues.
- [`skill.yaml`](skill.yaml) — le descripteur du skill (nom, titre, description, catégorie).

## Origine

Méthode adaptée, en formulation propre, du guide de [Billel (@billelxyz)](https://x.com/billelxyz) — [AI Realism using Muse 2 (FULL GUIDE)](https://x.com/billelxyz/article/2134231591895322866) (19 décembre 2026), lui-même inspiré d'un prompt de @gokayfem. Le test de validation (scène de refuge de montagne, fiche personnage et vidéo verticale de 15 secondes) est décrit dans le `SKILL.md`.

## Utilisation

Copiez `SKILL.md` et `skill.yaml` dans le dossier des skills de votre assistant (par exemple `~/workspace/custom-skills/videos-ultra-realistes/` pour Muse), puis demandez-lui une vidéo : le parcours démarre par les questions de cadrage.

## Licence

MIT — voir [`LICENSE`](LICENSE). L'attribution de la méthode d'origine à @billelxyz est appréciée.
