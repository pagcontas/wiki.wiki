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

### Possíveis Problemas ao usar o Xpert-Framework

* O glassfish não encontra o Data Source do glassfish-resources.xml 

Onde a solução será criar manualmente o datasource do glassfish e o recurso JNDI, a interface gráfica do admin do servidor facilita essa criação. [Exemplo](https://github.com/pagcontas/wiki/wiki/Criando-um-JDBC-Resources-e-Connection-Pools-no-Glassfish)

* A aplicação não executa no glassfish 4.x, apenas no 3.x 

A solução seria adicionar as seguintes propriedades no persistente.xml

`<property name="hibernate.transaction.jta.platform"`
                      `value="org.hibernate.service.jta.platform.internal.SunOneJtaPlatform" />`

Como o glassfish 4, segue a especificicação Java EE 7, é interessante também atualizar as dependências no pom.xml (no projeto base padrão é a 4.0.0), para ele já fique preparado para a especificação JPA 2.1:

**hibernate-core:**

<dependency>
            <groupId>org.hibernate</groupId>
            <artifactId>hibernate-core</artifactId>
            <version>4.3.5.Final</version>
</dependency>

**hibernate-entitymanager:**

<dependency>
            <groupId>org.hibernate</groupId>
            <artifactId>hibernate-entitymanager</artifactId>
            <version>4.3.5.Final</version>
</dependency>

* Usando o SQL Server o LazyDataModelImpl não faz a paginação e lança um erro

A solução seria configuração no persistence.xml

`<property name="hibernate.jdbc.use_scrollable_resultset" value="false" /> `