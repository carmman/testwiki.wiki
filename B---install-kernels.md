### 2/ Configure multiple kernels

#### Python 2 Kernel configuration (as jupyterweb)

     su jupyterweb
     source /opt/jupyter/anaconda3/bin/activate python2_venv
     pip install ipython[notebook]
     ipython kernelspec install-self --user
     ipython kernelspec install /home/jupyterweb/.local/share/jupyter/kernels/ --prefix=/opt/jupyter/anaconda3/envs/python3_venv

#### Install test notebook (as testusr)

     su testusr
     cd /home/testusr
     wget https://github.com/ncaripsl/jupyter/raw/master/my_kernel_notebook.ipynb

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