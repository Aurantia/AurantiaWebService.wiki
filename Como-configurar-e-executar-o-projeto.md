Para utilizar o projeto, deve-se antes realizar algumas configurações no ambiente local do desenvolvedor para fazer com que o mesmo seja executado da forma correta. O primeiro passo é instalar os pacotes relacionados ao **POSTGRES**.
```sh
$ sudo apt-get install postgresql postgresql-contrib libpq-dev python-dev
```
Após instalarmos o POSTGRES na nossa máquina é necessário instalar dois pacotes do python, que serão utilizados para criar o ambiente virtual.
```sh
$ pip install virtualenv virtualenvwrapper
```
Além de fazer a instalação, ainda é preciso referenciar algumas variáveis para que os próximos comandos possam ser reconhecidos. Para tal, iremos adicionar após a última linha presente no arquivo **~/.bashrc** os seguintes comandos:
```sh
export WORKON_HOME=$HOME/.virtualenvs
source /usr/local/bin/virtualenvwrapper.sh
```
Para terminar esta parte, vamos recarregar o arquivo **bashrc**.
```sh
source ~/.bashrc
```
Agora, precisamos criar um ambiente virtual para isolarmos as dependências do nosso projeto.
```sh
$ mkvirtualenv aurantia-webservice
```
Após criarmos o nosso ambiente virutal, devemos ir até a pasta onde está o nosso projeto clonado e executar o seguinte comando:
```sh
$ pip install -r requirements.txt
```
O comando acima fará com que todas as depedências necessárias para o projeto ser executado, sejam baixadas e instaladas.
O próximo passo é configurar o ambiente virtual, para ele adicionar as variáveis que o nosso projeto precisa para ser executado. Para tal, vamos editar o arquivo **postactivate**. Este arquivo fica no seguinte diretório: $VIRTUAL_ENV/bin/postactivate. Com o arquivo aberto, adicione as seguintes linhas:
```sh
export APP_SETTINGS="settings.DevelopmentConfig"
export APP_TESTING="settings.TestingConfig"
export DATABASE_URL="your-database-url"
```
Na primeira linha definimos o tipo de configuração que queremos para quando o servidor local for executado(essa configuração está presente no arquivo **settings.py**). Na segunda linha definimos a configuração do servidor quando formos executar os testes, pois o modo DevelopmentConfig tem um debug ativado, enquanto o TestingConfig não tem(o debug atrapalha a execução dos testes). E na terceira linha definimos a url do banco de dados postgres.
Antes de subir o servidor, vamos criar as tabelas no nosso banco de dados, ou seja, iniciá-lo. Execute os seguintes comandos:
```sh
$ python manage.py db init
$ python manage.py db migrate
$ python manage.py db upgrade
```
Por fim, é preciso apenas executar o comando:
```sh
$ python manage.py runserver
```
Para testar, basta executar o seguinte comando:
```sh
$ curl -i http://127.0.0.1:8080/api/
```
O resultado será algo como:
```sh
HTTP/1.0 200 OK
Content-Type: application/json
Content-Length: 48
Server: Werkzeug/0.11.3 Python/2.7.6
Date: Fri, 05 Feb 2016 20:02:13 GMT

{
  "aurantia": "project", 
  "hello": "world"
}
```