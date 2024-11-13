# **Diagrama de sequência**

![image](https://github.com/user-attachments/assets/7efab494-b93d-434a-b659-8b8c3818a300)

# **GRASP**

**1. Controller:**
O Control1 é responsável por coordenar as interações entre a interface de usuário (UI), Monitoramento de Transacao, e DAO. Ele é o ponto central que recebe as solicitações do usuário e controla o fluxo de mensagens, delegando tarefas para os objetos especializados.
* **J. Controller:**
Este padrão é utilizado para centralizar a lógica de coordenação em um único controlador (Control1), o que promove uma separação clara entre a interface e a lógica de negócio. Dessa forma, o controlador gerencia as operações de alto nível, facilitando a manutenção e permitindo que a interface permaneça focada em exibir informações e receber interações do usuário, sem conter lógica de negócio.

**2. Especialista na Informação:**
Monitoramento de Transacao e DAO são especialistas em seus respectivos dados e operações. Monitoramento de Transacao possui o conhecimento necessário para monitorar transações e detectar atividades suspeitas, enquanto DAO é especializado em lidar com a conexão ao banco de dados e recuperação de dados via ApiCrypto.
* **J. Especialista na Informação:** 
Este padrão distribui responsabilidades para as classes que possuem as informações necessárias para realizá-las. Isso mantém o encapsulamento e a coesão dos objetos, pois eles podem operar de maneira autossuficiente sem depender excessivamente de informações de outras classes. Monitoramento de Transacao pode processar transações sem precisar conhecer detalhes da conexão, e DAO manipula as operações de banco de dados diretamente.

**3. Criador:**
Monitoramento de Transacao é responsável por instanciar o DAO quando precisa de dados de transações para configurar alertas ou monitorar dados de atividades.
* **J. Criador:** 
O Criador é utilizado aqui porque Monitoramento de Transacao depende diretamente de DAO para realizar suas operações. Este padrão sugere que uma classe deve ser responsável por criar outra classe quando ela "possui" ou "utiliza fortemente" aquela classe. Como Monitoramento de Transacao precisa do DAO para obter dados do banco, ele se torna o criador natural desse objeto, simplificando o fluxo e tornando a dependência mais clara.

**4. Alta Coesão:**
Cada objeto (Control1, Monitoramento de Transacao, DAO) mantém um conjunto claro e focado de responsabilidades. Control1 coordena, Monitoramento de Transacao lida com a lógica de negócio relacionada ao monitoramento, e DAO trata exclusivamente da interação com o banco de dados.
* **J. Alta Coesão:** 
A alta coesão é importante para que cada objeto seja independente e focado em suas funções principais. Isso facilita o entendimento, teste e modificação do sistema. No design, cada classe realiza apenas as tarefas relevantes ao seu papel, tornando o sistema mais robusto e fácil de manter, pois cada componente pode evoluir sem impactar diretamente os outros.

**5. Baixo Acoplamento:**
O diagrama mantém cada componente com responsabilidades específicas e interações mínimas necessárias. Control1, Monitoramento de Transacao, e DAO não dependem diretamente uns dos outros para detalhes internos, e DAO interage com ApiCrypto apenas para recuperar e enviar dados.
* **J. Baixo Acoplamento:** 
O baixo acoplamento é essencial para reduzir as dependências entre módulos, facilitando a modificação e a substituição de componentes do sistema de maneira isolada. Por exemplo, se DAO precisar mudar a implementação para um novo banco de dados, essa mudança terá pouco impacto nos outros componentes, pois cada um deles tem um papel independente bem definido.