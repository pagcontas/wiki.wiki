### Pelo Gui do GlassFish
Com o Terminal aberto (Linux) digite os seguintes comandos:

**Start GlassFish** (Primeiramente o Servidor GlassFisher Precisa ser Startado)

`cd /opt/` ---> Entrar na pasta que esta o GlassFisher

`glassfish4/glassfish/domains/domain1 start-domain`

**Stop GlassFish** (Se precisar para o Servidor GlassFisher)

`cd /opt/` ---> Entrar na pasta que esta o GlassFisher

`glassfish4/glassfish/domains/domain1 stop-domain`

**Deploy**

Depois que o GlassFisher estiver Startado vá no seguinte endereço em seu Brownser

`localhost:4848` E procure Aplications e na Tabela Deployed Aplications clique no Botao Deploy onde abrirá uma janela para você procurar pelo o arquivo .war que fica dentro da pasta do projeto que você deseja dar deploy selecione o mesmo coloque o nome que ficaram na url la em Context Root e depois clique em Ok aguarde e acesse o endereço para saber se esta ok, exemplo: localhost:8080/"nomeDoSistemaQueEstaEmContext Root"

**Undeploy**

Faça o mesmo procedimento do deploy de acesso ao glassfisher (localhost:4848) e acesse Aplications onde na tabela de Deployed Applications selecione o projeto que você deseja dar Undeploy onde depois de selecionado o mesmo um botão será ativado (Undeploy) clique no mesmo e arguarde se ocorrer tudo bem o projeto sumira desta tabela.


### Pelo NetBeans

**Deploy**

Clicar com o botão direito do mouse em cima do projeto e selecione primeiro a opção Limpar e Construir, depois que terminar clique novamente com o botão direito do mouse novamente em cima do projeto e clique em Executar.

**Undeploy**

Não existe a opção no Netbeans