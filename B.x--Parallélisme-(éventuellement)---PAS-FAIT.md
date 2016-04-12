
### 3/ Configure parallel computing 

#### IPyParallel installation (as jupyterweb)

     source /opt/jupyter/anaconda3/bin/activate python3_venv
     pip install ipyparallel

Add the following line to /etc/jupyter/jupyter_notebook_config.py:

     c.NotebookApp.server_extensions.append('ipyparallel.nbextension')

#### Install test notebook (as testusr)

     su testusr
     cd /home/testusr
     wget https://github.com/ncaripsl/jupyter/raw/master/ipython_parallel_test_notebook.ipynb

ATTENTION, le wget ne fonctionne plus ... `ERREUR 404: Not Found.`
