# Souffle de l'Aube

Jeu d'action à la troisième personne réalisé dans Unreal Engine 5.8.
Une nuit, dans une rue japonaise, des démons attaquent. Survivez, battez-les tous
et affrontez le boss pour voir l'aube se lever.

Projet de Jérémie Montembeault, cours 420-5J3-SO (Développement d'un jeu vidéo),
Cégep de Sorel-Tracy.

## Comment jouer

1. Ouvrir `SouffleDeLAube.uproject` avec Unreal Engine 5.8.
2. La carte principale est `L_Showcase` (elle s'ouvre par défaut).
3. Cliquer sur Play.

## Contrôles

| Touche | Action |
|---|---|
| WASD | Se déplacer |
| Souris | Caméra |
| Espace | Sauter |
| Clic gauche | Attaque (combo de 3 coups) |
| 1 | Souffle : attaque de zone (coûte 50 de Souffle) |
| Q | Esquive (invincible pendant l'esquive) |

## Fonctionnalités

- **Combat avec « juice »** : combo de 3 coups, tremblement de caméra, hit stop,
  ralentissement pendant l'attaque.
- **Jauge de Souffle** : se remplit en frappant, permet une attaque de zone puissante.
- **Esquive** du joueur, et esquive aléatoire des démons.
- **Stun** : le joueur et les démons sont étourdis quand ils sont frappés.
- **IA des démons (Behavior Tree)** :
  - vision (AI Perception) ;
  - patrouille quand ils ne voient pas le joueur ;
  - recherche à la dernière position connue ;
  - en combat, ils regardent toujours le joueur, se déplacent de côté, puis attaquent ;
  - animations de déplacement de côté et à reculons (Blend Space).
- **Boss** : plus gros, 300 points de vie, et une attaque spéciale au sol choisie au hasard.
- **Mort en ragdoll** des démons.
- **Interface** : barres de Vie et de Souffle, écran de défaite et écran de victoire.

## Crédits

- Moteur et personnages de base : Unreal Engine (Epic Games), Manny et Quinn.
- Animations : Mixamo (Adobe).
- Décor : Stylized Japanese Street et autres ressources Fab / Quixel Megascans.
- Katana : « Katana » par Joan Lahoz (Fab), licence Creative Commons CC-BY.
