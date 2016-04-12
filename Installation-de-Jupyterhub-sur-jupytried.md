
Les pas qui sont proposés ici sont inspirés de la procedure présentée par Nicolas Carenton lors de la _Install-party_ de Jupyterhub à l'IPSL en novembre 2015. Voir la procedure de Nicolas [ici](https://github.com/ncaripsl/jupyter/wiki/Jupyterhub-Installation).

### Introduction

Le serveur `jupytried` a été installé avec le système CentOS 6. A l'époque (fin 2015), les distributions à base de RedHat 6  semblaient être les plus éprouvées et utilisés pour l'installation de Jupyterhub, j'ai donc préféré de suivre aussi.<br>

Voici pas à pas les actions d'installation entreprises:<br>

### Installation des paquetages (sous `root`)
Ajout du _repository_ `epel-release` et quelques paquetages.<br>
    `yum install -y epel-release gcc git`<br>
    `yum install -y zeromq3-devel`<br>
<br>
    `curl -sL https://rpm.nodesource.com/setup | bash -`<br>
    `yum install -y nodejs<br>`
<br>
    `npm -g install npm@latest-2`<br>
    `npm install -g configurable-http-proxy`<br>
<br>
    `yum install -y wget`<br>

### Création du répertoire d'installation (sous `root`)
    `mkdir /opt/jupyter`

### Création de l'usager (et du groupe) pour gérer le service (sous `root`)
Par sécurité, il est préférable d'éviter que ce soit `root` qui lance directement le service.  La création d'un usager, sans mot de passe et avec peu de droits, pour gérer le service Jupyterhub limite l'action dans le serveur lors d'une éventuelle intrusion.<br>
<br>
    `groupadd jupyterweb`<br>
    `useradd jupyterweb -g jupyterweb`<br>
    `chown jupyterweb.jupyterweb /opt/jupyter`<br>

### Création de l'usager de test (sous `root`)
Creation d'un usager qui servira a tester la plateforme en utilisant les services de login classiques de Linux.<br>
<br>
    `groupadd ipsl`<br>
    `useradd testusr -g ipsl`<br>
    `passwd testusr`<br>

### Installation d'Anaconda - la distribution Python (sous `jupyterweb`)
On installe dans le repertoire créé précédemment et en tant que `jupyterweb`.<br>
<br>
    `su jupyterweb`<br>
    `cd /home/jupyterweb`<br>
<br>
 Attention à la version en cours d'Anaconda. Si vous suivez ces pas d'installation, vérifiez dans le [site](https://www.continuum.io/downloads) le lien à utiliser pour le téléchargement de l'installateur.  Récupérez le lien pour Python 3.x et non la 2.7.  Jupyterhub a besoin de la version 3.x pour fonctionner.<br>
<br>
    _`# RECUPERE LA DERNIERE VERSION anaconda3 POUR Linux. Ici le lien active le 12/01/2016`<br>_
    `wget https://3230d63b5fc54e62148e-c95ac804525aac4b6dba79b00b39d1d3.ssl.cf1.rackcdn.com/Anaconda3-2.4.1-Linux-x86_64.sh`<br><br>
    _`# INSTALLE ...`<br>_
    _`# --> Infos à donner lors de la procedure d'installation:`<br>_
    _`# `_ &nbsp;&nbsp;&nbsp; _`REPERTOIRE D'INSTALL ... /opt/jupyter/anaconda3`<br>_
    _`# `_ &nbsp;&nbsp;&nbsp; _`ADD TO PATH ............ NO ... (ne pas ajouter dans BASHRC de jupyterweb)`<br>_
    `bash Anaconda3-2.4.1-Linux-x86_64.sh`<br>

### Création des environnements virtuels Python 2 et 3 (sous `jupyterweb`)
Anaconda permet la création d'environnements virtuels avec, par exemple, différentes versions de Python, peu importe la version installée.  Ces environnements vont nous permettre, notamment, d'ajouter l'environnement Python 2 comme un nouvel kernel à Jupyterhub. On verra cela plus bas.<br>

    >`su jupyterweb`
    `/opt/jupyter/anaconda3/bin/conda create -n python2_venv python=2`
    `/opt/jupyter/anaconda3/bin/conda create -n python3_venv python=3`

### Installation de Jupyterhub (sous `jupyterweb`)
    `su jupyterweb`
    `source /opt/jupyter/anaconda3/bin/activate python3_venv`
    `pip install --upgrade jupyterhub ipython[notebook]`
    `pip install git+https://github.com/jupyter/sudospawner`
