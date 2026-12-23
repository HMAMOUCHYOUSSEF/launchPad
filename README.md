# LaunchPad - système d'information (Projet SI&BD 2026-2027, filière BI&A)

> Cas pédagogique fictif : le programme LaunchPad, les personnes et les données sont inventés.

## Équipe

| Membre | Rôle dans l'équipe | Compte GitHub |
|---|---|---|
| Mohamed BOUHADI | Développement / Base de données | [@mohamedbouhadi541-hash](https://github.com/mohamedbouhadi541-hash) |
| Youssef HMAMOUCH | Développement / Intégration | [@HMAMOUCHYOUSSEF](https://github.com/HMAMOUCHYOUSSEF) |
| Zaid OUALAARBI | BI / Tableaux de bord | [@ozaid2268-cpu](https://github.com/ozaid2268-cpu) |
| Nada BELOKDA | Frontend / Documentation | [@nada-bl](https://github.com/nada-bl) |

Enseignant : Pr. Y. ALAMI

Variante : **V08** - secteur : **Agritech**

- Règle ajoutée (RG29) : un évaluateur note au plus 25 dossiers par édition.
- Indicateur imposé : sévérité des évaluateurs, soit l'écart entre leur note et la note finale du dossier.

## Présentation

LaunchPad est un programme d'incubation qui accompagne chaque année des élèves ingénieurs de dix écoles marocaines, de la première idée à la première levée de fonds. Le système d'information remplace les formulaires, fichiers Excel et courriels actuels. Il suit chaque équipe tout au long de son parcours : candidature, présélection, hackathon, incubation, Demo Day et financement.

| Acteur | Ce que le système lui permet de faire |
|---|---|
| Candidats et chefs d'équipe | S'inscrire, rejoindre une équipe, suivre leur dossier, répondre à une offre, déposer leurs livrables |
| Évaluateurs | Noter en ligne les dossiers qui leur sont confiés |
| Mentors | Enregistrer leurs séances et leur avis de fin d'incubation |
| Coordination | Gérer une édition de bout en bout, des candidatures au Demo Day |
| Responsable des partenariats | Gérer les mentors, les investisseurs et les financements signés |
| Direction | Consulter le tableau de bord, sans données nominatives |

La base reprendra aussi l'historique des cinq éditions, de 2022 à 2026 : 5 680 candidatures et 3 100 évaluations.

## Documents

| Document | Contenu | Fichier |
|---|---|---|
| Cahier des charges | Existant, acteurs, flux, 29 règles de gestion, contradictions, besoins et indicateurs | [`docs/Cahier_des_charges_V08.pdf`](docs/Cahier_des_charges_V08.pdf) |
| Modélisation conceptuelle | MCT, dictionnaire des données, dépendances fonctionnelles et GDF, MCD | [`docs/Rapport_seance2_MCT_MCD_Dictionnaire_GDF.pdf`](docs/Rapport_seance2_MCT_MCD_Dictionnaire_GDF.pdf) |
| Source du MCD | Fichier Mocodo : 15 entités et 17 associations | [`docs/launchpad.mcd`](docs/launchpad.mcd) |

![Modèle conceptuel des données](docs/MCD_LaunchPad.png)

## Avancement

- [x] Séance 1 - Cadrage : cahier des charges
- [x] Séance 2 - Conception : MCT, dictionnaire, GDF et MCD
- [ ] Séance 3 - Modèle logique : MOT, MLD normalisé et script SQL
- [ ] Séance 4 - Base de données : règles programmées, rôles et reprise de l'historique
- [ ] Séance 5 - Application, vues des indicateurs et tableau de bord

## Organisation du dépôt

| Dossier | Contenu |
|---|---|
| `docs/` | Cahier des charges, modèles et rapports, avec leurs sources |
| `sql/` | Scripts numérotés : schéma, règles, vues des indicateurs, historique, rôles et tests |
| `app/` | Application Streamlit |
| `bi/` | Tableau de bord et fiche de définition des indicateurs |

## Liens

- Application Streamlit : (lien à ajouter)
- Tableau de bord : fichier `.pbix` dans `bi/`, ou lien Looker Studio : (lien à ajouter)
- Tableau GitHub Projects : (lien à ajouter)

## Mode d'emploi

> À partir des séances 4 et 5, quand la base et l'application seront disponibles.

1. Reconstruire la base : exécuter les scripts de `sql/` dans l'ordre de leur numéro.
2. Lancer l'application : voir `app/README.md`.
3. Se connecter avec un compte de démonstration. Les identifiants sont fictifs :

| Rôle | Identifiant fictif | Mot de passe fictif |
|---|---|---|
| Coordination | `coord_demo` | `demo1234` |
| Évaluateur | `eval_demo` | `demo1234` |
| Mentor | `mentor_demo` | `demo1234` |
| Direction | `direction_demo` | `demo1234` |

## Données personnelles

Les données sont fictives mais traitées comme des données réelles, selon la loi 09-08. Le tableau de bord n'affiche ni nom, ni e-mail, ni téléphone.

## Déclaration d'usage de l'IA générative

| Outil | Pour quoi faire | Parties du rendu concernées | Vérification faite par l'équipe |
|---|---|---|---|
| Claude (Claude Code) | Analyse du dossier fourni, contrôle des données historiques, rédaction et mise en page du cahier des charges | `docs/Cahier_des_charges_V08.pdf` | (à compléter) |
| Claude (Claude Code) | Proposition et rédaction du MCT, du dictionnaire, du GDF et du MCD | `docs/Rapport_seance2_MCT_MCD_Dictionnaire_GDF.pdf`, `docs/launchpad.mcd` | (à compléter) |
| ChatGPT / Claude | Aide à la rédaction du README, explications Git, débogage | `README.md` | (à compléter) |
