

pgAdmin 4 v1.3 no Ubuntu 16.04, para Desktop: Instalar dependencias, criar um ambiente virtual, baixar, instalação e configurar.
<pre>
<code>sudo apt-get install virtualenv python-pip libpq-dev python-dev

cd
virtualenv pgadmin4
cd pgadmin4
source bin/activate

wget https://ftp.postgresql.org/pub/pgadmin3/pgadmin4/v1.3/pip/pgadmin4-1.3-py2.py3-none-any.whl

pip install pgadmin4-1.3-py2.py3-none-any.whl
</code>
</pre>

Configure pelo terminal:

Escreva SERVER_MODE = False em lib/python2.7/site-packages/pgadmin4/config_local.py para rodar a configuração em modo usuário único:

<code>echo "SERVER_MODE = False" >> lib/python2.7/site-packages/pgadmin4/config_local.py</code>

Execute no terminal:

<code>python lib/python2.7/site-packages/pgadmin4/pgAdmin4.py</code>

Acesse no Navegador http://localhost:5050
