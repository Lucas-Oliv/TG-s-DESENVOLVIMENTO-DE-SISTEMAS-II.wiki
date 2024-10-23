# **Diagrama de sequência**

![image](https://github.com/user-attachments/assets/6267a0e1-3882-461d-9451-e115f99642db)
(Image A)

![image](https://github.com/user-attachments/assets/26b46f6f-3ba1-4ff4-9bc4-d9718be34b0e)
//Image A com algumas alterações que eu lembrei

# **GRASP**

**1. Controller:**
O objeto TransactionMonitor age como o Controller, recebendo requisições do UI e coordenando o fluxo entre a interface de usuário e os serviços externos, como a CryptoAPI. Ele tem a responsabilidade de lidar com as requisições dos traders e de monitorar as transações em tempo real.
* **J. Controller:**
O TransactionMonitor recebe todas as interações do UI, atuando como intermediário. Este padrão foi escolhido para manter a interface de usuário desacoplada da lógica do sistema e evitar que o código da UI dependa diretamente das APIs externas, mantendo o sistema mais modular e fácil de manter.

**2. Information Expert:**
O TransactionMonitor é também o Information Expert por ser responsável por coletar, processar e organizar as transações recebidas da CryptoAPI. Ele possui o conhecimento necessário para analisar os dados e gerar as informações para o usuário.
* **J. Information Expert:** Como o TransactionMonitor já lida diretamente com os dados das transações e suas regras de monitoramento, ele é o lugar ideal para processar e analisar essas informações, pois tem acesso completo a todas as informações relevantes.

**3. Creator:**
O TransactionMonitor cria instâncias ou ativa serviços no CryptoAPI para obter os dados das transações. Ele segue o padrão Creator, pois possui as informações necessárias para fazer isso.
* **J. Creator:** O TransactionMonitor é quem interage com a CryptoAPI, logo ele também deve criar e gerenciar as requisições para esta API, mantendo a responsabilidade de intermediar a comunicação.

**4. High Cohesion:**
Cada componente tem uma única responsabilidade clara. O UI é responsável por interagir com o usuário e exibir dados; o TransactionMonitor é responsável por processar e monitorar as transações; e o CryptoAPI é o serviço que fornece as transações em tempo real. Isso mantém cada componente focado e com alta coesão.
* **J. High Cohesion:** Utilizado para manter o sistema facilmente escalável e modular. Cada componente tem uma responsabilidade bem definida e há uma clara separação de preocupações entre a interface de usuário, o monitor de transações e o serviço externo.

**5. Low Coupling:**
O sistema foi projetado com baixo acoplamento. O TransactionMonitor interage com a CryptoAPI, mas não depende de detalhes específicos da implementação do serviço de API. Ele só consome os dados. Isso facilita futuras trocas ou atualizações na API sem alterar a lógica interna do monitoramento.
* **J. Low Coupling:** Utilizado para manter o sistema facilmente escalável e modular. Cada componente tem uma responsabilidade bem definida e há uma clara separação de preocupações entre a interface de usuário, o monitor de transações e o serviço externo.