# Caderno PHP e DB de dados do Vinicius

## Tutorial 1: Olá mundo php
Neste tutorial vamos ensinar a criar sua primeira pagina php

* tópicos:
* Baixar e instalar o XAMPP

Precisamos baixar o instalador do site: https://www.apachefriends.org/pt_br/index.html

* Rodar o Apache e o MySQL

No arquivo do controle do xampp, aperte o botão "start" e espere a cor do Apache e do MySQL ficar verde.

* Criar arquivo index.php no VSCode

No VSCode digite index.php no espaço para abrir a janela e começar a colocar os códigos 

* Criar um arquivo básico HTML: 5

Após criar o arquivo básico HTML: 5, não se esqueça de mudar a linguagem do arquivo para "pt-br"

* inserir a tag PHP

Digite < e ? e depois aperte em <+?+php, não se esqueça de fechar a tag usando ?+>.

* inserir comando ECHO

Escreva "ECHO" e clique no mesmo, abra "" e digite a sua frase para fazer um teste. Depois digite "https://localhost/(nome do seu arquivo)/" Pronto! Agora você tem a sua primeira pagina php

## Tutorial 2: Como criar uma conexão entre o banco de dados mysql e uma página php
Neste tutorial vamos ensinar a criar uma cpnexão entre o banco de dados mysql e uma página php

* tópicos:
* Baixar e instalar o XAMPP

Precisamos baixar o instalador do site: https://www.apachefriends.org/pt_br/index.html

* Rodar o Apache e o MySQL

No arquivo do controle do xampp, aperte o botão "start" e espere a cor do Apache e do MySQL ficar verde.

* Criar arquivo index.php no VSCode

No VSCode digite index.php no espaço para abrir a janela e começar a colocar os códigos 

* Criar um arquivo básico HTML: 5

Após criar o arquivo básico HTML: 5, não se esqueça de mudar a linguagem do arquivo para "pt-br"

* inserir a tag PHP

Digite < e ? e depois aperte em <+?+php, não se esqueça de fechar a tag usando ?+>.

* Digitar o nome das variáveis

 dentro do <+?+php Digite: 
$servidor = "nome do servidor"
$usuario = "nome do usuário"
$senha = "a senha"
$nomedb = "nome do banco de dados"

* Digite a maneira que a conexão será estabelecida

Escreva:  $conn = new mysqli ($servidor, $usuario, $senha, $nomedb);

    if ($conn->connect_error) {

    }
Após isso escreva: echo "Conectando ao banco de dados" . "<+br+>"

* Colocar a pasta no lugar certo

Coloque a sua pasta no arquivo chamado "htdocs" e depois digite "https://localhost/(nome do seu arquivo)/" Pronto! Agora você torça para dar certo e sair a mensagem "Conectando ao banco de dados".

## Tutorial 3: Como fazer uma consulta de banco de dados mysql
Neste tutorial vamos ensinar a consultar o banco de dados mysql

* Conectar ao banco de dados

Junte ao que foi feito no tutorial 2

* Pegar o templete no link abaixo

aqui: https://www.w3schools.com/php/php_mysql_select.asp

* Mudar para as informações corretas

digitar os tópicos inseridos na agenda php

* Commitar tudo e ver se funcionou

faça o memso processo de entrar no site do xampp e colcoar o nome do arquivo, depois atualize e ve se deu certo 