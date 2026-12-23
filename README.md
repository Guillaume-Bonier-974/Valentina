<p align="center">
  <a href="https://guillaume-bonier-974.github.io/Valentina/video/valentina-1.8.mp4"><img src="captures/video-apercu.gif" alt="Aperçu de la vidéo de Valentina : cliquez pour la voir" width="100%"></a>
</p>

<p align="center"><b>▶&nbsp; Cliquez sur l'aperçu pour voir la vidéo</b>&nbsp; · 1 min 26, avec le son</p>

<table align="center">
  <tr>
    <td><code>0:00</code> L'ouverture</td>
    <td><code>0:04</code> Le tableau de bord</td>
    <td><code>0:09</code> Le phoning : l'écran d'appel</td>
  </tr>
  <tr>
    <td><code>0:22</code> Préparer un rendez-vous</td>
    <td><code>0:26</code> Le R0 à la voix</td>
    <td><code>0:39</code> Au clavier</td>
  </tr>
  <tr>
    <td><code>0:47</code> L'étude en PDF</td>
    <td><code>0:52</code> Agenda, Done, statistiques</td>
    <td><code>0:58</code> Tout reste sur le Mac</td>
  </tr>
  <tr>
    <td colspan="3" align="center"><code>1:03</code> <b>Et bientôt : Vale</b>, l'assistante à la voix</td>
  </tr>
</table>

<p align="center"><sub>Une musique originale, puis les échanges avec Vale · filmée dans la démo : les fiches et les noms sont inventés.</sub></p>

# Valentina

**Le poste de travail du conseiller en gestion de patrimoine, sur Mac.**
Appeler ses prospects, préparer et mener le premier rendez-vous, suivre ses clients, sans qu'aucune donnée ne quitte l'ordinateur.

### [▶ Essayer la démo dans le navigateur](https://guillaume-bonier-974.github.io/Valentina/)

Rien à installer, aucun compte en ligne. À ouvrir sur un ordinateur.

> Toutes les personnes de cette démo sont inventées. Les numéros viennent de la plage réservée aux œuvres de fiction.

## Ce que fait l'app

| | |
|---|---|
| **Phoning** | Pendant l'appel, rien que le nom, le numéro et une ligne de notes. Ce que dit le client est rangé tout seul : le foyer, le reste à vivre et le patrimoine se remplissent sous vos yeux. |
| **Agenda** | Rendez-vous en visio ou en présentiel, rappels convenus, rendez-vous à confirmer. Un glisser-déposer suffit pour déplacer. |
| **Premier rendez-vous** | L'étude patrimoniale se remplit pendant l'entretien, à la voix (l'app écoute, avec l'accord du client) ou au clavier, en abrégé. Dans le doute, la case reste vide. Puis elle s'enregistre en PDF. |
| **Suivi** | Les clients du deuxième rendez-vous, leurs documents, et des statistiques sur la prospection et les entretiens. |
| **Vale, bientôt** | Une assistante à la voix : « Vale, quand sont mes prochains rendez-vous ? ». Elle répond en une phrase et montre le reste à l'écran. Sur le Mac, hors ligne. |

## La démo en deux minutes

1. Entre un prénom et un nom inventés : le compte n'existe que dans la page.
2. Suis la visite guidée, ou passe-la.
3. Dans **Phoning**, clique sur « Commencer le phoning » et note ce que dirait le client : la fiche se remplit.
4. Dans **R0**, démarre un rendez-vous et lance l'écoute : une conversation fictive remplit l'étude sous tes yeux.

Recharger la page remet tout à zéro.

## Confidentialité

- **Rien n'est envoyé.** La démo est un seul fichier, et sa politique de sécurité interdit toute connexion sortante (`connect-src 'none'`).
- **Dans l'app Mac**, les données sont dans une base chiffrée (SQLCipher), dont la clé est gardée par le Trousseau de macOS.
- **La dictée et l'IA tournent sur le Mac**, hors ligne. Le son n'est pas conservé.

## Ce que la démo ne montre pas

L'import de fichiers et le dépôt de documents sont coupés dans le navigateur. L'écoute au micro et l'IA locale n'existent que dans
l'app Mac : ici, la conversation est jouée d'avance. Vale, grisée dans la barre latérale, arrive bientôt.

## Sous le capot

- **Interface** : TypeScript, React, Tailwind CSS.
- **App Mac** : Swift, WebKit, SQLCipher. Mac à puce Apple ou Intel, macOS 13.3 ou plus.
- **Dictée** : faite dans l'app, hors ligne. Elle reconnaît trois voix : le conseiller, Monsieur et Madame.
- **IA locale** : un modèle de 2 milliards de paramètres, avec une couche apprise pour l'écoute et une pour les notes, sur des rendez-vous inventés ; exécuté par llama.cpp. Il lit chaque échange (la question et la réponse) ; ce qui n'est pas sûr reste vide.
- **Tests** : des rendez-vous inventés, rejoués en texte et à voix haute à chaque changement.

## Droits

Démo en libre consultation, tous droits réservés : voir [LICENSE](LICENSE). Le code source n'est pas publié.
