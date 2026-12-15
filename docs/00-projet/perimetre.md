---
titre: Périmètre du projet Nexlog
statut: en revue        # brouillon | en revue | validé
maj: 2026-12-15
---

# Périmètre

Ce document fixe les limites de Nexlog. Toute fonctionnalité qui n'apparaît pas ici est **hors périmètre** tant qu'une décision écrite (ADR) ne l'ajoute pas.

Légende des priorités :

- **POC** : indispensable, réalisé et démontré dans le projet.
- **Souhaitable** : réalisé si le temps le permet, après le POC.
- **Évolution** : imaginé pour un futur produit, non réalisé dans le projet.

## Ce que Nexlog fait

| Domaine | Fonction | Priorité |
| --- | --- | --- |
| Collecte | Agent Windows : journaux Sécurité, Système et les canaux nécessaires aux règles (ex. Defender, PowerShell) | POC |
| Collecte | Agent Linux : authentification, syslog / journald | POC |
| Collecte | Transport chiffré et authentifié entre agents et serveur | POC |
| Collecte | Surveillance de l'état des agents (alerte si un agent ne donne plus de nouvelles) | POC |
| Collecte | Mise en tampon locale si le serveur est injoignable | Souhaitable |
| Collecte | Configuration d'audit fournie (stratégie Windows prête à appliquer) | Souhaitable |
| Analyse | Normalisation des événements dans un format commun | POC |
| Analyse | Moteur de règles (règles fournies + règles personnalisées) | POC |
| Analyse | Pack de règles essentielles documentées (une page par règle) | POC |
| Faux positifs | Regroupement des doublons et seuils par règle | POC |
| Faux positifs | Liste blanche (ex. compte de sauvegarde, tâche connue) | Souhaitable |
| Faux positifs | Corrélations simples (ex. plusieurs échecs puis une réussite) | Souhaitable |
| Faux positifs | Mode apprentissage du comportement normal | Évolution |
| Alertes | Niveaux de criticité (ex. faible / moyen / élevé) avec critères écrits | POC |
| Alertes | Explication en français en 4 blocs : que s'est-il passé, pourquoi c'est important, que faire, quand appeler un expert | POC |
| Alertes | Deux niveaux de lecture (simple / technique) | Souhaitable |
| Alertes | Notification par e-mail | POC |
| Alertes | Notification par SMS ou messagerie d'équipe | Évolution |
| Interface | Interface web : liste des alertes, détail, changement de statut (nouvelle, en cours, résolue, faux positif) | POC |
| Interface | Tableau de bord de synthèse | Souhaitable |
| Interface | Rapport périodique d'une page | Évolution |
| Sécurité | Authentification et rôles sur l'interface | POC |
| Sécurité | Double authentification | Souhaitable |
| Sécurité | Durée de conservation configurable et purge automatique | Souhaitable |
| Démo | Scénarios d'attaque rejouables pour tester les règles | POC |
| Démo | Mesures de performance sur le matériel cible | POC |

> À faire : relier chaque ligne à une exigence numérotée de `02-exigences/` une fois celles-ci rédigées.

## Ce que Nexlog ne fait pas

| Hors périmètre | Pourquoi |
| --- | --- |
| **Bloquer une attaque** (isoler un poste, tuer un processus) | Nexlog observe et alerte. Agir automatiquement demande un EDR, avec des risques de casse que le projet ne peut pas assumer |
| **Remplacer un antivirus ou un EDR** | Nexlog lit les journaux ; il n'analyse pas les fichiers ni la mémoire |
| **Surveillance 24 h/24 par des analystes** | Nexlog n'est pas un SOC. Il détecte en continu, mais quelqu'un doit lire et traiter les alertes |
| **Rendre une organisation conforme** (RGPD, NIS2, ISO 27001) | Nexlog peut aider à détecter, dater et documenter des incidents ; la conformité dépend de bien d'autres mesures |
| **Collecter les journaux cloud** (Microsoft 365, Google Workspace) | Hors POC ; à étudier comme évolution |
| **Collecter les équipements réseau** (pare-feu, box, switch) | Hors POC ; à étudier comme évolution |
| **Analyse approfondie après incident** (forensique) | Nécessite des outils et compétences spécifiques |
| **Intelligence artificielle générative** pour rédiger les alertes | Choix de fiabilité : les explications sont des textes écrits et vérifiés par l'équipe, remplis avec les données réelles |

## Contraintes qui bornent le projet

- **Équipe** : étudiants, sur le temps du projet tutoré, avec des dates de rendu fixes.
- **Matériel** : un serveur léger (mini-PC ou machine virtuelle) et quelques postes de test.
- **Démonstration** : tout ce qui est affiché comme réalisé doit pouvoir être montré en direct.

## Règle de changement de périmètre

Ajouter ou retirer une fonction POC demande une ADR (`adr/`) qui précise ce qu'on gagne, ce qu'on abandonne et l'impact sur le planning. 

> À compléter ...
