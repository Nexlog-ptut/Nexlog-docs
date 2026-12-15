---
titre: Vision du projet Nexlog
statut: brouillon        # brouillon | en revue | validé
maj: 2026-12-15
---

# Vision

## En une phrase

**Nexlog est un SIEM léger qui surveille les journaux des postes et des serveurs, ne remonte que les alertes qui comptent, et les explique en français à des personnes qui ne sont pas forcément expertes en cybersécurité.**

## En un paragraphe

Les petites structures produisent autant de journaux de sécurité que les grandes, mais elles n'ont ni analyste ni outil pour les lire. Les SIEM existants sont soit lourds à installer et à faire tourner, soit pensés pour des spécialistes : ils génèrent beaucoup d'alertes, souvent en anglais, dont une grande partie sont des faux positifs. Nexlog prend le problème à l'envers. Il collecte un nombre limité de journaux bien choisis, applique un petit ensemble de règles documentées et réglées pour limiter le bruit, puis transforme chaque alerte en un message clair : ce qui s'est passé, pourquoi c'est important, quoi faire maintenant et quand appeler un expert.

## Nos trois promesses

| Promesse | Ce qu'elle veut dire | Comment on la prouvera |
| --- | --- | --- |
| **Léger** | Fonctionne sur un petit serveur ou un mini-PC, sans cluster ni grosse base de données | Mesure CPU, RAM, disque et événements/s, comparée à une solution de référence sur le même matériel (voir `02-exigences`) |
| **Moins de faux positifs** | Une alerte doit mériter d'être lue | Nombre d'alertes par poste et par jour, taux de faux positifs sur des scénarios rejoués (voir `07-tests`) |
| **Compréhensible** | Un non-spécialiste comprend l'alerte et sait quoi faire | Test de lecture d'alertes auprès de personnes non techniques (voir `07-tests`) |

Ces promesses ne sont acquises que lorsqu'un résultat de test les confirme. D'ici là, ce sont des objectifs.

## Pour qui ?

| Rôle | Qui | Ce qu'il attend de Nexlog |
| --- | --- | --- |
| **Utilisateur technique** | Technicien ou administrateur informatique généraliste, sans spécialité sécurité | Une installation simple, peu d'alertes inutiles, un dossier technique clair pour agir |
| **Lecteur non technique** | Responsable ou dirigeant d'une petite structure | Comprendre en quelques lignes s'il y a un problème et quel geste faire |

> Hypothèse : la cible principale est la petite et moyenne structure (TPE, PME, petite collectivité, association) qui n'a pas de service sécurité. À confirmer par les entretiens (`01-besoin/entretiens/`).

## Pourquoi maintenant ?

- **La pression réglementaire augmente** : le RGPD impose déjà de sécuriser les données et de documenter les violations ; la directive européenne NIS2 étend les obligations de sécurité et de signalement d'incidents à beaucoup plus d'organisations, et indirectement à leurs fournisseurs.
- **Les petites structures sont des cibles** : rançongiciels, comptes compromis, hameçonnage les touchent régulièrement, souvent sans qu'elles s'en aperçoivent à temps.
- **Les outils ne sont pas adaptés** : les solutions existantes supposent une équipe formée pour trier les alertes.

> À sourcer : chaque affirmation ci-dessus doit recevoir un chiffre récent avec son lien (Cybermalveillance.gouv.fr, ANSSI, CNIL, textes officiels) dans `01-besoin/problematique.md`.

## Ce que Nexlog n'est pas

Nexlog détecte et explique ; il ne bloque pas, ne remplace pas un antivirus ou un EDR, et ne rend pas une organisation « conforme » à une réglementation. Le détail est dans [`perimetre.md`](perimetre.md).
