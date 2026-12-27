# Grille d’audit d’un local informatique

Projet personnel d’audit simulé : contrôles physiques, environnementaux et sauvegardes d’un local informatique.

> **Scénario fictif.** L’entreprise, les constats et les preuves sont inventés. Ce document ne correspond à aucun audit réel et ne certifie aucune conformité.

**[Consulter la grille complète (PDF)](Makosso_grille_audit_local_informatique.pdf)**

## Objectif

Repérer les faiblesses d’un local informatique qui peuvent provoquer une intrusion, une panne, une perte de données ou un arrêt d’activité, puis proposer des actions priorisées.

## Le scénario

Atelier Numérique Sud est une entreprise fictive de 28 salariés. Son local d’environ 8 m² contient :

- une baie 24U avec panneau de brassage, switch 24 ports et routeur / pare-feu ;
- un serveur de fichiers et d’annuaire, et un serveur d’applications / virtualisation ;
- un NAS de sauvegarde, un onduleur et une climatisation murale.

## Méthode

1. Préparer les contrôles.
2. Observer les équipements.
3. Noter les preuves disponibles.
4. Proposer des actions.

Chaque point de contrôle indique la preuve attendue, le constat simulé, le risque et la recommandation.

Notation : conforme = 2 points, partiellement conforme = 1 point, non conforme = 0 point.

## Résultats

| Domaine | Conforme | Partiel | Non conforme |
|---|:---:|:---:|:---:|
| Accès physiques | 0 | 0 | 3 |
| Baie et câblage | 1 | 2 | 1 |
| Alimentation électrique | 1 | 0 | 2 |
| Température et ventilation | 0 | 2 | 1 |
| Protection incendie | 2 | 0 | 1 |
| Sauvegardes et restauration | 0 | 2 | 2 |
| **Total (20 contrôles)** | **4** | **6** | **10** |

**Score : 14 / 40 (35 %).** Cette notation est pédagogique.

## Plan d’action

| Priorité | Actions | Délai |
|---|---|---|
| P1 | Corriger la sauvegarde en échec | Immédiatement |
| P1 | Restreindre l’accès aux sauvegardes, créer une copie indépendante du local, tester une restauration | 7 jours |
| P1 | Sécuriser la porte, faire contrôler le branchement en cascade par un électricien | 7 jours |
| P2 | Capteur de température avec alerte, batterie de l’onduleur, extincteur et détection incendie, étiquetage des câbles | 30 jours |
| P3 | Registre des visiteurs et revue des accès | 60 jours |
| P3 | Tests de restauration et revue des sauvegardes | Chaque mois |

## Limites

Aucun test électrique, aucune coupure de service, aucun test d’intrusion et aucune manipulation de serveur. Dans une entreprise réelle, il faudrait l’accord du responsable du site et des personnes compétentes pour les contrôles sensibles.

## Pistes d’amélioration

- Rattacher chaque contrôle à un référentiel (guide d’hygiène informatique de l’ANSSI, ISO/IEC 27001).
- Formaliser une règle de sauvegarde 3-2-1.
- Adapter la grille à un site industriel.

## Auteur

Ezéchiel Makosso, étudiant en informatique à l’ESGI.
