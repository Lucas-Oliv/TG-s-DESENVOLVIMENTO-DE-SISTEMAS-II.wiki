#  Diagrama de sequência

![image](https://github.com/user-attachments/assets/6267a0e1-3882-461d-9451-e115f99642db)

# GRASP

1. Controller:
O objeto TransactionMonitor age como o Controller, recebendo requisições do UI e coordenando o fluxo entre a interface de usuário e os serviços externos, como a CryptoAPI. Ele tem a responsabilidade de lidar com as requisições dos traders e de monitorar as transações em tempo real.

2. Information Expert:
O TransactionMonitor é também o Information Expert por ser responsável por coletar, processar e organizar as transações recebidas da CryptoAPI. Ele possui o conhecimento necessário para analisar os dados e gerar as informações para o usuário.

3. Creator:
O TransactionMonitor cria instâncias ou ativa serviços no CryptoAPI para obter os dados das transações. Ele segue o padrão Creator, pois possui as informações necessárias para fazer isso.

4. High Cohesion:
Cada componente tem uma única responsabilidade clara. O UI é responsável por interagir com o usuário e exibir dados; o TransactionMonitor é responsável por processar e monitorar as transações; e o CryptoAPI é o serviço que fornece as transações em tempo real. Isso mantém cada componente focado e com alta coesão.

5. Low Coupling:
O sistema foi projetado com baixo acoplamento. O TransactionMonitor interage com a CryptoAPI, mas não depende de detalhes específicos da implementação do serviço de API. Ele só consome os dados. Isso facilita futuras trocas ou atualizações na API sem alterar a lógica interna do monitoramento.