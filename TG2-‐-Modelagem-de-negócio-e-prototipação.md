# Modelo de Domínio

![image](https://github.com/user-attachments/assets/7c3fc964-ac83-42ff-a084-afb3bd1c2910)

### Descrição da Modelagem de Domínio

1. Padrões de Análise
Padrões de análise foram utilizados para representar conceitos e entidades comuns em sistemas financeiros e de monitoramento de transações. Eles ajudaram a definir partes estruturais e comportamentais fundamentais do domínio. Algumas partes específicas da modelagem que foram influenciadas por padrões de análise incluem:

Usuários e Perfis de Acesso: O sistema contém múltiplos tipos de usuários (Trader, Profissional de Segurança Cibernética, Investidor). O padrão de análise para gerenciamento de usuários e permissões foi aplicado aqui, garantindo que cada usuário tenha acesso apenas às funcionalidades e dados relevantes com base em seu perfil.

Transações: A entidade Transação é um conceito central no domínio, representando o evento financeiro registrado no blockchain. Esse componente foi modelado seguindo um padrão de registro de transações com atributos como ID da transação, endereço de remetente, endereço de destinatário, valor, criptomoeda, data/hora e status.

Logs e Auditoria: O padrão de auditoria de dados foi aplicado para modelar as entidades responsáveis por capturar eventos de auditoria no sistema, como visualização e alterações nas transações, bem como o registro de incidentes.

Alertas e Notificações: Para gerenciar os alertas e notificações, utilizamos o padrão de eventos e assinaturas. Esse padrão nos ajudou a definir como os alertas são configurados pelos usuários, monitorados pelo sistema e disparados com base em certos critérios.

2. Casos de Uso
Muitas entidades e comportamentos foram derivadas diretamente dos casos de uso, uma vez que estes descrevem detalhadamente como os usuários interagem com o sistema. A partir dos casos de uso, conseguimos identificar as funcionalidades específicas que o sistema deve fornecer e como essas funcionalidades se relacionam com as entidades do domínio.

Caso de Uso: Monitoramento de Transações em Tempo Real
A partir deste caso de uso, foi modelada a entidade Transação, que inclui o comportamento de ser monitorada em tempo real. Também foi criado o conceito de Painel de Controle, onde o usuário pode visualizar as transações e configurar alertas.
Caso de Uso: Gerar Relatórios Personalizados
Este caso de uso gerou a entidade Relatório, que agrega informações sobre as transações, permitindo ao usuário personalizar os parâmetros (período, tipos de transação, etc.). O comportamento de exportação para diferentes formatos (PDF, CSV) foi modelado diretamente com base nos requisitos desse caso de uso.
Caso de Uso: Analisar Tendências de Mercado
A modelagem incluiu o componente de análise de mercado, derivado diretamente desse caso de uso. A entidade que representa o comportamento de análise de tendências está integrada ao painel de controle e permite ao usuário configurar visualizações de gráficos.

3. Modificações Realizadas
Algumas modificações foram realizadas durante a modelagem para garantir que o sistema seja escalável e possa acomodar diferentes tipos de criptomoedas, usuários e configurações de alertas:

Generalização da Entidade "Transação": Inicialmente, a transação estava fortemente vinculada a tipos específicos de criptomoedas. A modelagem foi ajustada para que a entidade Transação fosse suficientemente genérica, permitindo a inclusão de novas criptomoedas no futuro sem modificar o modelo central.

Extensibilidade de Perfis de Acesso: A modelagem inicial previa apenas três tipos de usuários (Trader, Profissional de Segurança, Investidor). Entretanto, o modelo foi adaptado para que novos perfis de acesso possam ser facilmente adicionados no futuro, caso novos requisitos ou tipos de usuários apareçam (por exemplo, agências reguladoras).

Logs de Auditoria Mais Detalhados: A entidade Log de Auditoria foi refinada para incluir informações detalhadas sobre as alterações feitas nas transações, como quem fez a modificação, quando foi feita e qual o estado anterior e posterior da transação. Isso foi adicionado como resultado da análise dos requisitos de conformidade e auditoria.

# Prototipação

![image](https://github.com/user-attachments/assets/31518e4d-28a8-4c66-b921-44a732fb321a)
