# 🛡️ Guide UFW (pare-feu)

UFW (*Uncomplicated Firewall*) est une surcouche simple à `iptables/nftables`. Le modèle recommandé est :

* **Entrant (IN)** : *refuser par défaut* → tu n’exposes rien involontairement.
* **Sortant (OUT)** : *autoriser par défaut* → Internet fonctionne normalement.

C’est également la base décrite dans la doc Ubuntu (par défaut : deny incoming / allow outgoing). ([help.ubuntu.com][1])

---

## 🎥 Avant de commencer : la base en vidéo

* **Vidéo :** [Pare-feu sur Linux ! Est-ce utile, et comment le paramétrer ?](https://www.youtube.com/watch?v=fwWDWSpjk_E)
* **Concept clé :** autoriser le sortant, refuser l’entrant (et n’ouvrir que ce que tu utilises).

---

## 📋 Table des matières

1. [Installation](#installation)
2. [Baseline “propre” en 60 secondes](#baseline-propre-en-60-secondes)
3. [Règles “LAN seulement” (recommandé)](#regles-lan-seulement-recommande)
4. [Règles par usage](#regles-par-usage)

   * [CUPS (imprimantes)](#cups-imprimantes)
   * [KDE Connect / GSConnect](#kde-connect--gsconnect)
   * [Steam Local Network Game Transfers](#steam-local-network-game-transfers)
   * [Web (HTTP/HTTPS)](#web-httphttps)
   * [DNS (serveur)](#dns-serveur)
   * [Partage de fichiers (Samba / FTP / NFS)](#partage-de-fichiers-samba--ftp--nfs)
   * [Bases de données (MySQL/MariaDB)](#bases-de-donnees-mysqlmariadb)
   * [Plex](#plex)
   * [Syncthing](#syncthing)
5. [Commandes utiles + dépannage](#commandes-utiles--depannage)
6. [Cas particulier : Docker](#cas-particulier--docker)

---

## Installation

### Debian / Ubuntu / Mint

```bash
sudo apt update
sudo apt install ufw gufw
```

*(Sur d’autres distros : paquet `ufw` via pacman/dnf/zypper ; GUFW peut ne pas exister partout.)*

---

## Baseline “propre” en 60 secondes

> ⚠️ Si tu es connecté en **SSH** à une machine distante : **autorise SSH AVANT** `ufw enable`, sinon tu peux te couper l’accès. ([ramnode.com][2])

```bash
# 1) Politiques par défaut (baseline)
sudo ufw default deny incoming
sudo ufw default allow outgoing

# 2) (Optionnel mais recommandé si serveur) : SSH anti-bruteforce
sudo ufw limit 22/tcp

# 3) Activation + démarrage auto
sudo ufw enable

# 4) Vérification
sudo ufw status verbose
```

> 💡 Pour la plupart des PCs “usage familial”, **tu peux t’arrêter ici** : c’est déjà très correct. ([help.ubuntu.com][1])

---

## Règles “LAN seulement” (recommandé)

Beaucoup de gens ouvrent “au monde entier” des services qui ne doivent être accessibles **que depuis le réseau local**.

Le bon réflexe : **restreindre par sous-réseau** (ex. `192.168.1.0/24`) et/ou par interface (`wlan0`, `enp3s0`, etc.). UFW supporte les deux. ([help.ubuntu.com][1])

### Trouver ton sous-réseau LAN

```bash
ip -br a
ip r | grep -E 'default|proto'
```

Exemples typiques :

* `192.168.0.0/24`
* `192.168.1.0/24`
* `10.0.0.0/24`

---

## Règles par usage

### CUPS (imprimantes)

**À ouvrir seulement si** :

* ta machine **héberge** CUPS accessible sur le réseau, ou
* tu as explicitement configuré CUPS pour écouter sur le LAN.

✅ Recommandation : **LAN seulement**

```bash
# Remplace 192.168.1.0/24 par ton LAN
sudo ufw allow from 192.168.1.0/24 to any port 631 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 631 proto udp
```

---

### KDE Connect / GSConnect

KDE Connect utilise une plage dynamique **1714–1764 en TCP+UDP**. ([userbase.kde.org][3])

✅ Recommandation : **LAN seulement**

```bash
sudo ufw allow from 192.168.1.0/24 to any port 1714:1764 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 1714:1764 proto udp
```

---

### Steam Local Network Game Transfers

Steam indique :

* **TCP 27040** (transfert)
* **UDP 27031–27036** (découverte) ([help.steampowered.com][4])

✅ Recommandation : **LAN seulement**

```bash
sudo ufw allow from 192.168.1.0/24 to any port 27040 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 27031:27036 proto udp
```

---

### Web (HTTP/HTTPS)

À ouvrir **uniquement** si tu héberges un service web accessible depuis d’autres machines.

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

💡 Variante “LAN seulement” si c’est un service interne :

```bash
sudo ufw allow from 192.168.1.0/24 to any port 80 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 443 proto tcp
```

---

### DNS (serveur)

**Inutile** sur un PC client. À faire seulement si ta machine est **serveur DNS**.

```bash
sudo ufw allow 53/tcp
sudo ufw allow 53/udp
```

---

### Partage de fichiers (Samba / FTP / NFS)

#### Samba (partage Windows)

UFW a souvent un profil applicatif `samba` :

```bash
sudo ufw allow samba
```

✅ Recommandation : si possible, **limiter au LAN** (quand tu utilises des règles par port/proto plutôt que “profile”).

#### FTP (attention)

Ouvrir seulement `20/21` est **souvent insuffisant** (FTP passif = plage de ports) et FTP est peu recommandé sur un LAN moderne.

👉 Préfère **SFTP (SSH)** :

* SFTP = port SSH (22/tcp), déjà couvert si tu actives SSH.

#### NFS

NFS peut impliquer d’autres ports selon version/config. En **NFSv4**, on est souvent proche de “juste 2049”, mais ce n’est pas universel.

```bash
sudo ufw allow from 192.168.1.0/24 to any port 2049 proto tcp
```

---

### Bases de données (MySQL/MariaDB)

À n’ouvrir **que si** tu dois accéder à la DB depuis une autre machine.
✅ Recommandation : **autoriser une IP précise** ou ton LAN.

```bash
# Exemple : autoriser uniquement une machine du LAN
sudo ufw allow from 192.168.1.50 to any port 3306 proto tcp
```

---

### Plex

Plex Support indique :

* **TCP 32400** requis
* des ports “découverte LAN” supplémentaires (DLNA/Bonjour/GDM) **uniquement sur le réseau local**. ([Plex Support][5])

✅ Minimal (souvent suffisant sur LAN) :

```bash
sudo ufw allow from 192.168.1.0/24 to any port 32400 proto tcp
```

Optionnel (découverte LAN / DLNA) — seulement si tu en as besoin :

```bash
sudo ufw allow from 192.168.1.0/24 to any port 1900 proto udp
sudo ufw allow from 192.168.1.0/24 to any port 5353 proto udp
sudo ufw allow from 192.168.1.0/24 to any port 8324 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 32410 proto udp
sudo ufw allow from 192.168.1.0/24 to any port 32412 proto udp
sudo ufw allow from 192.168.1.0/24 to any port 32413 proto udp
sudo ufw allow from 192.168.1.0/24 to any port 32414 proto udp
sudo ufw allow from 192.168.1.0/24 to any port 32469 proto tcp
```

> 🔐 Important : Plex déconseille très fortement d’ouvrir ces ports “additionnels” sur une machine exposée WAN. ([Plex Support][5])

---

### Syncthing

La doc Syncthing indique :

* **22000/TCP** et **22000/UDP**
* **21027/UDP** pour la découverte locale ([docs.syncthing.net][6])

✅ Recommandation : LAN seulement (sauf besoin spécifique)

```bash
sudo ufw allow from 192.168.1.0/24 to any port 22000 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 22000 proto udp
sudo ufw allow from 192.168.1.0/24 to any port 21027 proto udp
```

---

## Commandes utiles + dépannage

### Voir l’état / les règles

```bash
sudo ufw status verbose
sudo ufw status numbered
sudo ufw show added
```

### Supprimer une règle

```bash
sudo ufw delete 3
```

### Logs

```bash
sudo ufw logging low
# puis
sudo tail -f /var/log/ufw.log
```

(Ubuntu-fr rappelle aussi où se trouve le log et le statut de journalisation.) ([doc.ubuntu-fr.org][7])

### Tester “est-ce que ça écoute ?”

Avant d’ouvrir un port “au cas où”, vérifie si un service écoute :

```bash
sudo ss -lntup
sudo ss -lnup
```

---

## Mode “Wi-Fi public” (SNCF / McDo / hôtel)

Objectif : éviter d’avoir des exceptions LAN actives sur un réseau hostile.

Deux approches simples :

1. **Via GUFW** : créer des profils (Maison / Public) et basculer.
2. **En CLI** : avoir une baseline stricte + n’activer les règles LAN que quand tu en as besoin.

Astuce pratique : quand tu passes en “public”, supprime/désactive temporairement les règles “from 192.168.x.0/24” (ou limite à une interface Ethernet uniquement quand tu es à la maison).

---

## Cas particulier : Docker

Si tu publies des ports Docker (`-p 8080:80`), Docker peut **court-circuiter** des règles UFW car il manipule les tables NAT/iptables avant les chaînes UFW. La doc Docker l’explique explicitement. ([Docker Documentation][8])

➡️ Conclusion : sur une machine Docker, **ne présume pas** que “UFW bloque” tes ports publiés. Il faut gérer correctement la chaîne `DOCKER-USER`/politiques de filtrage (sinon tes conteneurs peuvent être exposés plus largement que prévu). ([Docker Documentation][8])

---

[1]: https://help.ubuntu.com/community/UFW?utm_source=chatgpt.com "UFW - Community Help Wiki"
[2]: https://www.ramnode.com/support/documentation/cloud-vps/ufw-basics?utm_source=chatgpt.com "UFW Basics - Cloud VPS Security"
[3]: https://userbase.kde.org/KDEConnect?utm_source=chatgpt.com "KDEConnect - KDE UserBase Wiki"
[4]: https://help.steampowered.com/en/faqs/view/46BD-6BA8-B012-CE43?utm_source=chatgpt.com "Steam Local Network Game Transfers"
[5]: https://support.plex.tv/articles/201543147-what-network-ports-do-i-need-to-allow-through-my-firewall/ "What network ports do I need to allow through my firewall? | Plex Support"
[6]: https://docs.syncthing.net/users/firewall.html?utm_source=chatgpt.com "Firewall Setup"
[7]: https://doc.ubuntu-fr.org/ufw?utm_source=chatgpt.com "ufw [Wiki ubuntu-fr]"
[8]: https://docs.docker.com/engine/network/packet-filtering-firewalls/?utm_source=chatgpt.com "Packet filtering and firewalls"
