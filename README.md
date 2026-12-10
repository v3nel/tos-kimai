# Kimai for TOS 7 App Center

Packaging repository: **tos-kimai** — https://github.com/v3nel/tos-kimai

This tree builds two TerraMaster TOS 7 App Center Docker packages for [Kimai](https://github.com/kimai/kimai), a professional time-tracking application (timesheets, projects, customers, invoices, reports), with a companion MariaDB container. One archive per architecture, from the same sources: `x86_64` (AMD64) and `aarch64` (ARM64).

The packaging in this repository (Compose templates, language file, icon, build scripts and this README) is Copyright (c) 2026 Venel, under the MIT License in `LICENSE`. Kimai itself remains Copyright (c) Kimai contributors, MIT. This repository does not vendor the application. See `NOTICE`.

`publisher` in `config.ini` and `auth` in all 26 language sections are `Venel`. `help` stays the upstream issue tracker, https://github.com/kimai/kimai/issues. `official` stays https://www.kimai.org. No `TZ` value is set: the NAS decides the timezone (guide chapter 9, rule 7).

Pinned image, Docker Hub only: `kimai/kimai2:2.74.0`. The package also pins the official `mariadb:11.8.10` image by per-architecture digest: x86_64 `sha256:18a884978dccdcf201eafc7a38d0ca86fec6d37000abf68da951337e1abb4529`, aarch64 `sha256:84449b541683ad2a9a5c79000aa7b83cc72b075fd8216f6aef18b8622430ef3d`.

| TOS architecture | OCI manifest |
|---|---|
| `x86_64` (linux/amd64) | `sha256:747a264834a26b0a5fecbb94211088a6cb7abf1888e8140f0e5144c851f668ff` |
| `aarch64` (linux/arm64) | `sha256:03042fc46d4eaa9e5f194f08fcb3aa3fe6df35b3cd53816f6f7f46566ce64391` |

Two services in one Compose project, both as `1000:1000`, with `cap_drop: ALL`, `no-new-privileges` and a healthcheck each. Kimai is on host port `18100`; MariaDB publishes no port. **No password is stored in the package.** After the first start, create the administrator with the console command written at the top of the Compose (`kimai:user:create ... ROLE_SUPER_ADMIN`), which asks for the password. The MariaDB root account has an empty password and is reachable only on the private Compose network.

Build both archives and run the official self-test: `make`. Official self-test on 9 December 2026 (`TOSAppSelfTestingTool` 1.0.3), both archives and both source directories: **check passed, 1 warning** (`D16`: relative `./db` et `./var` bind mount, a supported form per guide 9.3).

| Archive | SHA-256 |
|---|---|
| `dist/kimai_x86_64.tar.gz` | `c3ecb38c9ee55eb07510b30c141486645c5fe5cc90189b86309b81baff4a646a` |
| `dist/kimai_aarch64.tar.gz` | `fa154011d82ec3397e62319d558b7b1dd3d72b925b3c62d96a1569edf5c64698` |

The same sums are in `SHA256SUMS`. The build is reproducible. Not verified on a real TOS NAS: see the test table below.

---

# Paquet TOS 7 App Center pour Kimai

Paquet Docker pour le centre d'applications TerraMaster TOS 7 : [Kimai](https://github.com/kimai/kimai) (MIT), application professionnelle de suivi du temps (feuilles de temps, projets, clients, factures, rapports), avec un conteneur MariaDB. Deux archives, `x86_64` (AMD64) et `aarch64` (ARM64), à partir des mêmes sources.

Guide suivi : [terramaster-tos/tos-app-pkg-tools](https://github.com/terramaster-tos/tos-app-pkg-tools) **v2.7**, chapitres 8, 9, 15 et 16. Outil officiel : `TOSAppSelfTestingTool` **v1.0.3-beta**.

## Ce qui a été construit

Chaque archive contient exactement les quatre fichiers du chapitre 9.2 : `config.ini`, `kimai.lang` (26 langues), `kimai.svg` (icône originale, pas le logo amont) et `docker-compose.yml` (Compose 3.8, image épinglée par empreinte, utilisateur `1000:1000`, contrôle de santé).

| Chemin | Contenu |
|---|---|
| `package/templates/` | Modèles `config.ini` et `docker-compose.yml` |
| `package/common/` | Fichier de langue et icône |
| `package/x86_64/`, `package/aarch64/` | Arbres rendus |
| `image-lock.json` | Version et empreintes SHA-256 |
| `scripts/build.sh`, `Makefile` | Construction et contrôle |
| `dist/` | Archives, sommes SHA-256, rapports de l'outil officiel |
| `LICENSE` / `NOTICE` | MIT pour le packaging (Venel) ; Kimai reste MIT |

L'identifiant est `kimai`. Catégories : `Utilities`, `Web_Services`. Interface web sur le port `18100` : `path` = `http://${ip}:18100`, `open_path` = `true`, `x-app-meta` présent.

## Version épinglée

Image `kimai/kimai2:2.74.0` (Docker Hub), index `sha256:66538f228da652fb14ae5ec4046af76472200acc10c4c1825cf5cba4a3607a2b`, résolue le 9 décembre 2026. Chaque paquet épingle le manifeste de son architecture (tableau ci-dessus), pas l'index. L'étiquette `latest` n'est pas utilisée. Deux images Docker Hub épinglées par empreinte d'architecture : `kimai/kimai2:2.74.0` (variante Apache, identique à l'étiquette `apache`) et l'image officielle `mariadb:11.8.10`. L'entrypoint de Kimai tente un `chown` de `/opt/kimai/var` et affiche des lignes `Operation not permitted` inoffensives en non-root (vérifié). Il ne sait pas lire une `DATABASE_URL` sans `:` après l'utilisateur : l'URL est `mysql://root:@kimai-db/kimai` (mot de passe vide).

## Construire

```bash
make
```

Le script télécharge `TOSAppSelfTestingTool_amd64` v1.0.3-beta (SHA-256 vérifié), régénère les arbres, produit des archives reproductibles et relance l'outil officiel.

## Installation et utilisation

1. Installer et activer **DockerEngine**, puis installer l'archive qui correspond au processeur (`uname -m` : `x86_64` ou `aarch64`).
2. Démarrer l'application depuis le centre d'applications ; la première initialisation de la base prend une à deux minutes.
3. **Créer l'administrateur**, dans un terminal sur le NAS : `docker exec -it kimai /opt/kimai/bin/console kimai:user:create admin vous@exemple.fr ROLE_SUPER_ADMIN` (le mot de passe est demandé).
4. Ouvrir `http://<ip-du-nas>:18100` et se connecter.
5. Facultatif : restreindre `TRUSTED_HOSTS` à l'adresse utilisée (voir le Compose ; doubler chaque `$` en `$$`).

Une application Docker n'est pas mise à jour par la plateforme (chapitre 9.6.2) : nouvelle version = désinstallation puis réinstallation. Les données sont conservées sauf si l'utilisateur coche la suppression.

## Données et droits

| Élément | Valeur |
|---|---|
| Utilisateurs des conteneurs | `1000:1000` (Kimai et MariaDB) |
| Capacités | `cap_drop: ALL`, `no-new-privileges` sur les deux services |
| Données | `./var` vers `/opt/kimai/var` (cache, journaux, fichiers) ; `./db` vers `/var/lib/mysql` (MariaDB) |
| Réseau | port hôte `18100` vers `8001` (Kimai) ; MariaDB sans port publié |
| Limites | Kimai 1 CPU et 512 Mo ; MariaDB 1 CPU et 512 Mo |
| Contrôles de santé | Kimai : `curl` sur `/en/login` ; MariaDB : `healthcheck.sh`. Kimai attend que MariaDB soit sain |
| Absents | `privileged`, `network_mode: host`, `docker.sock`, `cap_add`, fuseau `TZ` |

**Compromis de sécurité** : le compte `root` de MariaDB n'a pas de mot de passe (un Compose statique ne peut pas contenir de secret propre à chaque installation) ; la base n'est publiée sur aucun port. `TRUSTED_HOSTS=^.*$` accepte n'importe quel en-tête `Host` : Symfony refuse sinon toute adresse non listée (HTTP 400, vérifié) et l'adresse du NAS n'est pas connue du paquet. Les deux réglages sont modifiables dans le Compose installé.

## Ce qui a été testé

| Test | Résultat |
|---|---|
| `TOSAppSelfTestingTool -c` sur les deux archives et les deux dossiers | **check passed**, 1 avertissement (`D16`, `./db` et `./var`) |
| `docker compose config` sur le Compose rendu | Valide (Compose v5.7.1 ; clé `version` signalée obsolète, conservée car le chapitre 9 exige un Compose 3.8) |
| `x86_64`, de bout en bout | Les deux services `healthy`, UID 1000 partout, 35 tables créées, administrateur créé par la commande console, connexion avec le bon mot de passe acceptée (redirection vers l'accueil), mauvais mot de passe refusé (retour à `/en/login`) |
| `aarch64`, image Kimai arm64 (QEMU) contre MariaDB x86_64 | Conteneur démarré en UID 1000, migrations appliquées, administrateur créé par la console ; **la page web n'a pas répondu en 8 minutes** : le réchauffement du cache Symfony sous émulation est trop lent (« Rebuilding your cache »). Réponse HTTP arm64 **non vérifiée** |
| `aarch64`, image MariaDB arm64 | **Non vérifiée** (même limite d'émulation que pour YOURLS) |
| Installation réelle sur un NAS TOS 7 | **Non faite** : aucun NAS ni VM TOS disponible |

Avertissement `D16` de l'outil officiel : montages relatifs `./db` et `./var`, forme que le guide (chapitre 9.3) cite comme prise en charge. Le `start_period` du contrôle de santé de Kimai est de 90 s, ce qui suffit en x86_64 (sain en 15 s) ; sur un ARM lent, le premier démarrage peut être plus long.

## Liste de contrôle avant soumission (chapitre 16)

| Contrôle | État |
|---|---|
| `config.ini` JSON valide, champs exigés présents, `low_version` = `7.0` | Fait |
| `open_path: true`, `path` en `http://${ip}:18100`, `x-app-meta` présent | Fait |
| Contrôle de santé sur chaque service, `depends_on` avec `service_healthy` (chapitre 9.5) | Fait |
| `depend` contient `DockerEngine` ; `relation` contient `docker` et `DockerEngine` | Fait |
| 26 langues, `name`/`auth`/`descript` non vides, UTF-8 sans BOM, LF | Fait |
| Icône SVG nommée comme l'identifiant, moins de 50 balises | Fait |
| Image Docker Hub épinglée par empreinte, pas de `latest`, pas de `ghcr.io` | Fait |
| Pas de root, `privileged`, réseau host ni `docker.sock` ; aucun secret dans le Compose | Fait |
| Aucun port système réservé | Fait |
| Dépôt public avec une Release contenant les deux archives | À faire par le propriétaire |
| Identifiant `kimai` libre sur le portail développeur | À vérifier par le propriétaire |
| Essai sur un vrai TOS 7 (x86_64 et aarch64) | À faire |
