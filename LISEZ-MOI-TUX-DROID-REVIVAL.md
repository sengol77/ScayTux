# Tux Droid Revival : version de ScayTux corrigée

Cette copie (fork) de [ScayTux](https://github.com/Scayar/ScayTux), par Scayar, contient les correctifs et la télécommande en français du projet [Tux-droid-revival](https://github.com/sengol77/Tux-droid-revival).

> **Important** : je ne connais rien ou presque au codage et je ne pourrai aider personne dans ce domaine. Ces modifications ont été réalisées avec l'aide de Claude, l'assistant d'Anthropic. Je les partage telles quelles, sans support technique.

## Ce qui change par rapport à l'original

- `src/main/java/com/kowalski7cc/jtuxdriver/TuxDroid.java` : rotation fluide (vitesse 5 au lieu de 0) et rotation en quarts de tour. L'ancien fichier `Tuxdroid.java` (d minuscule) a été supprimé.
- `src/main/java/com/kowalski7cc/jtuxdriver/Command.java` : ordres de rotation avec vitesse.
- `src/main/java/com/kowalski7cc/jtuxdriver/cli/ServeurTux.java` (nouveau) : connexion permanente au poisson, pour des mouvements sans retard.
- `Tux-Commande.ps1` et `Lancer Tux.bat` (nouveaux) : la télécommande en français pour Windows.
- `linux/` (nouveau) : la même télécommande pour Linux (Debian 13 / Emmabuntüs), en Python, avec une voix française naturelle (Piper) et un installateur. Voir [LISEZ-MOI-LINUX.md](LISEZ-MOI-LINUX.md).
- `studio/` et `choregraphies/` (nouveaux) : le studio d'Attitunes et les chorégraphies d'exemple.
- `START_LINUX.sh` : Java installé par `default-jdk` (openjdk-11 n'existe plus dans Debian 13) et règle d'accès `hidraw` corrigée.

## Installation sous Windows

1. Bouton vert **Code** → **Download ZIP**, puis clic droit sur le ZIP → Propriétés → cocher **Débloquer** → OK, et **Extraire tout**.
2. Installer un JDK si besoin (par exemple Temurin 21).
3. Double-cliquer une fois sur `START_WINDOWS.bat` pour construire ScayTux.
4. Ensuite, double-cliquer sur **Lancer Tux.bat**.

Le guide complet (batterie, branchements, son, studio d'Attitunes) est dans le dépôt [Tux-droid-revival](https://github.com/sengol77/Tux-droid-revival).

## Installation sous Linux (Debian 13 / Emmabuntüs)

```bash
sudo apt install git
git clone https://github.com/sengol77/ScayTux
cd ScayTux
bash linux/installer-linux.sh
```

La version Linux a, elle aussi, été écrite par Claude à ma demande, puis testée sur mon Tux sous Emmabuntüs.

Puis double-cliquer sur **Tux Droid** (bureau ou menu). Détails, voix et dépannage : [LISEZ-MOI-LINUX.md](LISEZ-MOI-LINUX.md).

## Licence

ScayTux est sous licence LGPL-3.0 pour un usage personnel et éducatif ; tout usage commercial demande une licence de son auteur. `Command.java` et `TuxDroid.java` proviennent de JTuxDriver (© 2019 Kowalski7cc, LGPL v3). Les mentions d'auteur d'origine sont conservées.
