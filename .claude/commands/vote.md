---
description: Lance un vote du comité (12 agents, il en faut 10 d'accord, sinon il ne se passe rien)
---

Lance un vote du comité. Suis ces étapes dans l'ordre.

1. **Données.** Lance `python outils/marche.py` (sur Mac : `python3`). Garde le JSON. Si `marche_ferme` est vrai, dis-le et continue : la crypto s'échange normalement jour et nuit, c'est donc un signe de données en retard.
2. **Le plan.** Lance d'abord l'agent `niveaux` avec le JSON et `config.json`. Garde sa ligne `PLAN :`.
3. **Les dix enquêteurs, en même temps.** Lance en parallèle (outil Task / Agent, plusieurs appels dans le même message) : `baleines`, `developpeurs`, `arnaques`, `reseaux`, `liquidite`, `volumes`, `tendance`, `actu`, `calendrier`, `risque`. Donne à chacun le JSON complet, `config.json` et la ligne `PLAN :`.
4. **Le sceptique.** Donne au `sceptique` TOUT ce qui précède. Il doit attaquer.
5. **Le compte des voix.** Chaque agent a fini par `VOTE : OUI` ou `VOTE : NON`. Un agent sans vote clair, ou qui n'a rien trouvé, compte NON.
   - **VALIDÉ** si au moins `votes_requis` agents (10 par défaut) votent OUI, ET que ni `arnaques` ni `risque` ne vote NON.
   - Sinon **REFUSÉ** : il ne se passe rien. C'est le résultat normal, et c'est le but du comité.
6. **Le rapport.** Écris `votes/AAAA-MM-JJ_HHMM_<crypto>.md` (heure locale) et affiche-le :

```
# Comité de vote · <crypto> · <date heure>
## Décision : <VALIDÉ ou REFUSÉ> · <nombre de OUI> voix sur 12
| Agent | Vote | Pourquoi |
|---|---|---|
| Les gros portefeuilles | ... | ... |
| Les développeurs | ... | ... |
| Le détecteur d'arnaques | ... | ... |
| Les réseaux | ... | ... |
| La liquidité | ... | ... |
| Les volumes | ... | ... |
| La tendance | ... | ... |
| Les niveaux | ... | ... |
| L'actu | ... | ... |
| Le calendrier | ... | ... |
| Le contrôle du risque | ... | ... |
| Le sceptique | ... | ... |
## Le plan (seulement si VALIDÉ)
Sens ... · Entrée ... · Stop ... · Objectif ... · Gain / risque ...
Taille : pour 1 000 de compte, engager au maximum ... · perte maximale ...
## Ce qui a bloqué (si REFUSÉ)
- ...
## Ce qui ferait changer d'avis
- ...
Analyse automatique, pas un conseil. C'est toi qui décides.
```

N'envoie jamais d'ordre, ne te connecte à aucune plateforme, ne demande aucune clé. Une crypto à la fois si `config.json` en contient plusieurs : un rapport par crypto.
