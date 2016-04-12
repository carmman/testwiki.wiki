### 2/ Configure multiple kernels

#### Configuration du kernel de Python 2 pour Jupyterhub (sous `jupyterweb`)

     su jupyterweb
     source /opt/jupyter/anaconda3/bin/activate python2_venv
     pip install ipython[notebook]
     ipython kernelspec install-self --user
     ipython kernelspec install /home/jupyterweb/.local/share/jupyter/kernels/ --prefix=/opt/jupyter/anaconda3/envs/python3_venv

##### Install test notebook (as testusr)

     su testusr
     cd /home/testusr
     wget https://github.com/ncaripsl/jupyter/raw/master/my_kernel_notebook.ipynb


#### Démarrage du serveur Jupyterhub server (sous `jupyterweb`)

     cd /etc/jupyter
     /opt/jupyter/anaconda3/envs/python3_venv/bin/jupyterhub

Ouvrez un navigateur sur l'adresse `http://localhost:8000`

