# BMS_Project — Battery Management System

Ce dépôt contient le développement d'un **Battery Management System (BMS)**, incluant le code embarqué (microcontrôleur **STM32**) ainsi que la documentation et le rapport du projet.

## 📌 Description

Un BMS (Battery Management System) est un système électronique chargé de surveiller et de protéger une batterie (typiquement Li-ion/LiPo), en assurant notamment :
- la mesure de tension/courant/température des cellules,
- la protection contre la surcharge, la décharge profonde et le court-circuit,
- l'équilibrage des cellules (balancing),
- l'estimation de l'état de charge (SOC).

*(À adapter/compléter selon les fonctionnalités réellement implémentées dans ce projet.)*

## 📂 Structure du dépôt

```
BMS_Project/
├── codes/
│   └── Codes_du_projet.pdf        # Code source / listing du projet (STM32)
├── rapport/
│   ├── Rapport_Bms.pdf            # Rapport détaillé du projet
│   └── Presentation_BMS_compressed.pptx  # Support de présentation
└── README.md
```

## 🛠️ Technologies utilisées

- **STM32** (microcontrôleur ARM Cortex-M)
- **STM32CubeIDE / STM32CubeMX** *(à confirmer selon l'environnement utilisé)*
- Langage **C/C++** pour le firmware embarqué

## 🚀 Pour aller plus loin

- Consulter `rapport/Rapport_Bms.pdf` pour la description complète du fonctionnement, des choix de conception et des résultats.
- Consulter `rapport/Presentation_BMS_compressed.pptx` pour un résumé visuel du projet.
- Consulter `codes/Codes_du_projet.pdf` pour le détail du code source.

## 👤 Auteur

**billelvis6**

