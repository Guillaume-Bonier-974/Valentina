<p align="center">
  <img src="captures/accueil.jpg" alt="Valentina, l'écran d'accueil" width="100%">
</p>

# Valentina

**Le poste de travail du conseiller en gestion de patrimoine, sur Mac.**
Appeler ses prospects, préparer et mener le premier rendez-vous, suivre ses clients, sans qu'aucune donnée ne quitte l'ordinateur.

### [▶ Essayer la démo dans le navigateur](https://guillaume-bonier-974.github.io/Valentina/)

Rien à installer, aucun compte en ligne. À ouvrir sur un ordinateur.

> Toutes les personnes de cette démo sont inventées. Les numéros viennent de la plage réservée aux œuvres de fiction.

## Ce que fait l'app

| | |
|---|---|
| **Phoning** | La fiche du client se remplit pendant l'appel : foyer, budget, patrimoine. L'endettement et l'impôt se calculent au fur et à mesure. |
| **Agenda** | Rendez-vous en visio ou en présentiel, rappels convenus, rendez-vous à confirmer. Un glisser-déposer suffit pour déplacer. |
| **Premier rendez-vous** | L'étude patrimoniale en 8 chapitres se remplit en écoutant la conversation, puis s'enregistre en PDF. |
| **Suivi** | Les clients du deuxième rendez-vous, leurs documents, et des statistiques sur la prospection et les entretiens. |

<p align="center">
  <img src="captures/tableau.jpg" alt="Le tableau de bord" width="100%">
</p>

| La fiche pendant l'appel | L'étude pendant le rendez-vous |
|---|---|
| ![La fiche d'un client pendant l'appel](captures/fiche.jpg) | ![L'étude patrimoniale pendant l'entretien](captures/etude.jpg) |
| **L'agenda** | **Le mode sombre** |
| ![L'agenda du mois](captures/agenda.jpg) | ![Le tableau de bord en mode sombre](captures/sombre.jpg) |

## La démo en deux minutes

1. Entre un prénom et un nom inventés : le compte n'existe que dans la page.
2. Suis la visite guidée, ou passe-la.
3. Dans **Phoning**, clique sur « Commencer le phoning » et complète une fiche.
4. Dans **R0**, démarre un rendez-vous et lance l'écoute : une conversation fictive remplit l'étude sous tes yeux.

Recharger la page remet tout à zéro.

## Confidentialité

- **Rien n'est envoyé.** La démo est un seul fichier, et sa politique de sécurité interdit toute connexion sortante (`connect-src 'none'`).
- **Dans l'app Mac**, les données sont dans une base chiffrée (SQLCipher), dont la clé est gardée par le Trousseau de macOS.
- **L'écoute et l'IA tournent sur le Mac**, hors ligne. Le son n'est pas conservé.

## Ce que la démo ne montre pas

L'import de fichiers et le dépôt de documents sont coupés dans le navigateur. L'écoute au micro et l'IA locale n'existent que dans
l'app Mac : ici, la conversation est jouée d'avance.

## Sous le capot

- **Interface** : TypeScript, React, Tailwind CSS.
- **App Mac** : Swift, WebKit, SQLCipher, reconnaissance vocale d'Apple.
- **IA locale** : un modèle de 2 milliards de paramètres, réentraîné sur des rendez-vous inventés et exécuté par llama.cpp. Il n'intervient que là où les règles hésitent.
- **Tests** : 69 conversations inventées, rejouées en texte et en dictée. Dernier passage : aucune information fausse, aucune phrase du client perdue.

## Droits

Démo en libre consultation, tous droits réservés : voir [LICENSE](LICENSE). Le code source n'est pas publié.
