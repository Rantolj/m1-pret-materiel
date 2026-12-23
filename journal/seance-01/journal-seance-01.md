# Journal de la séance 1 : HTML, CSS et Bootstrap

| | |
|---|---|
| **Numéro ETU** |ETU003390 |
| **Nom et prénom** |TSIMANDRESY Lanjaniaina Miranto |
| **Date** | 22/12/2026|
| **Durée réelle** | 18:59|
| **Dépôt public** |https://github.com/Rantolj/m1-pret-materiel |
| **Chemin de ce journal** | `journal/seance-01/journal-seance-01.md` |
| **Dernier commit** | |

---

## 1. Avant de commencer (3 min)

Auto-évaluation de départ : cochez le niveau perçu, de 1 (jamais fait) à 4 (je pourrais l'enseigner).

| Compétence | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Structure d'une page HTML | ☐ | ☐ | ☐x | ☐ |
| Formulaire HTML | ☐ | ☐ | ☐x | ☐ |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☐ | ☐x | ☐ |
| Grille Bootstrap | ☐ | ☐x| ☐ | ☐ |
| Tests responsive | ☐ | ☐x | ☐ | ☐ |

---

## 2. Journal des étapes

Une ligne par étape, remplie pendant le travail.

| Heure | Partie    | Actions réalisées                      |Difficulté rencontrée                  | Solution trouvée |
|---    |Préparation|creation du projet, initialisation      |commande touch non reconnue dans       |Utilisation de New-Item|
|       |           |de Git et configuration du depot distant|powershell et adresse GitHub incorrecte|et modification du remote avec |
|       |           |                                        |                                       |git remote set-url origin|

### Questions posées par le TP

**Partie 1 : à quoi sert `meta viewport` ? Pourquoi séparer `thead` et `tbody` ?**

> Réponse : 'meta wiewport' permet d'adapter l'affichage de la page web à la largeur reelle de l'ecran, notamment sur les smartphones et tablettes
           thead et thbody permettent de separer l'en-tete du tableau de son contenu, et cela ameliore la structure du code.

**Partie 2 : quelle différence entre `id` et `name` ? Laquelle servira à PHP ?**

> Réponse : id c'est un identifiant unique, il permet notamment d'associer un champ a son label 
            name : represente le nom de la donnee transmise au serveur lors de la soumission du formulaire
            C'est l'attribut name qui permettra a PHP de recuperer les donnees du formulaire, par exemple : $nom = $_POST['name']

**Partie 4 : à quelle largeur la navigation se replie-t-elle ? Quelle classe commande ce seuil ?**

> Réponse : la navigation se replie lorsque la largeur de l'ecran est inférieure à 768 pixels, la classe qui 'navbar-expand-md' commande ce seuil.

---

## 3. Journal IA

Un bloc par échange. Si aucune IA n'est utilisée, écrivez « aucun usage » et passez à la section suivante.

### Échange n° 1

- **Partie / niveau** :
- **Essai seul avant le prompt** (durée, résultat) :
- **Prompt envoyé** :
- **Réponse retenue** (résumé) :
- **Réponse rejetée ou modifiée**, avec la raison :
- **Vérification effectuée** (documentation, test dans le navigateur, validateur) :
- **Apprentissage** (une phrase, avec vos mots) :

### Échange n° 2

- **Partie / niveau** :
- **Essai seul avant le prompt** :
- **Prompt envoyé** :
- **Réponse retenue** :
- **Réponse rejetée ou modifiée** :
- **Vérification effectuée** :
- **Apprentissage** :

*(Dupliquez le bloc autant de fois que nécessaire.)*

### Echange n° 1

- **Partie / niveau** : Partie 1, niveau 1.
- **Essai seul avant le prompt** (duree, resultat) : Environ [12min] . Creation de la structure HTML de la page liste.
- **Prompt envoye** : Verification de la structure semantique de ma page HTML a partir d'une capture du code.
- **Reponse retenue** (resume) : Utiliser header et main pour structurer la page et reserver thead et tbody au tableau.
- **Reponse rejetee ou modifiee**, avec la raison : Correction des balises HTML utilisees incorrectement.
- **Verification effectuee** (documentation, test dans le navigateur, validateur) : Ouverture de la page dans le navigateur et verification de la structure HTML avec le validateur W3C.
- **Apprentissage** (une phrase, avec vos mots) : Chaque balise HTML semantique possede un role specifique.

### Echange n° 2

- **Partie / niveau** : Partie 5, niveau 2.
- **Essai seul avant le prompt** : Environ [15min] . Construction de la structure de la page detail.
- **Prompt envoye** : Aide a la construction du contenu de la page detail avec Bootstrap.
- **Reponse retenue** : Exemple utilisant les composants card, card-body, badge et list-group.
- **Reponse rejetee ou modifiee** : Adaptation du contenu propose pour conserver la structure et la navigation communes aux autres pages.
- **Verification effectuee** : Test de l'affichage des informations, de l'historique des prets et des liens vers la liste et le formulaire.
- **Apprentissage** : Bootstrap permet de construire des interfaces structurees avec des composants predefinis.

### Echange n° 3

- **Partie / niveau** : Partie 6, niveau 3.
- **Essai seul avant le prompt** : Environ [10min] . Recherche d'une methode simple pour personnaliser les couleurs de Bootstrap.
- **Prompt envoye** : Simplifier la personnalisation des couleurs Bootstrap avec les variables CSS.
- **Reponse retenue** : Utilisation de :root, --bs-primary et --bs-primary-rgb pour personnaliser les couleurs.
- **Reponse rejetee ou modifiee** : Simplification de la premiere proposition CSS pour reduire le nombre de regles.
- **Verification effectuee** : Actualisation des trois pages dans le navigateur pour verifier les couleurs de l'IT University et le chargement du fichier style.css.
- **Apprentissage** : Les variables CSS permettent de centraliser les couleurs et de faciliter la maintenance.


---

## 4. Erreurs et corrections

| Symptome ou message | Cause trouvee | Correction | Comment l'eviter |
|---|---|---|---|
| Commande touch non reconnue | Utilisation de PowerShell sous Windows | Utilisation de New-Item | Adapter les commandes au terminal utilise |
| Remote origin already exists | Le depot distant etait deja configure | Utilisation de git remote set-url origin | Verifier les depots distants avec git remote -v |
| Repository not found | Adresse du depot distant incorrecte ou depot inaccessible | Correction de l'adresse GitHub et verification du depot | Copier directement l'URL depuis GitHub |
| Mauvaise structure HTML | Confusion entre header et thead | Remplacement de thead par header hors du tableau | Respecter le role des balises semantiques |

## 5. Defi de niveau 3 (si realise)

- **Defi choisi** (A, B, C ou D) : B - Charte ITU.

- **Demarche suivie** : Personnalisation des couleurs de Bootstrap dans le fichier css/style.css en utilisant les variables CSS et les couleurs officielles de l'IT University.

- **Resultat** (captures dans `journal/seance-01/captures/`) : Barre de navigation personnalisee avec la couleur bleue #222E76 et une bordure verte #76B729.

- **Limites constatees** : Certaines couleurs des composants Bootstrap necessitent la modification de variables CSS supplementaires.

Pour le defi C (Tailwind), completez la comparaison :

| Critere | Bootstrap | Tailwind |
|---|---|---|
| Nombre de classes sur la page liste | Non applicable | Non applicable |
| Lisibilite du HTML | Non applicable | Non applicable |
| Rapidite pour obtenir un premier resultat | Non applicable | Non applicable |
| Liberte de personnalisation | Non applicable | Non applicable |

## 6. Auto-évaluation finale (sans IA, de mémoire)

**1. Quatre balises sémantiques de structure et leur rôle**

> - header : en-tete de la page.
- nav : navigation.
- main : contenu principal.
- footer : pied de page.

**2. Pourquoi associer `label` et champ avec `for` et `id` ?**

> L'attribut for du label correspond a l'identifiant id du champ. Cette association facilite la selection du champ et ameliore l'accessibilite.

**3. Effet de `col-md-6` à 500 px, puis à 900 px**

> - A 500 px : pleine largeur dans une grille Bootstrap standard.
- A 900 px : 50 % de la largeur.

**4. Différence entre `container` et `container-fluid`**

> container possede une largeur maximale qui varie selon la taille de l'ecran. container-fluid occupe toute la largeur disponible.

**5. Priorité entre `style.css` et Bootstrap pour une même propriété**

> Si les selecteurs ont la meme specificite et la meme importance, style.css est prioritaire lorsqu'il est charge apres Bootstrap.

**6. Intérêt et coût d'un framework CSS**

> Un framework CSS permet de gagner du temps grace aux composants reutilisables et facilite la creation d'interfaces responsive. Ses inconvenients sont le poids supplementaire, l'apprentissage des classes et certaines contraintes de personnalisation.

---

## 7. Bilan

- **Une notion maintenant claire** :  Utilisation de la grille responsive et des composants Bootstrap.
- **Une notion encore floue** : Personnalisation avancee des variables CSS de Bootstrap.
- **Une ligne de code que je ne saurais pas expliquer** (fichier, ligne) :L'utilisation de la variable --bs-primary-rgb dans css/style.css reste a approfondir, notamment son fonctionnement interne dans Bootstrap.
- **Part du travail assistée par l'IA** (estimation en %) : 50% principalement pour la correction des erreurs HTML, la configuration Git et l'utilisation des composants Bootstrap.
- **Question à poser en début de séance 2** : Comment recuperer les donnees du formulaire avec PHP et les enregistrer dans SQLite ?

### Niveau perçu après la séance

| Compétence | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Structure d'une page HTML | ☐ | ☐ | ☐x | ☐ |
| Formulaire HTML | ☐ | ☐ | ☐x | ☐ |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☐ | ☐x | ☐ |
| Grille Bootstrap | ☐ | ☐ | ☐x | ☐ |
| Tests responsive | ☐ | ☐ | ☐x | ☐ |

---

## 8. Liste de contrôle avant rendu

- [x ] Pages validées sans erreur
- [x ] Numéro ETU renseigné en tête de journal
- [x ] Journal placé dans `journal/seance-01/` du dépôt public
- [x ] Captures à 360, 768 et 1280 px dans `journal/seance-01/captures/`
- [ ] Sources placées dans `seance-01/`, commits poussés
- [ ] Tag `seance-01` créé et poussé
