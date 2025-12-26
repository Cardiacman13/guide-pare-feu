# 🛡️ Guide de Configuration du Pare-feu UFW

Ce guide vous accompagne dans la sécurisation de votre système Linux avec **UFW** (Uncomplicated Firewall).

### Avant de commencer : la base en vidéo

La vidéo suivante (5 minutes) explique pourquoi un pare-feu est essentiel (même derrière une box internet) et montre comment utiliser l'interface graphique **GUFW** pour simplifier ces réglages.

* **Vidéo :** [Pare-feu sur Linux ! Est-ce utile, et comment le paramétrer ?](https://www.google.com/search?q=https://youtu.be/fwWDWSpjk_E) [[00:00](http://www.youtube.com/watch?v=fwWDWSpjk_E&t=0)]
* **Concept clé :** Par défaut, on **autorise le trafic sortant** (pour naviguer sur le web) et on **refuse le trafic entrant** (pour bloquer les intrusions) [[01:42](http://www.youtube.com/watch?v=fwWDWSpjk_E&t=102)].

---

## 🛠️ Installation et Activation

Si UFW n'est pas encore installé ou actif sur votre système :

```bash
# Installation (Debian/Ubuntu/Mint)
sudo apt install ufw gufw

# Activation (Lancement automatique au démarrage)
sudo ufw enable

```

---

## 📋 Table des Matières

Le principe est simple : **n'ouvrez que ce dont vous avez besoin.** Pour un usage domestique standard, aucune règle supplémentaire n'est souvent nécessaire.

1. [Impression (CUPS)](https://www.google.com/search?q=%231-cups)
2. [Synchronisation Mobile (KDE Connect)](https://www.google.com/search?q=%232-kde-connect)
3. [Jeux Vidéo (Steam Local)](https://www.google.com/search?q=%233-steam)
4. [Services Web (HTTP/HTTPS)](https://www.google.com/search?q=%234-web)
5. [Résolution de noms (DNS)](https://www.google.com/search?q=%235-dns)
6. [Transfert de fichiers (FTP/Samba/NFS)](https://www.google.com/search?q=%236-fichiers)
7. [Bases de données (MySQL)](https://www.google.com/search?q=%237-mysql)
8. [Multimédia (Plex/Syncthing)](https://www.google.com/search?q=%238-media)

---

## 1. Autoriser CUPS (Imprimantes réseau) <a name="1-cups"></a>

Essentiel si votre imprimante est connectée en Wi-Fi ou Ethernet sur votre réseau local [[03:03](http://www.youtube.com/watch?v=fwWDWSpjk_E&t=183)].

```bash
sudo ufw allow 631/tcp
sudo ufw allow 631/udp

```

## 2. Autoriser KDE Connect / GS Connect <a name="2-kde-connect"></a>

Pour lier votre smartphone Android à votre bureau Linux (transfert de fichiers, notifications) [[02:40](http://www.youtube.com/watch?v=fwWDWSpjk_E&t=160)].

```bash
sudo ufw allow 1714:1764/tcp
sudo ufw allow 1714:1764/udp

```

## 3. Autoriser Steam (Transfert local) <a name="3-steam"></a>

Utile pour transférer des jeux de votre PC vers un Steam Deck sans tout retélécharger via Internet.

```bash
sudo ufw allow 27040/tcp
sudo ufw allow 27031:27036/udp

```

## 4. Services Web (Serveurs) <a name="4-web"></a>

À n'ouvrir que si vous hébergez vous-même un site web accessible par d'autres.

```bash
sudo ufw allow http   # Port 80
sudo ufw allow https  # Port 443

```

## 5. Résolution de noms (DNS) <a name="5-dns"></a>

**Note :** Inutile pour un client standard (votre PC). À n'ouvrir que si vous configurez votre machine comme serveur DNS.

```bash
sudo ufw allow 53/tcp
sudo ufw allow 53/udp

```

## 6. Partage de fichiers <a name="6-fichiers"></a>

### Samba (Windows Share)

```bash
sudo ufw allow samba

```

### FTP (Transfert classique)

```bash
sudo ufw allow 20,21/tcp

```

### NFS (Linux vers Linux)

```bash
sudo ufw allow 2049/tcp

```

## 7. Bases de données (MySQL/MariaDB) <a name="7-mysql"></a>

Attention : n'ouvrez ce port que si vous devez accéder à la base depuis une *autre* machine.

```bash
sudo ufw allow 3306/tcp

```

## 8. Multimédia et Synchronisation <a name="8-media"></a>

### Plex Media Server

```bash
sudo ufw allow 32400/tcp

```

### Syncthing

```bash
sudo ufw allow 22000/tcp
sudo ufw allow 21027/udp

```

---

## 💡 Astuces de pro

* **Vérifier vos règles :** `sudo ufw status numbered`
* **Supprimer une règle :** Si vous voulez supprimer la règle n°3, faites `sudo ufw delete 3`.
* **Mode "Public" (SNCF, McDo, etc.) :** Si vous vous connectez à un Wi-Fi public, il est conseillé de désactiver toutes les exceptions ou de passer sur un profil "Public" via l'interface graphique GUFW pour bloquer toute intrusion [[03:31](http://www.youtube.com/watch?v=fwWDWSpjk_E&t=211)].
