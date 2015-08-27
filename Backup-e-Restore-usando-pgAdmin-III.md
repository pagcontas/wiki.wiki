### Acessando o pgAdmin III 

Abra o pgAdmin III (Windows, Linux e Mac) clicando duas vezes no mesmo.

No Object Browser será apresentado a conexão que configurou, ao clicar na mesma serão apresentados os dados da base e do servidor. 

![](https://github.com/pagcontas/Imagens/blob/master/Pgadmin_1.png)

Ao Expandir a conexão criada , são apresentados os dados das bases que constam no servidor, porém você somente terá acesso aos dados da base criada para sua hospedagem que será apresentada de outra forma.

![](https://github.com/pagcontas/Imagens/blob/master/Pgadmin_5.png) ![](https://github.com/pagcontas/Imagens/blob/master/Pgadmin_6.png)

### Configurando o Backup

Para Configurar o Backup, após a base de dados configurada, basta clicar com o botão direito sobre a base de dados e na opção Backup , será aberta a tela onde você deseja salvar o arquivo de backup , o formato do mesmo e qual encoding deve ser utilizado . Nas abas há opções que podem ser configuradas como, quais objetos deve ser gerado o script dentre outros basta e clique em Ok para iniciar .

* Filename: /CaminhoDoBackup/nomeDoBackup.backup
* Format: Custom
* Compress Ration:
* Enconding: UTF8
* Number Of Jobs:
* Rolename: postgres

![](https://github.com/pagcontas/Imagens/blob/master/Pgadmin_8.png)

### Restore
Para o Restore é bem semelhante .
Basta clicar com o botão direito sobre a base de dados e clicar em restore . Depois selecione o arquivo de backup em sua unidade e basta clicar em ok para iniciar .