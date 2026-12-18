# SEB-LECTEUR FABLES

Lecteur web de fables : deux lecteurs en parallèle, chacun avec 3 voix tirées au hasard (sans répétition) dans sa propre banque de sons, mix indépendant, égalisation du volume perçu, automix temps réel, enregistrement du mix final en `FABLE.wav`.

Version web du patch Max `LecteurFABLES.maxpat`.

## Lancer en local

```
python3 -m http.server 8801
```

puis ouvrir http://localhost:8801 (un serveur est nécessaire : la page charge les fichiers audio listés dans `liste.json`).

## Fichiers

- `index.html` : toute l'application
- `liste.json` : banques de sons (`A` = lecteur 1, `B` = lecteur 2)
- `*.mp3`, `*.m4a` : les fables
