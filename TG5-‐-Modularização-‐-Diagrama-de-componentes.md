# Diagrama de componentes

![image](https://github.com/user-attachments/assets/a724ec37-7c98-4d02-94e8-973de7961ee9)

# Motivo de um componente estar conectado a outro

1. Frontend -o- BackendAPI: O Frontend (interface do usuário) se comunica com o BackendAPI para realizar operações no sistema, como exibir dados, configurar alertas e acessar funcionalidades de monitoramento e análise de transações.

1. BackendAPI -o- TransactionDB: O BackendAPI acessa o Banco de Dados de Transações para obter, inserir e atualizar informações sobre as transações monitoradas pelo sistema. Essa conexão é essencial para o armazenamento e recuperação dos dados de transações.

1. BackendAPI -o- UserDB: O BackendAPI precisa acessar o Banco de Dados de Usuários e Controle de Acesso para gerenciar informações de usuários, permissões e dados de controle de acesso.

1. BackendAPI -o- AuthService: O BackendAPI utiliza o Serviço de Autenticação e Autorização para verificar as credenciais dos usuários e garantir que eles tenham permissão para acessar determinadas funcionalidades do sistema.

1. BackendAPI -o- SecurityModule: O BackendAPI se conecta ao Módulo de Segurança e Criptografia para garantir que os dados de transações e de usuários sejam armazenados e transmitidos de forma segura, usando criptografia.

1. BackendAPI -o- AnalysisModule: O BackendAPI interage com o Módulo de Análise e Padrões para processar e analisar as transações em busca de padrões e comportamentos anômalos, permitindo o monitoramento de atividades suspeitas.

1. BackendAPI -o- ExchangeService: O BackendAPI utiliza o Serviço de Integração com Exchanges para se conectar com APIs de diferentes exchanges de criptomoedas, a fim de coletar dados atualizados de transações e cotação em tempo real.

1. AuthService -o- UserDB: O Serviço de Autenticação e Autorização verifica as credenciais dos usuários no Banco de Dados de Usuários e Controle de Acesso para autenticar e autorizar o acesso ao sistema.

1. SecurityModule -o- TransactionDB: O Módulo de Segurança e Criptografia interage com o Banco de Dados de Transações para criptografar e proteger os dados de transações armazenados.

1. SecurityModule -o- UserDB: O Módulo de Segurança e Criptografia também protege os dados de usuários e as informações de controle de acesso no Banco de Dados de Usuários e Controle de Acesso.

1. AnalysisModule -o- TransactionDB: O Módulo de Análise e Padrões acessa o Banco de Dados de Transações para processar e analisar os dados históricos em busca de tendências, padrões e anomalias que possam indicar atividades suspeitas.

1. ComplianceService -o- TransactionDB: O Serviço de Conformidade Regulatória utiliza o Banco de Dados de Transações para verificar se as transações realizadas no sistema estão em conformidade com as regulamentações financeiras aplicáveis.