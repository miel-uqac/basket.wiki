## Configuration du Raspberry Pi pour l’accélération IA

### 1. Contexte et limitations initiales

Le Raspberry Pi utilisé dans le projet est équipé d’un accélérateur IA Hailo (AI Kit / AI HAT). Avant son utilisation, la détection d’objets était exécutée exclusivement sur le CPU principal du Raspberry Pi.
Avec cette configuration, les performances obtenues sur des modèles de détection génériques, tels que YOLOv5, étaient très limitées, atteignant seulement quelques images par seconde. Ces performances étaient insuffisantes pour une utilisation fiable en conditions réelles.

L’objectif de cette phase était donc d’activer et de configurer correctement l’accélérateur Hailo afin de déporter l’inférence IA sur une puce spécialisée.

Les éléments ci-dessous proviennent tous de la doc [officielle raspberry pi](https://www.raspberrypi.com/news/how-to-set-up-the-raspberry-pi-ai-kit-with-raspberry-pi-5/)

---

### 2. Identification du matériel et problème de documentation

Une confusion initiale est apparue concernant le matériel exact utilisé. Raspberry Pi a commercialisé successivement un **AI Kit**, puis un **AI HAT**, tout en rendant la documentation du AI Kit moins visible.
Bien que ces deux produits reposent sur une puce Hailo similaire, leur procédure de configuration diffère légèrement, notamment au niveau de l’activation du bus PCIe et des dépendances logicielles.

Il a donc été nécessaire d’adapter la procédure en fonction du matériel réellement présent.

---

### 3. Activation du PCIe Gen 3.0

La puce Hailo communique avec le Raspberry Pi 5 via l’interface PCIe. Par défaut, le bus PCIe n’est pas configuré en mode Gen 3.0, ce qui limite la bande passante disponible.

La configuration a été effectuée via l’outil de configuration du Raspberry Pi :

```bash
sudo raspi-config
```

Dans le menu :

* `Advanced Options`
* `PCIe Speed`
* activation du mode **PCIe Gen 3.0**

Cette configuration permet d’augmenter le débit entre le SoC et l’accélérateur Hailo.
Une fois la modification appliquée, le redémarrage du système est nécessaire :

```bash
sudo reboot
```

---

### 4. Mise à jour du système et du firmware

Le Raspberry Pi fonctionne sous **Raspberry Pi OS Trixie**. Avant l’installation des composants Hailo, le système a été entièrement mis à jour afin d’assurer la compatibilité avec les pilotes et outils requis.

Les commandes suivantes ont été exécutées :

```bash
sudo apt update
sudo apt full-upgrade -y
```

Le firmware du Raspberry Pi a ensuite été mis à jour afin de garantir une prise en charge correcte du matériel PCIe :

```bash
sudo rpi-eeprom-update -a
sudo reboot
```

---

### 5. Installation des dépendances Hailo

Certaines dépendances sont nécessaires pour le bon fonctionnement du module Hailo, notamment pour la gestion des modules noyau.

Installation de `dkms`, utilisé pour compiler et gérer les modules noyau :

```bash
sudo apt install dkms
```

Installation du package Hailo regroupant les bibliothèques, pilotes et outils nécessaires :

```bash
sudo apt install hailo-all
```

Une fois l’installation terminée, un redémarrage est requis afin de charger correctement les modules :

```bash
sudo reboot
```

---

### 6. Vérification de l’installation de la puce Hailo

Après redémarrage, la reconnaissance correcte de la puce Hailo a été vérifiée à l’aide de l’outil de contrôle fourni :

```bash
hailortcli fw-control identify
```

Cette commande permet de :

* détecter le périphérique sur le bus PCIe,
* afficher la version du firmware,
* confirmer l’architecture de la puce (Hailo-8 / Hailo-8L).

L’affichage des informations complètes du périphérique confirme que l’accélérateur IA est correctement installé et opérationnel.

---

### 7. Installation et test de la caméra

Avant d’intégrer la caméra dans le pipeline IA, les outils caméra officiels ont été installés :

```bash
sudo apt update
sudo apt install rpicam-apps
```

Un test simple a ensuite été réalisé afin de vérifier le bon fonctionnement de la caméra :

```bash
rpicam-hello
```

Ce test permet de valider :

* la détection de la caméra,
* la capture vidéo en temps réel,
* l’absence de problème matériel ou logiciel côté caméra.

---

### 8. Mise en place de l’environnement de test Hailo

Afin de tester l’accélération IA, les exemples officiels Hailo pour Raspberry Pi 5 ont été utilisés.

Clonage du dépôt :

```bash
git clone https://github.com/hailo-ai/hailo-rpi5-examples
cd hailo-rpi5-examples
```

Installation des dépendances et configuration de l’environnement :

```bash
./install.sh
```

Activation de l’environnement virtuel et des variables nécessaires :

```bash
source setup_env.sh
```

---

### 9. Test de détection avec un modèle Hailo

Un premier test de détection a été effectué à l’aide d’un pipeline simple fourni dans les exemples :

```bash
python basic_pipelines/detection_simple.py
```

Pour l'instant, le test n'a abouti a aucun résultat par manque de configuration, d'autres erreurs sont à résoudre et cette page sera mise à jour dans le futur.
