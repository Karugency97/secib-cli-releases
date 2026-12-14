# secib — binaires

Ce dépôt ne contient que les **releases** de la CLI `secib` (le code source est privé).
Les archives sont publiées automatiquement par GoReleaser.

## Installation

**Mac (Homebrew)**

```sh
brew install karugency97/tools/secib
brew upgrade secib          # mises à jour
```

**Linux / installation manuelle** : télécharger l'archive de la dernière release
pour votre système, extraire `secib`, le placer dans le `PATH`. Ensuite :

```sh
secib update                # remplace le binaire par la dernière release
secib update --check        # indique seulement si une mise à jour existe
```

Une clé d'API du gateway est nécessaire (`SECIB_GATEWAY_API_KEY` ou `secib auth login`).
