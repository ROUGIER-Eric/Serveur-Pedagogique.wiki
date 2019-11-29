# Le serveur
Cette installation 'test' a été réalisée sur un serveur VPS d'OVH (version minimale) sur laquelle est installé Ubuntu-18-04_Serveur.

L'adresse IP est la suivante : 54.38.180.246

## Installation d'Anaconda
1. On se connecte au serveur via `ssh` sur le compte `root` du serveur, puis on télécharge le script d'installation d'Anaconda : 

`# wget https://repo.anaconda.com/archive/Anaconda3-2019.10-Linux-x86$`

2. On exécute le script d'installation avec l'option `-u` pour pouvoir choisir l'installation d'Anaconda dans le répertoire existant `/usr/local/` :

`sh Anaconda3-2019.10-Linux-x86_64.sh -u`

3. **Attention :** après cette installation j'ai remarqué que le fichier `/etc/ld.so.conf.d/libc.conf` était modifié. Il faut absolument le remettre dans son état par défaut :

`# nano /etc/ld.so.conf.d/libc.conf`

Voici son contenu correct :

```
# libc default configuration
/usr/lib
```
On met à jour cette modification :

`# ldconfig`

## Installation de Jupyter Hub :
1. On installe les paquets nécessaires :

`# apt-get -y install python3-pip`  
`# apt-get -y install npm nodejs`  
`# npm install -g configurable-http-proxy`  
`# pip3 install jupyterhub`  
`# pip3 install --upgrade notebook`

2. Premier test de fonctionnement du serveur (non sécurisé) :

`# jupyterhub --no-ssl`

Le serveur est alors accessible à l'adresse : [http://54.38.180.246:8000](http://54.38.180.246:8000)

## Mise en place de la connexion sécurisée

1. Génération d'une clé et d'un certificat dans le répertoire `/home/ubuntu/`

`# cd /home/ubuntu/`

`/home/ubuntu# openssl req -x509 -nodes -days 365 -newkey rsa:1024 -keyout mykey.key -out mycert.pem`

2. On édit le fichier de configuation de JupyterHub (dans le répertoire `/home/ubuntu`) :

`/home/ubuntu# nano jupyterhub_config.py`

Il contient :

```
#-------------------------
# JupyterHub configuration
#-------------------------

c.JupyterHub.ssl_cert = '/home/ubuntu/mycert.pem'
c.JupyterHub.ssl_key = '/home/ubuntu/mykey.key'
c.JupyterHub.cookie_secret_file = '/home/ubuntu/jupyterhub_cookie_secret'
c.ConfigurableHTTPProxy.command = ['/usr/local/bin/configurable-http-proxy']
c.JupyterHub.port = 443
c.JupyterHub.base_url = '/jupyter'

```

## Lancer JupyterHub comme service du système

1. Éditer les fichiers `/lib/systemd/system/jupyterhub.service` et `/etc/systemd/system/jupyterhub.service` ainsi :

```
[Unit]
Description=Jupyterhub

[Service]
User=root
Environment="PATH=/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin"
ExecStart=/usr/local/bin/jupyterhub -f /home/ubuntu/jupyterhub_config.py

[Install]
WantedBy=multi-user.target
```

2. On met à jour la configuration

`# systemctl daemon-reload`

3. Pour démarrer le service : 

`# systemctl start jupyterhub`

4. Pour s'assurer que le service est lancé au démarrage du système :

`# systemctl enable jupyterhub.service`

5. Le serveur est maintenant accessible ici : [https://54.38.180.246/jupyter/](https://54.38.180.246/jupyter/)

Vous devez forcer l'acceptation du certificat à la première connexion.

### Installation de Latex exporter des documents en pdf
```
# apt install pandoc
# apt-get install --no-install-recommends texlive
#  apt-get install xzdec
# apt-get install --no-install-recommends texlive-latex-extra
# apt-get install --no-install-recommends texlive-xetex
# apt-get install --no-install-recommends texlive-generic-recommended
```

### Installation des bibliothèques supplémentaires pour Python

Pour partager des documents avec les utilisateurs JupyterHub

```
pip install nbgitpuller
```

Pour intégrer, entre autres, Python Tutor à un NoteBook Jupyter :

```
pip install metakernel
```