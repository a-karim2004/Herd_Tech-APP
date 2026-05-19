# Hear_Tech

Description
- Hear_Tech est une interface front-end statique pour la gestion d'un cheptel (tableau de bord, carte, suivi, stockage, tâches, notifications). Le projet est constitué de pages HTML et d'un fichier CSS, utilisant Bootstrap et des icônes Bootstrap.

Points clés
- Type: Site statique (HTML/CSS)
- Technologies: HTML5, CSS3, Bootstrap 5, Bootstrap Icons
- Structure: pages multiples (dashboard, cheptel, stockage, suivi, tâches, notifications)

Structure du projet
- `index.html` : Page principale / tableau de bord
- `cheptel.html` : Gestion du cheptel
- `stok.html` : Gestion du stockage
- `suivi.html` : Page de suivi du bétail
- `tache.html` : Gestionnaire de tâches
- `not.html` : Page de notifications
- `co.html` : Page de connexion / déconnexion
- `style.css` : Feuille de styles principale
- `image_icon/Images/Icons/` : Dossier d'icônes et images

Installation & Aperçu
- Ce projet est statique — il suffit d'ouvrir `index.html` dans un navigateur pour visualiser l'interface.
- Pour servir localement (recommandé pour éviter les problèmes de chemins et CORS), lancez un serveur HTTP simple dans le dossier du projet :


Remarques techniques
- Le projet utilise des liens CDN pour Bootstrap et les icônes — pas de dépendances locales nécessaires.
- Les chemins d'images dans `index.html` montrent des variations (`/image_icon/...` et `image_icon/...`). Vérifiez les chemins relatifs (préférer sans slash initial) si vous servez depuis un sous-dossier.
- Certaines références (ex: `./Icons/Cheptel.svg`) semblent pointer vers un dossier `Icons` non listé dans la racine. Vérifiez la hiérarchie des images et corrigez les chemins si des icônes ne s'affichent pas.

Améliorations suggérées
- Regrouper toutes les icônes/images dans un seul dossier et uniformiser les chemins relatifs.
- Ajouter un petit script `start.sh` ou un `package.json` si vous souhaitez des commandes de développement (live-reload).
- Documenter les conventions de nommage et la structure des pages pour faciliter la maintenance.

Contribuer
- Créez une issue ou ouvrez une Pull Request pour proposer des corrections ou améliorations.

Licence
- Ajoutez la licence de votre choix (par exemple MIT) si vous prévoyez de partager publiquement.

Contact
(email mamanemoussaabdoulkarim17@gmail.com)
- ![](./co1.png)
- Projet réalisé par [A-karim] dans le cadre de la formation Codeloccol.



