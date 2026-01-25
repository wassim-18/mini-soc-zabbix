# 📦 Installation — Zabbix Server & Agent (Debian 12)

Ce guide décrit l’installation et la configuration de Zabbix Server
et des agents dans un environnement Linux sécurisé.

---

## ✅ Prérequis

- Debian 12 (serveur et clients)
- Accès root ou sudo
- Connexion réseau fonctionnelle
- Ports ouverts :
  - 10050 (Agent)
  - 10051 (Server)

---

## 🖥️ Installation du Zabbix Server

### 1. Mise à jour du système
---bash:

sudo apt update && sudo apt upgrade -y
2. Ajouter le dépôt officiel Zabbix
wget https://repo.zabbix.com/zabbix/6.4/debian/pool/main/z/zabbix-release/zabbix-release_6.4-1+debian12_all.deb
sudo dpkg -i zabbix-release_6.4-1+debian12_all.deb
sudo apt update

3. Installer Zabbix Server + Web + Agent
sudo apt install zabbix-server-mysql zabbix-frontend-php \
zabbix-nginx-conf zabbix-sql-scripts zabbix-agent \
mariadb-server -y

🗄️ Configuration de la base de données
1. Sécuriser MariaDB
sudo mysql_secure_installation

2. Créer la base Zabbix
sudo mysql -u root -p


Dans MariaDB :

CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;
CREATE USER 'zabbix'@'localhost' IDENTIFIED BY 'StrongPassword';
GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';
FLUSH PRIVILEGES;
EXIT;

3. Importer le schéma
zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | mysql -u zabbix -p zabbix

⚙️ Configuration du serveur

Éditer :

sudo nano /etc/zabbix/zabbix_server.conf


Modifier :

DBName=zabbix
DBUser=zabbix
DBPassword=StrongPassword

🌐 Configuration Web

Éditer :

sudo nano /etc/zabbix/nginx.conf


Modifier :

listen 80;
server_name zabbix.lab.local;

▶️ Démarrage des services
sudo systemctl enable --now zabbix-server zabbix-agent nginx mariadb


Vérifier :

systemctl status zabbix-server

💻 Installation de l’Agent Zabbix
1. Installer l’agent
sudo apt install zabbix-agent -y

2. Configurer l’agent
sudo nano /etc/zabbix/zabbix_agentd.conf


Modifier :

Server=IP_ZABBIX_SERVER
ServerActive=IP_ZABBIX_SERVER
Hostname=client-linux-01

3. Démarrer l’agent
sudo systemctl enable --now zabbix-agent

🔐 Sécurisation (Recommandé)
Pare-feu (nftables)
sudo nft add rule inet filter input tcp dport {10050,10051} accept

Désactiver accès root SSH
sudo nano /etc/ssh/sshd_config

PermitRootLogin no

sudo systemctl restart ssh

✅ Vérification

Sur le serveur :

ss -tulnp | grep 10051


Sur l’agent :

ss -tulnp | grep 10050


Dans l’interface web :
→ Configuration → Hosts → Agent disponible

🛠️ Dépannage
Agent non joignable
sudo systemctl restart zabbix-agent
sudo tail -f /var/log/zabbix/zabbix_agentd.log

Serveur ne démarre pas
sudo tail -f /var/log/zabbix/zabbix_server.log

👨‍💻 Auteur

Wassim Ben Younes
AEC — Infrastructure & Cybersécurité
