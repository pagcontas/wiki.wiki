 Glassfish - Secure Admin must be enabled to access the DAS remotely.
Salve galera,

Após a instalação do Glassfish, quando você tentar acessar o painel administrativo remotamente, você vai se deparar com a seguinte mensagem:

Secure Admin must be enabled to access the DAS remotely. 

Como liberar o acesso? 

1º Passo - Entre na pasta bin do glassfish e pare o servidor caso ele esteja rodando. Execute o seguinte comando:

$ ./asadmin stop-domain

2º Passo - Execute o seguinte comando e defina uma senha 

$ ./asadmin change-master-password --> a senha eh changeit

3º Passo - Inicie o servidor com o seguinte comando

$ ./asadmin start-domain

4º Passo - Defina uma senha administrativa, para acesso remoto

$ ./asadmin change-admin-password --> admin 

5º Passo - Faça a liberação para acesso remoto

$ ./asadmin enable-secure-admin --> admin admin

[Acesso Remoto](http://www.jvmhost.com/knowledgebase/article/226/glassfish--secure-admin-must-be-enabled-to-access-the-das-remotely/)