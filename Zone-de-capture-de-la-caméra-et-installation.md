# Caméra et zone de capture

## 1. Définition de la zone à filmer

La configuration initiale comportait deux paniers (~90 cm de large).  
Cela imposait une hauteur de caméra trop importante.

Configuration retenue :
- un seul panier centré,
- largeur utile à filmer : 1 mètre.

Cette largeur détermine directement la hauteur minimale de la caméra.

---

## 2. Champ de vision (FOV) réel

Lentille utilisée : 6 mm  
FOV constructeur annoncé : 55°

Des mesures pratiques ont été réalisées avec des repères physiques.
Le modèle géométrique obtenu donne un FOV réel ≈ 48°.

Images des mesures :

![Mesure FOV 1](https://github.com/user-attachments/assets/49be3733-9f29-49e9-80f3-3d1c3bc56508)

![Mesure FOV 2](https://github.com/user-attachments/assets/2bd662a1-3c0e-417a-858c-c53499ea5b2b)

GeoGebra (mesures FOV) :  
https://bin.escartem.moe/2026/02/09/BpVYtMfGpP.ggb

---

## 3. Calcul de la hauteur de la caméra

Données :

- Largeur à couvrir : 1 m
- Demi-largeur : 0,5 m
- FOV mesuré : 48°
- Demi-FOV : 24°

Formule :

distance = (largeur / 2) / tan(FOV / 2)

distance = 0,5 / tan(24°) ≈ 1,12 m

Pour intégrer une marge mécanique et visuelle :

**Hauteur retenue ≈ 1,20 m au-dessus du panier**

---

## 4. Orientation de la caméra

Contraintes :

- Caméra fixée contre une planche
- Non inclinée vers le bas
- Orientation du cône : 45° par rapport à l’horizontale

Dans cette configuration, on obtient un triangle proche d’un isocèle :
- largeur capturée ≈ hauteur de positionnement

Schéma de principe :

![Position caméra](https://github.com/user-attachments/assets/90f7a7e2-53e7-4f3b-9f06-41ce788e6ceb)

GeoGebra (position caméra) :  
https://bin.escartem.moe/2026/02/09/ugF7sTqrpW.ggb

## 5. Installation

Il faut maintenant faire tenir la caméra sur la structure, une planche de bois simple à été trouvée au dimensions 107cm x 9cm, l'installation serait donc la suivante :

![img](https://github.com/user-attachments/assets/c60f6744-81c6-434a-bab8-be76b04bfb3a)

