## Zone de capture

Il est essentiel de définir précisément la zone que l’on souhaite capturer à l’aide de la caméra. Dans la configuration initiale de la structure, celle-ci comporte deux paniers disposés côte à côte, pour une largeur totale d’environ 90 cm d’un bord à l’autre de la planche support.

Cette disposition impose donc une zone de capture relativement large, ce qui a un impact direct sur le positionnement et la hauteur nécessaire de la caméra.

![image](https://github.com/user-attachments/assets/3e0e9fac-aa80-46e3-ada0-db1c69783ced)

---

## Champ de vision (FOV) de la caméra

Afin de déterminer les distances et le positionnement idéaux pour la prise de vue, il est nécessaire de connaître précisément le champ de vision (FOV) de la caméra. D’après la documentation constructeur, la lentille de 6 mm est censée offrir une ouverture allant jusqu’à 55°.

Cependant, des tests pratiques ont été réalisés à l’aide d’une règle de 30 cm et d’un repère de 85 cm, placés à différentes distances de l’objectif. En observant les dimensions maximales visibles dans le cadre et leur distance à la caméra, il a été possible de construire un modèle géométrique permettant d’estimer le FOV réel. Ces mesures ont conduit à un angle d’ouverture effectif d’environ 48°, inférieur à la valeur annoncée.

![image](https://github.com/user-attachments/assets/49be3733-9f29-49e9-80f3-3d1c3bc56508)

![image](https://github.com/user-attachments/assets/2bd662a1-3c0e-417a-858c-c53499ea5b2b)

---

## Conséquences sur le positionnement de la caméra

En supposant que l’objectif soit de capturer l’intégralité des deux paniers dans le champ de vision, les calculs indiquent que la caméra devrait être positionnée à environ 1 m au-dessus des paniers. Cette hauteur est jugée trop importante et peu compatible avec les contraintes mécaniques et pratiques du projet.

Une modification de la structure est donc envisagée. Celle-ci consisterait à supprimer l’un des deux paniers pour n’en conserver qu’un seul, positionné au centre. Cette configuration présente plusieurs avantages :

* simplification de la reconnaissance des objets,
* réduction de la largeur de la zone à filmer,
* diminution de la hauteur nécessaire pour placer la caméra,
* amélioration potentielle de la précision globale du système.

![image](https://github.com/user-attachments/assets/c8836ae1-8d2c-4a92-81bc-9a680ccab381)

---

## Observations complémentaires

Des recherches sont toujours en cours afin de comprendre l’écart entre l’angle d’ouverture mesuré et celui spécifié dans la documentation. Il est toutefois à noter que la lentille utilisée est déjà identifiée comme ayant un champ de vision relativement étroit sur ce modèle de caméra, ce qui pourrait expliquer en partie cette différence.

---
