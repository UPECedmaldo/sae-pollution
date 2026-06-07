# 🌍 Implémentation d'un besoin client – SAE 1.01 & 1.04

> Application web d’analyse des concentrations de polluants sur le territoire national.

## 📌 Contexte

Ce projet a été réalisé dans le cadre de ma **Bachelor Universitaire de Technologie (BUT) en Informatique**.  
Il s’inscrit dans la continuité de la **SAE 1.04** (conception d’une base de données) et de la **SAE 1.01** (implémentation d’une interface web).

L’objectif était de répondre aux besoins d’une **startup spécialisée dans la transition écologique** :  
fournir une interface utilisateur permettant de sélectionner, visualiser et analyser des **concentrations de polluants** issues de différentes sources de mesures réparties sur le territoire français.

---

## 👥 Équipe

Le projet a été développé par une équipe de 5 étudiants :

- Hugo ALVES MIRANDA  
- Mérie ANNANELIVOUA  
- Hasmir BOINALI  
- Edmaldo GASPARD  
- Naiyma GEORGE  

(Le développement de l’interface web a principalement reposé sur Hugo, Edmaldo et Naiyma.)

---

## 🎯 Fonctionnalités principales

L’application web permet :

- ✅ Visualisation des tables de la base de données  
- ✅ Filtrage des données par :
  - Polluant
  - Site de mesure
  - ZAS (Zone d'Action Sanitaire)
  - Organisme (AASQA)
- ✅ Filtrage temporel (par date)
- 🔜 Analyse statistique des mesures (moyenne, écart-type, min, max) – en cours

---

## 🛠️ Technologies utilisées

| Composant       | Technologie                          |
|----------------|--------------------------------------|
| Backend / Web  | Python, Flask                        |
| Base de données| PostgreSQL (via SAE 1.04)            |
| Visualisation  | Matplotlib (statistiques)            |
| Interface UI   | HTML / CSS (issues d’une maquette Figma) |
| Outils         | DBeaver, Git, Terminal Python        |

---

## 🚀 Installation et exécution

### 1. Cloner le dépôt

```bash
git clone https://github.com/votre-utilisateur/sae-pollution.git
cd sae-pollution