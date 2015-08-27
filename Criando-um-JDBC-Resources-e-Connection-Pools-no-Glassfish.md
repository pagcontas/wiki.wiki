### Sobre

Serve para conexões do Glassfish com o Banco de Dados. Acessado através do Endereço: localhost:4848 (com glassfish executado)

### JDBC Connections Pools

Configuração dos atributos para uma conexão com o Banco de Dados

Ao Clicar na Pasta JDBC Connection Pools abrirá a seguinte tela a seguir:

![](https://github.com/pagcontas/Imagens/blob/master/pasta1/JDBC%20CP.png)

Logo depois clique em New, na tela que abrir deverá ser preechido os campos de acordo com os atributos a seguir:

![](https://github.com/pagcontas/Imagens/blob/master/pasta1/JDBC%20%20CP1.png)

Pool Name: NomeBancoDeDados

Resource Type: javax.sql.DataSource

Database Driver Vendor: Postgresql //Deverá existir o driver na pasta do Glassfish

Depois de Clicar em Avançar na próxima tela deverá ser preenchido apenas os atributos citados a baixo da seguinte maneira (Tabela Additional Propreties):

User:

Database:

Password:

ServerName:

PortNumber:

Abaixo imagem da tabela:

![](https://github.com/pagcontas/Imagens/blob/master/pasta1/JDBC%20CP4.png)

### JDBC Resources

Essa recurso devera pega o JDBC Connections Pools onde tem como principal finalidade a interface com java

Para abrir basta clicar na pasta JDBC Resources da seguinte maneira:

![](https://github.com/pagcontas/Imagens/blob/master/pasta1/JDBC%20Resources.png)

Onde os campos devem ser preenchidos da seguinte maneira:

![](https://github.com/pagcontas/Imagens/blob/master/pasta1/JDBC%20Resource.png)

JNDI Name: jdbc/NomeDaJNDIDS -> de acordo com o glassfish-resource.xml

Pool Name: MeuPC -> Pool criado no item anterior