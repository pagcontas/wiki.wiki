### Instalando o JDK ( Java Development KIT)

* **[Windows](http://www.k19.com.br/artigos/instalando-o-jdk-java-development-kit/)**
* **[Linux](http://www.vivaolinux.com.br/artigo/Instalacao-e-Configuracao-do-JDK-7)**
* **[MacOsX](https://www.java.com/pt_BR/download/help/mac_install.xml)**

### Instalando o Netbeans com Glassfish

**INSTALANDO O NETBEANS NO UBUNTU**

1º: Baixar no Netbeans no link abaixo: https://netbeans.org

2º: Ao terminar o download, abrir a pasta onde foi salvo o Netbeans para verificar se foi salvo.

3º: Abrir o terminal do Ubuntu. Dentro do terminal do Ubuntu, entrar na pasta onde foi salvo o download do netbeans. Se o Netbeans estiver salvo na pasta download, basta digitar no terminal cd /home/Digitar-o-Nome-do-Usuário/Downloads. Você também pode abrir a pasta normalmente no ubuntu, na barra de endereço você copia o endereço e cola no terminal usando a tecla crtl + shift + V.

4º: Digitar ls -i depois teclar ENTER. Este comando vai exibir a permissão de cada arquivo.

5º: Digitar sudo chmod 777 netbeans apertar a tecla TAB para completar o nome do netbeans, depois teclar ENTER.

6º: Digitar o comando ./netbeans apertar a tecla TAB para completar o nome do netbeans, depois teclar ENTER que a instalação irá começar.

Observação: O JDK tem que estar instalado.

7º: O Glassfish4 já vem configurado no Netbeans

**Instalação no Windows e Mac é a mesma coisa só baixar o arquivo e Next e Next(Avançar) **


### Instalando e Configurando o Postgresql com pgAdmin III


**INSTALANDO O POSTGRESQL E PGADMIN3 NO UBUNTU**

Vamos iniciando a instalação com os seguintes comandos: 

# apt-get install postgresql pgadmin3 

Instalação feita, o próximo passo é alterar a senha do usuário postgres: 

# su postgres -c psql postgres 

ALTER USER postgres WITH PASSWORD 'senha';
\q 

Feito a instalação e mudança de senha do usuário postgres, você estará apto a desenvolver um trabalho no seu computador conectando normalmente ao postgres, porém, se a ideia é disponibilizar o acesso ao banco para receber conexões de outras máquinas, vai ter que alterar dois arquivos no diretório /etc/postgresql/8.3/main: postgresql.conf e pg_hba.conf. 

No arquivo postgresql.conf, na linha de configuração listen_addresses, descomente-a removendo o # e troque o localhost por *, deixando a linha assim: 

listen_addresses = '*'

Dessa forma seu PostgreSQL vai "escutar" não só conexões provenientes da sua própria máquina. 

A próxima configuração no mesmo arquivo é habilitar a encriptação de passwords, para fazer isso, descomente a linha abaixo removendo o #, ficando a linha assim: 

password_encryption = on

Finalmente a próxima configuração no arquivo pg_hba.conf. Neste arquivo você consegue restringir o acesso ao seu banco de dados por IP. Normalmente queremos liberar o acesso para todos os IPs em uma faixa, no meu exemplo, quero liberar para todas as máquinas da rede 192.168.0.0, então eu adiciono a seguinte linha: 

host all all 192.168.0.0 255.255.255.0 md5

Feito isso, basta reiniciar o PostgreSQL. 

# /etc/init.d/postgresql-8.3 restart 

**Instalação no Windows e Mac é a mesma coisa só baixar o arquivo e Next e Next(Avançar) **
