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
c.JupyterHub.port = 8080
#c.JupyterHub.base_url = '/jupyter'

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
### Quelques paquets supplémentaires

```
apt-get install -yq --no-install-recommends libffi-dev libgmp-dev zlib1g-dev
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

Pour le calcul formel :

```
pip3 install sympy
```

## Installation de nbgrader : évaluation et correction automatique de classeurs

Voici la méthode décrite par Olivier LECLUSE ici : [https://lecluseo.scenari-community.org/jupyter_web/co/g_nbgrader.html](https://lecluseo.scenari-community.org/jupyter_web/co/g_nbgrader.html)

nbgrader nécessite la version 1.2.x de SQLAlchemy. Il ne fonctionnera pas avec la version 1.3 ou ultérieure. Il faut donc commencer par installer cette version particulière :

```
pip install SQLAlchemy==1.2.19
```

On installe ensuite nbgrader de manière tout à fait classique :

```
pip install nbgrader
```

On active enfin l'extension dans Jupyter :

```
/usr/local/bin/jupyter nbextension install --sys-prefix --py nbgrader --overwrite
/usr/local/bin/jupyter nbextension enable --sys-prefix --py nbgrader
/usr/local/bin/jupyter serverextension enable --sys-prefix --py nbgrader
```

Créez le dossier d'échange

```
mkdir -p /srv/nbgrader/exchange
chmod ugo+rw /srv/nbgrader/exchange
```

Créer le fichier de configuration `nbgrader_config.py` dans le dossier `.jupyter` de votre espace personnel (ou autre dossier dans le path de jupyter) avec le contenu suivant.

```
c = get_config()
c.Exchange.course_id = "cours_MON_LOGIN"
c.Exchange.root = '/home/MON_LOGIN'
c.IncludeHeaderFooter.header = "source/header.ipynb"
```

Et d'autres :

```
pip install mobilechelonian nbconvert matplotlib folium geopy ipython-sql pillow nbautoeval jupyterlab-server jupyter_contrib_nbextensions
/usr/local/bin/jupyter contrib nbextension install --sys-prefix
```

## Installation de Apache, MySql et Proftpd
On commence par l'installation du serveur LAMP :
```
apt install apache2 php libapache2-mod-php mysql-server php-mysql
```

La pile LAMP est alors installée. Cependant la plupart des scripts PHP (CMS, forums, applications web en tout genre) utilisent des modules de PHP pour bénéficier de certaines fonctionnalités.

Voici comment installer les modules les plus courants : 

```
apt install php-curl php-gd php-intl php-json php-mbstring php-xml php-zip
```

Pour permettre à chaque utilisateur d'avoir son espace peronnel, on édite le fichier `/etc/apache2/mods-enabled/php7.2.conf` et on commente les lignes commençant par ## :

```
# Running PHP scripts in user directories is disabled by default
# 
# To re-enable PHP in user directories comment the following lines
# (from <IfModule ...> to </IfModule>.) Do NOT set it to On as it
# prevents .htaccess files from disabling it.
##<IfModule mod_userdir.c>
##    <Directory /home/*/public_html>
##        php_admin_flag engine Off
##    </Directory>
##</IfModule>
```

On active le module `userdir`, puis on redémarre le serveur Apache :

```
a2enmod userdir
systemctl restart apache2
```

### Apache sécurisé sur le port 443 :
Le module mod_ssl est disponible dans le paquet apache2-common. Exécutez la commande suivante à l'invite du terminal pour activer le module mod_ssl :

```
a2enmod ssl
```

Pour configurer Apache2 pour HTTPS, saisissez les informations suivantes :

```
a2ensite default-ssl
```

Pour rediriger `http` vert `https`, il faut avoir le `mod_rewrite` activé :

```
a2enmod rewrite
systemctl restart apache2
```

On ajoute la ligne suivante dans entre les balises `<VirtualHost *:80>` et `</VirtualHost>` du fichier  
`/etc/apache2/sites-enabled/000-default.conf` :

```
Redirect permanent / https://54.38.180.246/
```


On redémarre le service :

```
service apache2 restart
```

### On installe également le serveur Proftpd :

```
apt install proftpd-basic
```

### On active le module ssl :

Aller dans le dossier de configuration proftpd

```
cd /etc/proftpd/
```

Créer le dossier ssl

```
sudo mkdir ssl
```

Se déplacer dans

```
cd ssl/
```

Générer le certificat ssl

```
sudo openssl req -x509 -nodes -days 365 -newkey rsa:1024 -out proftpd-rsa.pem -keyout proftpd-key.pem
```

Protéger la clé

```
sudo chmod 440 proftpd-key.pem
```

On édite le fichier `/etc/proftpd/proftpd.conf` pour décommenter la ligne :

```
#
# This is used for FTPS connections
#
Include /etc/proftpd/tls.conf
```

On édite le fichier `/etc/proftpd/tls.conf` afin d'avoir les lignes suivantes actives :

```
<IfModule mod_tls.c>
TLSEngine                               on
TLSRSACertificateFile                   /etc/proftpd/ssl/proftpd-rsa.pem
TLSRSACertificateKeyFile                /etc/proftpd/ssl/proftpd-key.pem
TLSRequired                             on
</IfModule>
```

On redémarre le service :

```
service proftpd restart
``` 


### Pour administer MySQL :
La version de `phpmyadmin` d'Ubuntu a un petit bug, on installe manuellement la dernière version du logiciel, après avoir installé le paquet de la distribution :
```
apt install phpmyadmin
mv /usr/share/phpmyadmin/ /usr/share/phpmyadmin.bak
mkdir /usr/share/phpmyadmin/
cd /usr/share/phpmyadmin/
wget https://files.phpmyadmin.net/phpMyAdmin/4.9.4/phpMyAdmin-4.9.4-all-languages.tar.gz
tar xzf phpMyAdmin-4.9.4-all-languages.tar.gz
mv phpMyAdmin-4.9.4-all-languages/* /usr/share/phpmyadmin
rm /usr/share/phpmyadmin/phpMyAdmin-4.9.4-all-languages.tar.gz
rm -rf /usr/share/phpmyadmin/phpMyAdmin-4.9.4-all-languages
```
On édite le fichier `/usr/share/phpmyadmin/libraries/vendor_config.php` en modifiant ces lignes :
```
define('TEMP_DIR', '/var/lib/phpmyadmin/tmp/');
define('CONFIG_DIR', '/etc/phpmyadmin/');
```
## Installation de la structure générale du serveur

Les comptes utilisateurs seront créés automatiquement à partir d'un fichier csv extrait de la base IACA du réseau pédagogique. Ce fichier a la forme suivante :

```
NOM Prénoms,identifiant IACA,Prénom,NOM,Niveau Code
```

```
# -*- coding: UTF-8 -*-

import os
import csv

# Administrateur Jupyter Hub
ADMIN = "ubuntu"


print("1 Installation des modules nécessaires pour Jupyter-Hub.")
print("2 Copie des fichiers dans le répertoire de l'admin Jupyter-Lab.")
print("3 Installation des groupes et répertoires partagés.")
print("4 Création des comptes des élèves.")
print("5 Déploiement de la conf nbgrader pour les profs.")
print("6 Supprimer des comptes.")
rep = input("Que faire ? : ")

if rep == "1":
    os.system("apt-get update && apt-get install -yq --no-install-recommends"
              +" python3-pip"+" git"+" g++"+" gcc"+" libc6-dev"
              +" libffi-dev"+" libgmp-dev"+" make"+" xz-utils"
              +" zlib1g-dev"+" gnupg"+" vim"+" texlive-xetex"
              +" pandoc"+" sudo"+" netbase"+" locales")
    os.system("pip install SQLAlchemy==1.2.19 nbgrader nbconvert==5.4.1 && "\
              +"jupyter nbextension install --sys-prefix --py nbgrader --overwrite && "\
              +"jupyter nbextension enable --sys-prefix --py nbgrader && "\
              +"jupyter serverextension enable --sys-prefix --py nbgrader && "\
              +"jupyter nbextension disable --sys-prefix formgrader/main --section=tree && "\
              +"jupyter serverextension disable --sys-prefix nbgrader.server_extensions.formgrader")
    os.system(f"pip install mobilechelonian nbconvert pandas matplotlib folium geopy ipython-sql metakernel"\
              +" pillow nbautoeval jupyterlab-server jupyter_contrib_nbextensions")
    os.system("jupyter contrib nbextension install --sys-prefix")

if rep == "2":
    os.system(f"mkdir -p /home/{ADMIN}/.jupyter && mkdir /home/{ADMIN}/source")
    os.system(f"cp nbgrader_config.py /home/{ADMIN}/.jupyter/nbgrader_config.py")
    os.system(f"cp header.ipynb /home/{ADMIN}/source")
    os.system(f"chown -R {ADMIN} /home/{ADMIN} && chmod 700 /home/{ADMIN}")
    os.system(f"mkdir -p /srv/nbgrader/exchange && chmod ugo+rw /home/{ADMIN}/srv/nbgrader/exchange")
    os.system(f"cp -R exemples /home/{ADMIN}")
    os.system(f"chown -R {ADMIN} /home/{ADMIN}/exemples")

if rep == "3":
   os.system("/usr/sbin/groupadd ELEVE")
   os.system("/bin/mkdir /var/eleves")
   os.system("/bin/chgrp -R ELEVE /var/eleves")
   os.system("/bin/chmod -R 750 /var/eleves")
   os.system("/usr/sbin/groupadd PROF")

   groupes = ['SNT', '1NSI', 'TNSI', '1STI', 'TSTI']
   for groupe in groupes:
      os.system(f"/bin/mkdir /var/eleves/{groupe}")
      os.system(f"/bin/mkdir /var/eleves/{groupe}/partage")
      os.system(f"/usr/sbin/groupadd {groupe}")
      os.system(f"/bin/chown root:PROF /var/eleves/{groupe}")
      os.system(f"/bin/chmod -R 1775 /var/eleves/{groupe}")
      os.system(f"/bin/chown root:{groupe} /var/eleves/{groupe}/partage")
      os.system(f"/bin/chmod -R 775 /var/eleves/{groupe}/partage")


if rep == "4":
    #file = open('login-NSI-test.csv','r')
    file = open('login-eleves-rectif.csv','r')

    reader = csv.DictReader(file, delimiter=',')

    liste = []
    for row in reader:
        liste.append({'LOGIN' : row['NOMLOGMI'],\
         'PRENOM' : row['PRENOM1'],\
         'NOM' : row['NOM'],\
         'PASS' : 'pgdg',\
         'GROUP' : row['SGR']\
         })
    file.close()

    for user in liste:
        user['GROUP'] = user['GROUP'][:1]
        if user['GROUP'] == '1':
            user['GROUP'] = '1NSI'
        elif user['GROUP'] == '2':
            user['GROUP'] = 'SNT'
        elif user['GROUP'] == "T":
            user['GROUP'] = 'ISN'
        LOGIN = user['LOGIN']
        COMMENTAIRE = user['NOM'] + "," + user['PRENOM'] + "," + user['GROUP']
        print(f"Création du compte {LOGIN}")
        os.system(f"/usr/sbin/useradd {LOGIN} --comment {COMMENTAIRE} --home /home/{LOGIN} --create-home --shell /bin/bash")
        os.system(f"echo {LOGIN}:pgdg | /usr/sbin/chpasswd")
        os.system(f"/bin/chmod -R 700 /home/{LOGIN}/")
        os.system(f"/bin/mkdir /home/{LOGIN}/public_html")
        os.system(f"/bin/chmod -R 755 /home/{LOGIN}/public_html")
        os.system(f"/bin/chown -R {LOGIN}:{LOGIN} /home/{LOGIN}")
        os.system(f"usermod -aG ELEVE {LOGIN}")
        GROUP = user['GROUP']
        os.system(f"usermod -aG {GROUP} {LOGIN}")
        os.system(f"mkdir /home/{LOGIN}/partages")
        os.system(f"mount --bind /var/eleves/{GROUP} /home/{LOGIN}/partages")
        fichier = open("/etc/partages/partages-bind", "a")
        fichier.write(f"/var/eleves/{GROUP};{LOGIN}\n")
        fichier.close()

if rep == "5":
   r = "o"
   while r == "O" or r == "o":
       LOGIN = input("Nom d'utilisateur : ")
       rep2 = input("Faut-il créer le compte ? (O/n)) ")
       if rep2 == "O" or rep2 == "o":
           print(f"Création du compte {LOGIN}")
           os.system(f"/usr/sbin/useradd {LOGIN} --home /home/{LOGIN} --create-home --shell /bin/bash")
           os.system(f"echo {LOGIN}:pgdg | /usr/sbin/chpasswd")
           os.system(f"/bin/chmod -R 700 /home/{LOGIN}/")
           os.system(f"/bin/mkdir /home/{LOGIN}/public_html")
           os.system(f"/bin/chmod -R 755 /home/{LOGIN}/public_html")
           os.system(f"mkdir /home/{LOGIN}/partages")
           os.system(f"mount --bind /var/eleves /home/{LOGIN}/partages")
           fichier = open("/etc/partages/partages-bind", "a")
           fichier.write(f"/var/eleves/;{LOGIN}\n")
           fichier.close()
       GROUPS = ["PROF", "SNT", "1NSI", "ISN", "ELEVE"]
       for GROUP in GROUPS:
           os.system(f"usermod -aG {GROUP} {LOGIN}")
   # Deploiement de la conf nbgrader pour les profs
       os.system(f"mkdir -p /home/{LOGIN}/.jupyter")
       os.system(f'cat /home/{ADMIN}/.jupyter/nbgrader_config.py |sed -e "s/{ADMIN}/{LOGIN}/g" > /home/{LOGIN}/.jupyter/nbgrader_config.py')
       os.system(f"mkdir /home/{LOGIN}/source")
       os.system(f"cp /home/{ADMIN}/source/header.ipynb /home/{LOGIN}/source")
       os.system(f"cp -r /home/{ADMIN}/exemples /home/{LOGIN}")
       os.system(f"mv /home/{LOGIN}/exemples/nbgrader/* /home/{LOGIN}/source")
       os.system(f"rm -r /home/{LOGIN}/exemples/nbgrader")
       os.system(f"/bin/chown -R {LOGIN}:{LOGIN} /home/{LOGIN}/source")
       os.system(f'su {LOGIN} -c "/usr/local/bin/jupyter nbextension enable --user formgrader/main --section=tree"')
       os.system(f'su {LOGIN} -c "/usr/local/bin/jupyter serverextension enable --user nbgrader.server_extensions.formgrader"')
       r = input("Un autre ? (O/n) ")


if rep == "6":
   r = "o"
   while r == "O" or r == "o":
       LOGIN = input("Nom d'utilisateur : ")
       os.system(f"umount /home/{LOGIN}/partages")
       os.system(f"sed -i -e '/{LOGIN}/ d' /etc/partages/partages-bind")
       os.system(f"userdel -r {LOGIN}")
       r = input("Un autre ? (O/n) ")

os.system("service jupyterhub restart")
```

## Montages automatiques des dossiers `partages` :
Un fichier de mémorisation des dossiers à monter est créé `/etc/montage-bind`. Il contient le dossier à monter ainsi que le nom de l'utilisateur. Voici un exemple de son contenu :

```
/var/eleves;eric
/var/eleves;paul
/var/eleves;daniel
/var/eleves/1NSI;eleve1
/var/eleves/SNT;eleve2
```

Ce fichier est utilisé par un script `/usr/local/bin/montage-partages.sh` :

```
#!/bin/bash

# Montage du dossier de partages

FICHIER='/etc/partages/partages-bind'

for ligne in `cat $FICHIER`
do
CHEMIN=`echo $ligne | awk -F";" '{ print $1 }'`
LOGIN=`echo $ligne | awk -F";" '{ print $2 }'`

echo $CHEMIN
echo $LOGIN

mount --bind $CHEMIN /home/$LOGIN/partages
done
```

Pour lancer automatiquement le script au démarage du système on crée le fichier `/etc/init.d/montage-partages` :

```
#!/bin/sh -e
#
### BEGIN INIT INFO
# Provides:          montage-partages
# Required-Start:    $all
# Required-Stop:
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: Montage des dossiers partagés par les élèves et profs
### END INIT INFO

DAEMON="/opt/montage-partages.sh" #ligne de commande du programme, attention à l'extension .py.
DAEMONUSER="root" #utilisateur du programme
daemon_NAME="montage-partages" #Nom du programme (doit être identique à l'exécutable).
#Attention le script est un script bash, le script ne portera donc pas l'extension .py mais .sh.

PATH="/sbin:/bin:/usr/sbin:/usr/bin" #Ne pas toucher

test -x $DAEMON || exit 0

. /lib/lsb/init-functions

d_start () {
        log_daemon_msg "Starting system $daemon_NAME Daemon"
	start-stop-daemon --background --name $daemon_NAME --start --quiet --chuid $DAEMONUSER --exec $DAEMON
        log_end_msg $?
}


case "$1" in

        start)
                d_${1}
                ;;
        *)
                echo "Usage: /etc/init.d/$daemon_NAME {start}"
                exit 1
                ;;
esac
exit 0
```

```
#!/bin/sh -e
#
### BEGIN INIT INFO
# Provides:          montage-partages
# Required-Start:    $all
# Required-Stop:
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: Montage des dossiers partag�s par les �l�ves et profs
### END INIT INFO

DAEMON="/opt/montage-partages.sh" #ligne de commande du programme, attention � l'extension .py.
DAEMONUSER="root" #utilisateur du programme
daemon_NAME="montage-partages" #Nom du programme (doit �tre identique � l'ex�cutable).
#Attention le script est un script bash, le script ne portera donc pas l'extension .py mais .sh.

PATH="/sbin:/bin:/usr/sbin:/usr/bin" #Ne pas toucher

test -x $DAEMON || exit 0

. /lib/lsb/init-functions

d_start () {
        log_daemon_msg "Starting system $daemon_NAME Daemon"
        start-stop-daemon --background --name $daemon_NAME --start --quiet --chuid $DAEMONUSER --exec $DAEMON
        log_end_msg $?
}


case "$1" in

        start)
                d_${1}
                ;;
        *)
                echo "Usage: /etc/init.d/$daemon_NAME {start}"
                exit 1
                ;;
esac
```

## Pour la gestion des certificats :

[https://services.renater.fr/tcs/faq/tcs_serveurs/demande](https://services.renater.fr/tcs/faq/tcs_serveurs/demande)