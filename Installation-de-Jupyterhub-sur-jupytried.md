
Les pas qui sont proposés ici sont inspirés de la procedure présentée par Nicolas Carenton lors de la _Install-party_ de Jupyterhub à l'IPSL en novembre 2015. Voir la procedure de Nicolas [ici](https://github.com/ncaripsl/jupyter/wiki/Jupyterhub-Installation).

#### Introduction

Le serveur `jupytried` a été installé avec le système CentOS 6. A l'époque (fin 2015), les distributions à base de RedHat 6  semblaient être les plus éprouvées et utilisés pour l'installation de Jupyterhub, j'ai donc préféré de suivre aussi.<br>

Voici pas à pas les actions d'installation entreprises:<br>

#### Installation des paquetages (sous `root`)
Ajout du _repository_ `epel-release` et quelques paquetages.

    yum install -y epel-release gcc git
    yum install -y zeromq3-devel

    curl -sL https://rpm.nodesource.com/setup | bash -
    yum install -y nodejs

    npm -g install npm@latest-2
    npm install -g configurable-http-proxy

    yum install -y wget

#### Création du répertoire d'installation (sous `root`)

    mkdir /opt/jupyter

#### Création de l'usager (et du groupe) pour gérer le service (sous `root`)
Par sécurité, il est préférable d'éviter que ce soit `root` qui lance directement le service.  La création d'un usager, sans mot de passe et avec peu de droits, pour gérer le service Jupyterhub limite l'action dans le serveur lors d'une éventuelle intrusion.

    groupadd jupyterweb
    useradd jupyterweb -g jupyterweb
    chown jupyterweb.jupyterweb /opt/jupyter

#### Création de l'usager de test (sous `root`)
Creation d'un usager qui servira a tester la plateforme en utilisant les services de login classiques de Linux.

    groupadd ipsl
    useradd testusr -g ipsl
    passwd testusr

#### Installation d'Anaconda - la distribution Python (sous `jupyterweb`)
On installe dans le répertoire créé précédemment et en tant que `jupyterweb`.

    su jupyterweb
    cd /home/jupyterweb

 Attention à la version en cours d'Anaconda. Si vous suivez ces pas d'installation, vérifier dans le [site](https://www.continuum.io/downloads) le lien à utiliser pour le téléchargement de l'installateur.  Récupérer le lien pour Python 3.x et non la 2.7.  Jupyterhub a besoin de la version 3.x pour fonctionner.<br>
    <br>&nbsp;&nbsp;&nbsp;
    _# RECUPERE LA DERNIERE VERSION anaconda3 POUR Linux. Ici le lien active le 12/01/2016_<br>&nbsp;&nbsp;&nbsp;
    `wget https://3230d63b5fc54e62148e-c95ac804525aac4b6dba79b00b39d1d3.ssl.cf1.rackcdn.com/Anaconda3-2.4.1-Linux-x86_64.sh`<br>
    <br>&nbsp;&nbsp;&nbsp;
    _`# INSTALLE ...`<br>&nbsp;&nbsp;&nbsp;
    `# --> Infos à donner lors de la procedure d'installation:`<br>&nbsp;&nbsp;&nbsp;
    `#` &nbsp;&nbsp;&nbsp; `REPERTOIRE D'INSTALL ... /opt/jupyter/anaconda3`<br>&nbsp;&nbsp;&nbsp;
    `#` &nbsp;&nbsp;&nbsp; `ADD TO PATH ............ NO &nbsp;&nbsp; (ne pas ajouter dans BASHRC de jupyterweb)`<br>&nbsp;&nbsp;&nbsp;
    `#` &nbsp;&nbsp;&nbsp; `pour les reste, donner les valeurs par défaut.`_<br> &nbsp;&nbsp;&nbsp;
    `bash Anaconda3-2.4.1-Linux-x86_64.sh`

#### Création des environnements virtuels Python 2 et 3 (sous `jupyterweb`)
Anaconda permet la création d'environnements virtuels avec, par exemple, différentes versions de Python, peu importe la version installée.  Ces environnements vont nous permettre, notamment, d'ajouter l'environnement Python 2 comme un nouvel kernel à Jupyterhub. On verra cela plus bas.

    su jupyterweb
    /opt/jupyter/anaconda3/bin/conda create -n python2_venv python=2
    /opt/jupyter/anaconda3/bin/conda create -n python3_venv python=3

#### Installation de Jupyterhub (sous `jupyterweb`)
Pour l'installation on active avant l'environnement virtuel Python 3 d'Anaconda, puis on installe `jupyterhub`, `ipython` et `sudospawner`.

    su jupyterweb
    source /opt/jupyter/anaconda3/bin/activate python3_venv
    pip install --upgrade jupyterhub ipython[notebook]
    pip install git+https://github.com/jupyter/sudospawner

#### configuration des préférences des `sudoers` (sous `root`)
 A l'aide se la commande `visudo`, éditer le fichier `/etc/sudoers.tmp` ....

    visudo

1. ajouter les lignes suivantes:
    >`## Pour Jupyterhub`<br>
    `Cmnd_Alias JUPYTER_CMD = /opt/jupyter/anaconda3/envs/python3_venv/bin/sudospawner`<br>
    `jupyterweb ALL=(%ipsl) NOPASSWD:JUPYTER_CMD`<br>

1. ajouter à la variable `secure_path` le chemin:
    >`:/opt/jupyter/anaconda3/envs/python3_venv/bin`


#### Configuration de `shadow` (sous `root`)

     groupadd shadow
     chgrp shadow /etc/shadow
     chmod g+r /etc/shadow
     usermod -a -G shadow jupyterweb

#### Creation du répertoire d'execution (sous `root`)

     mkdir /etc/jupyter
     chown -R jupyterweb.jupyterweb /etc/jupyter

#### Génère le fichier de configuration pour Jupyterhub (sous `jupyterweb`)

    su jupyterweb
    cd /etc/jupyter
    /opt/jupyter/anaconda3/envs/python3_venv/bin/jupyterhub --generate-config

#### Configure Jupyterhub pour utiliser `SudoSpawner` (sous `jupyterweb`)

Ajouter la ligne suivante au fichier `/etc/jupyter/jupyterhub_config.py` généré dans l'étape précédente.<br>
>    `c.JupyterHub.spawner_class = 'sudospawner.SudoSpawner'`

#### Démarrage du serveur Jupyterhub server (sous `jupyterweb`)

     cd /etc/jupyter
     /opt/jupyter/anaconda3/envs/python3_venv/bin/jupyterhub

Ouvrez un navigateur sur l'adresse `http://localhost:8000`

