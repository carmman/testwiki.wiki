## Installation de Jupyterhub sur `jupytried` - la VM pour le L-IPSL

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

### Création du répertoire d'installation (sous `root`)
`mkdir /opt/jupyter`

### Création de usager et du groupe qui gérera le service (sous `root`)
Par sécurité, il est préférable d'éviter que ce soit `root` qui lance directement le service.  La création d'un usager, sans mot de passe et avec peu de droits, pour gérer le service Jupyterhub limite l'action dans le serveur lors d'une éventuelle intrusion.<br>
<br>
`groupadd jupyterweb`<br>
`useradd jupyterweb -g jupyterweb`<br>
`chown jupyterweb.jupyterweb /opt/jupyter`<br>

### Création de usager de test (sous `root`)
`groupadd ipsl`<br>
`useradd testusr -g ipsl`<br>
`passwd testusr`<br>