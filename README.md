# Révision — APK qui suit automatiquement le site

## Comment les mises à jour fonctionnent

L'application Android est configurée pour ouvrir directement le site publié à cette adresse :

https://cugatylann-ai.github.io/3eREVISEomega/

Donc, quand tu modifies le site et que GitHub Pages publie les changements, l'application installée affiche le site mis à jour à son prochain chargement, sans devoir réinstaller un nouvel APK. **Une connexion Internet est nécessaire.**

Une nouvelle compilation APK reste utile si tu modifies des éléments propres à Android (icône, permissions ou fonctionnalités natives), pas pour les modifications ordinaires du site.

## Installer les fichiers dans le dépôt

1. Décompresse ce ZIP.
2. Copie son contenu dans le dépôt `https://github.com/cugatylann-ai/3eREVISEomega` sur la branche `main`, en gardant les dossiers (`www/` et `.github/workflows/`).
3. Remplace le `index.html` à la racine du dépôt par celui fourni ici.
4. Enregistre/valide les changements. GitHub Pages publiera le site.
5. Le workflow **Construire et publier l'APK Android** est lancé sur les changements de `main`. Dans GitHub, ouvre **Actions** et vérifie qu'il termine avec une coche verte. Il publie un APK dans une Release.

## Télécharger l'APK

Après la première compilation réussie, télécharge l'APK ici :

https://github.com/cugatylann-ai/3eREVISEomega/releases/latest/download/revision.apk

Sur Android, ouvre le fichier téléchargé et autorise si nécessaire l'installation depuis le navigateur ou le gestionnaire de fichiers.

## À savoir

Je ne peux pas pousser les fichiers dans ton compte GitHub ni lancer le workflow à ta place depuis cette conversation. L'APK téléchargeable n'existera qu'après une compilation réussie dans GitHub Actions.
