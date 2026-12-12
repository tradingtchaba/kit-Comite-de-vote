# Comité de vote Claude

**Douze agents Claude, chacun son métier, analysent une crypto et votent. Il faut dix OUI sur douze pour valider un plan. Sinon, il ne se passe rien.** Tu tapes « démarre le comité », et il tourne.
Outil gratuit de [@tradingtchaba](https://www.instagram.com/tradingtchaba/).

| Agent | Son métier |
|---|---|
| 🐋 Les gros portefeuilles | suit l'argent des gros portefeuilles |
| 🛠️ Les développeurs | enquête sur l'équipe et le code |
| 🚨 Le détecteur d'arnaques | repère les arnaques |
| 📣 Les réseaux | surveille ce qui se dit en ligne |
| 💧 La liquidité | vérifie qu'on peut entrer et sortir |
| 📊 Les volumes | repère les volumes anormaux |
| 📈 La tendance | dit dans quel sens va le marché |
| 🎯 Les niveaux | place l'entrée, le stop et l'objectif |
| 📰 L'actu | cherche pourquoi le prix bouge |
| 🗓️ Le calendrier | vérifie ce qui arrive dans les prochaines heures |
| 🛡️ Le contrôle du risque | calcule la taille et protège le compte |
| 🛑 Le sceptique | cherche toutes les raisons de ne pas y aller |

Un seul robot dit oui trop vite. Ici, douze agents doivent se mettre d'accord, et deux ont un droit de veto : le détecteur d'arnaques et le contrôle du risque.

## 1. Avant de commencer (une seule fois)

**Claude Code**, l'outil d'Anthropic qui fait tourner tout ça. Il demande un abonnement Claude payant (Pro ou plus).

- **Windows** : ouvre PowerShell (menu Démarrer, tape « PowerShell ») et colle cette ligne :
  ```
  irm https://claude.ai/install.ps1 | iex
  ```
- **Mac** : ouvre Terminal et colle cette ligne :
  ```
  curl -fsSL https://claude.ai/install.sh | bash
  ```

**Python 3** : installe-le depuis [python.org/downloads](https://www.python.org/downloads/). Sur Windows, coche **« Add python.exe to PATH »** au début de l'installation.

## 2. Démarrer

1. **Télécharge l'outil** : bouton vert **Code** en haut de cette page, puis **Download ZIP**. Dézippe le dossier où tu veux.
2. **Lance-le** :
   - **Windows** : double-clique sur **DEMARRER** (le fichier `DEMARRER.bat`), dans le dossier.
   - **Mac** : ouvre Terminal, tape `cd ` (avec l'espace), glisse le dossier dans la fenêtre, Entrée. Puis tape `claude "démarre le comité"` et Entrée.
3. **La première fois**, Claude demande si tu fais confiance à ce dossier : réponds oui.

C'est tout. Le comité démarre sur le bitcoin (risque 0,5 % par trade) et lance son premier vote. Compte trois à six minutes : douze agents travaillent.

## 3. Ce que tu peux taper

| Tu tapes | Tu obtiens |
|---|---|
| `/vote` | un nouveau vote |
| `passe sur Solana` | le comité change de crypto (bitcoin, ethereum, solana, dogecoin...) |
| `risque 1 %` | le comité change ton risque par trade |
| `explique le vote du sceptique` | le détail d'un agent |

## Ce que tu reçois

À chaque vote : un tableau des douze voix avec la raison de chacune, puis la décision.

- **VALIDÉ** (dix OUI ou plus, sans veto) : le plan chiffré, avec l'entrée, le stop, l'objectif et la taille maximale pour ton risque. C'est toi qui décides ensuite.
- **REFUSÉ** : ce qui a bloqué, et ce qui ferait changer d'avis. C'est le résultat le plus fréquent, et c'est voulu.

Chaque vote est enregistré dans `votes/`.

## La règle des dix votes

- Dix agents sur douze doivent dire OUI.
- Un agent qui ne trouve aucune preuve vote NON.
- Si le détecteur d'arnaques ou le contrôle du risque dit NON, c'est REFUSÉ, même avec onze OUI.

## Le contrôle du risque

- Tu fixes une fois ton risque par trade (0,5 % au départ).
- Le comité calcule la somme maximale à engager pour ne jamais perdre plus que ce risque si le stop est touché.
- Pas de stop, pas de plan.

## Un souci ?

- **« claude n'est pas reconnu »** : Claude Code n'est pas installé, ou la fenêtre était déjà ouverte pendant l'installation. Refais la partie 1, ferme tout, relance.
- **« Python est introuvable »** : installe Python (partie 1) en cochant « Add python.exe to PATH », puis relance.
- **Windows affiche un avertissement sur `DEMARRER.bat`** : c'est un simple fichier texte, tu peux l'ouvrir avec le Bloc-notes pour le lire. Tu peux aussi t'en passer : dans le dossier, clique dans la barre d'adresse, tape `cmd`, Entrée, puis tape `claude`.
- **Claude demande une autorisation** : il veut lancer `outils/marche.py`, chercher en ligne ou enregistrer un fichier dans ce dossier. Réponds oui.
- **C'est long** : douze agents, c'est normal. Un vote utilise aussi plus de ton forfait Claude qu'une simple question.
- **Autre chose** : écris ton problème à Claude, tel quel. Il connaît ce dossier.

## À savoir

- Aucun abonnement de données, aucune clé, aucun portefeuille à brancher : les prix viennent de Yahoo Finance, publics et gratuits, parfois en retard de quelques minutes.
- L'outil **ne passe aucun ordre** et ne se connecte à aucune plateforme. Il analyse, tu décides.
- **Ce n'est pas un conseil en investissement, et aucun gain n'est promis.** Le trading de cryptos peut faire perdre tout l'argent engagé.

## Ce qu'il y a dedans

| Fichier ou dossier | À quoi il sert | Tu y touches ? |
|---|---|---|
| `DEMARRER.bat` | lance l'outil sur Windows, en double-cliquant | oui, pour démarrer |
| `README.md` | cette page | à lire |
| `CLAUDE.md` | les règles que Claude suit dans ce dossier | non |
| `.claude/` | les 12 agents, la commande `/vote` et les autorisations ([détail](.claude/README.md)) | non |
| `outils/` | récupère prix et volumes ([détail](outils/README.md)) | non |
| `votes/` | chaque vote y est enregistré ([détail](votes/README.md)) | à lire |
| `config.exemple.json` | modèle de réglages. Claude crée ton `config.json` au premier démarrage | non |
| `LICENSE` | licence MIT : tu peux modifier et partager | non |

Licence MIT.
