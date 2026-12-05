COMPRESSION LAB — VERSION AMELIOREE

Installation :
1. Ouvrir un terminal dans le dossier du projet.
2. Installer Flask : python -m pip install -r requirements.txt
3. Lancer : python app.py
4. Ouvrir : http://127.0.0.1:5000

Fichiers :
- app.py : serveur Python Flask
- templates/index.html : interface HTML et moteur JavaScript
- static/css/style.css : styles CSS
- requirements.txt : dépendance Flask

Bootstrap 5.3.3 est chargé par CDN (connexion Internet nécessaire).
Le traitement de compression reste exécuté dans le navigateur avec JavaScript ;
Flask sert l'interface web. Les codecs sont des réimplémentations simplifiées
à but pédagogique, et non les encodeurs officiels des formats cités.
Le niveau n est maintenant réglable de 1 à 10. Les niveaux élevés peuvent
augmenter le temps de calcul et la mémoire utilisée.

Audio : 3 lecteurs (original, compressé, décompressé) ; Zstandard, Zlib et Lzip ajoutés en audio sans perte ;
taux de compression et gain d’espace affichés pour l’image et l’audio. Aucune bibliothèque de compression n’est utilisée.
