---
title: Getaround Delay Dashboard
emoji: 🚗
colorFrom: indigo
colorTo: blue
sdk: static
pinned: false
---

# Dashboard Getaround – délai minimum entre deux locations

Aide le Product Manager à choisir le seuil (minutes) et le périmètre (toutes les voitures ou Connect seulement) d'un délai minimum entre deux locations : locations bloquées, revenu touché, cas problématiques évités.

L'onglet **Prix suggéré (API)** est un formulaire qui envoie une voiture à l'API de prédiction (FastAPI sur AWS Lambda, `POST /predict`) et affiche le prix journalier suggéré.

Application Streamlit exécutée directement dans le navigateur avec [stlite](https://github.com/whitphx/stlite) (premier chargement : 20 à 40 secondes).

Projet Jedha (bloc 5, CDSD) – Gianni Murru.
