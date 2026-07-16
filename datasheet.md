# Datasheet — Adult Income enrichi (Athéna RH v1.0.0)

> Document accompagnant le dataset livré à Athéna RH.
> **Modèle Gebru et al. (2018), 7 sections, 2 pages max.**
> Signée binôme.

**Auteurs** : Étienne, Franck
**Date** : 16/07/2
**Version** : v1.0.0

## 1. Motivation

Fiches employé de l'entreprise. 
Rédigé par le département ressources humaines (Athéna RH), dont les managers de ressources (commentaires). 


## 2. Composition

| Aspect              | Valeur                                                                |
|---------------------|-----------------------------------------------------------------------|
| Nombre de lignes    | 32561                                                                 |
| Nombre de colonnes  | 16 (14 features UCI + cible `income` + `manager_comments` synthétique) |
| Cible               | `income` : `<=50K` / `>50K`                                           |
| Distribution cible  |  <=50K : 76% ;  >50K 24%                                              |
| Variables sensibles | `sex`, `race`, `native_country`, `marital_status`                     |

**Schéma des colonnes** :

| Colonne | Type | Note |
|---|---|---|
| `age` | int | 17 — 90 |
| `workclass` | str | Statut de travail (9 modalités) |
| `education` | str | Diplôme (16 modalités) |
| `marital_status` | str | ⚠️ Sensible |
| `occupation` | str | Profession (15 modalités) |
| `relationship` | str | Position familiale (6 modalités) |
| `race` | str | ⚠️ Sensible (5 modalités) |
| `sex` | str | ⚠️ Sensible binaire |
| `capital_gain` / `capital_loss` | int | Très asymétriques (médiane 0) |
| `hours_per_week` | int | 1 — 99 |
| `native_country` | str | ⚠️ Sensible (40+ modalités) |
| `income` (cible) | str | `<=50K`, `>50K` |
| `manager_comments` | str | Texte libre **avec PII** — à anonymiser en async |


**Résumé verdict éthique** :
- DI le plus problématique : 
  - age (0.04), défavorable pour les 17-25 ans 
- Intersectionnalités notables : 
  - sex et race (0.16), défavorable pour les femmes noires et les femmes other races

**Risque PII avec la section manager_comments** 
- présence d'infrmations sensibles (noms, dates, adresses email, téléphones, IBAN partiels)
- => nécessité d'anonymisation 

## 3. Processus de collecte

Origine UCI Adult Census 1994 + enrichissement Athéna RH 2026.

## 4. Preprocessing appliqué

Indentification des variables sensibles.  
Pour l'âge, choix de tranches d'âge. Choix des groupes by
Pas de gestion des valeurs nulles, exclues du calcul.  
Calcul des disparate impact, à partir des selection rate, notamment l'intersectionnalité de deux variables.


## 5. Usages prévus / à éviter

**Usages prévus** :
- Faire un outil d'aide à la décision RH. 
- Prédire le niveau de revenu d'une personne (supérieur, inférieur à 50k ), à partir de son profil. 

**Usages à éviter** :
- Utilisation du dataset sans anonymisation.

## 6. Distribution

- Destinataire : Athéna RH (Laurence Béthencourt, DPO)
- Format : Parquet snappy
- Conditions : ...

## 7. Maintenance

- Mainteneur·euses : <prénom1>, <prénom2>
- Version : v1.0.0 — <date>
- Signaler un problème : ...

---

*Datasheet produite en binôme dans le cadre du brief M2-B2 ATOS.*