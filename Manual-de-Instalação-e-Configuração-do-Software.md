![Tutorial](http://www.redeneobux.com/wp-content/uploads/2015/03/tutorial-xbmc-kodi-rede-neobux.jpg)

#### Esse Tutorial visa facilitar os usuários que desejam rodar a aplicação localmente em suas máquinas pessoais. Para isso, basta seguir os seguintes passos para que se possa rodar a aplicação sem nenhum tipo de problema.

***
### Primeira Etapa: Esse manual teve como base o Sistema Operacional: Windows
***
Para rodar o software é necessário atender os seguintes requisitos:

	1) Instalação do XAMPP 5.6.12  
![XAMPP](http://cdn.enovision.net/wp-content/uploads/image172.png)

[Clique aqui para baixar o XAMPP](https://www.apachefriends.org/pt_br/index.html)

	2) Após a instalação completa, a pasta do XAMPP será instalada no seguinte caminho (dependendo de qual diretório/pasta raiz da instalação que for escolhido): C:\XAMPP
	3) Mova a pasta do projeto (HelpDeskFGA) para a seguinte pasta: C:\XAMPP\htdocs
	4) Inicie o Apache e o MYSQL no painel de controle do XAMPP
	5) Abra o projeto em qualquer navegador atual digitando o endereço:   
                  localhost/HelpDeskFGA/index.php

***
### Segunda Etapa: É necessário instalar o Banco de Dados da Aplicação

![MySql](http://2.bp.blogspot.com/-LxKSYfDLZVU/VEQj0yFvp6I/AAAAAAAAA3Y/d8puxXsy7eI/s1600/langage_mysql.png)

      1) Com o XAMPP em funcionamento, acesse o PHPMyAdmin no navegador: localhost/phpmyadmin
      2) Crie um novo banco de dados chamado "helpdesk"
      3) Já dentro do banco, escolha a opção "Importar" no menu superior
      4) Clique em "selecionar arquivo" e escolha o script SQL "helpdesk.sql" (que se encontra em: C:\xampp\htdocs\HelpDeskFGA\db)
      5) Após carregar o arquivo, clique em "Executar" para finalizar a importação do Banco de Dados
***