# Dimensions de la structure

## Dimensions globales de la structure

| Élément | Dimension |
|------|---|
| Largeur totale | 110 cm |
| Profondeur totale | 210 cm |
| Hauteur au fond | 205 cm |
| Hauteur à l’avant | 85 cm |
| Hauteur du filet (au fond) | 140 cm |

---

## Planche arrière (fond)

| Élément | Dimension |
|------|---|
| Largeur | 110 cm |
| Hauteur | 52 cm |
| Épaisseur | 10 cm |
| Largeur du trou central | 11 cm |

---

## Remarques
- Toutes les dimensions sont exprimées en centimètres.
- Les mesures sont prises hors tout (dimensions extérieures).

---

## Installation du nouveau panier

L’ensemble des mesures du panier a été relevé avec précision. Les dimensions de la face d’attache correspondent exactement à celles présentées sur l’image ci-dessus. Ces mesures servent de référence pour garantir un montage conforme et stable.

<img width="1287" height="1210" alt="image" src="https://github.com/user-attachments/assets/87850b81-05c4-47e0-b382-187e00273b82" />

Le panier sera fixé au centre de la planche de bois, en position la plus basse possible, afin d’optimiser l’alignement et la solidité de l’installation. Cette position a été choisie pour assurer une bonne répartition des contraintes mécaniques et faciliter l’utilisation.

Le fichier GeoGebra contenant l’intégralité des mesures et des repères utilisés pour cette installation est disponible [ici](https://bin.escartem.moe/2026/02/09/IKtzMe2EvF.ggb)

---

## Positionnement de la caméra

### Contraintes
- Champ de vision (FOV) : 45°
- Largeur à filmer : 1 m
- Caméra fixée contre une planche (pas inclinée vers le bas)
- Orientation du cône de vision : 45° par rapport à l’horizontale  
  → un bord du cône est vertical, l’autre est incliné

---

### Calcul de la distance / hauteur requise

On considère la largeur filmée comme l’ouverture horizontale du cône :

- Demi-largeur à couvrir : 0,5 m  
- Demi-FOV : 22,5°

Formule :

distance = (largeur / 2) / tan(FOV / 2)
distance = 0,5 / tan(22,5°) ≈ 1,21 m

---

### Résultat

- **Hauteur de la caméra par rapport à l’objet : ~1,21 m (avec marges)**
- **Angle de la caméra : 45° par rapport à l’horizontale**
- La caméra filme exactement **1 m de large**
- Le champ de vision démarre verticalement le long de la planche et s’ouvre vers le bas

Par rapport au FOV de la caméra, il faudra l'orienter de 1/2 du FOV afin de capturer la zone correctement

Ceci peut être visualisé par :

<img width="1386" height="1114" alt="image" src="https://github.com/user-attachments/assets/bd630867-3faa-4538-b6a1-62040420a972" />

En effet, l'angle de 45° fait qu'il s'agit d'un triangle isocèle, ce qui fait que nous avons un ratio 1:1 entre largeur de prise de vue et hauteur de la caméra. Cependant avec une marge on peut estimer 1m20 de hauteur par rapport au panier. Le fichier GeoGebra de la figure ce-dessus est [ici](https://bin.escartem.moe/2026/02/09/ugF7sTqrpW.ggb)
