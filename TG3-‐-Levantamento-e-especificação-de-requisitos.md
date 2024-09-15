# Requisitos Funcionais
Os requisitos funcionais descrevem o que o sistema deve fazer em termos de funcionalidades específicas. A partir dos casos de uso e da modelagem de domínio, podemos levantar os seguintes requisitos funcionais.

### 1. Autenticação e Controle de Acesso
O sistema deve permitir que os usuários se autentiquem usando suas credenciais (login e senha).
O sistema deve permitir diferentes níveis de acesso baseados no perfil do usuário (trader, investidor, gerente de compliance, profissional de segurança cibernética).
### 2. Monitoramento de Transações em Tempo Real
O sistema deve monitorar as transações de criptomoedas em tempo real e exibir as transações mais recentes no painel de controle.
O usuário deve ser capaz de configurar critérios de alerta (e.g., transações acima de certo valor ou para endereços suspeitos).
O sistema deve enviar notificações ou alertas imediatos ao usuário quando as transações atenderem aos critérios definidos.
### 3. Visualização de Transações e Carteiras
O sistema deve exibir o saldo das carteiras de criptomoedas do usuário em tempo real.
O sistema deve listar as transações realizadas, incluindo detalhes como origem, destino, valor e data/hora.
### 4. Geração de Relatórios Personalizados
O sistema deve permitir a geração de relatórios detalhados com base em transações específicas, períodos de tempo ou outros critérios definidos pelo usuário.
O sistema deve fornecer relatórios tanto em formato visual quanto exportáveis em CSV ou PDF.
### 5. Auditoria de Ações e Transações
O sistema deve registrar todas as ações do usuário (e.g., login, alterações de alertas, consultas de relatórios) para fins de auditoria.
O sistema deve ser capaz de rastrear e auditar cada transação realizada e as decisões tomadas com base nelas.
### 6. Conformidade e Verificação de Regulamentação
O sistema deve verificar a conformidade das transações com as regulamentações financeiras em vigor.
O sistema deve gerar relatórios de conformidade para auditorias e para os usuários que necessitem prestar contas a autoridades reguladoras.

# Requisitos Não Funcionais

Os requisitos não funcionais se referem à qualidade do sistema e às restrições técnicas que devem ser atendidas.

### 1. Desempenho
O sistema deve ser capaz de processar e exibir transações em tempo real com uma latência máxima de 1 segundo.
O sistema deve ser capaz de lidar com grandes volumes de dados sem comprometer o desempenho (escalabilidade).
### 2. Confiabilidade
As notificações e alertas devem ser entregues de forma rápida e confiável, com uma taxa de erro de entrega de menos de 0,1%.
O sistema deve ter uma disponibilidade mínima de 99,9%, garantindo acesso contínuo para monitoramento e auditoria.
### 3. Segurança
O sistema deve implementar autenticação forte (preferencialmente com dois fatores).
O sistema deve utilizar criptografia de ponta a ponta para todas as transações e dados sensíveis.
O acesso ao sistema deve ser controlado por permissões e perfis de usuário, minimizando riscos de acesso não autorizado.
### 4. Usabilidade
O sistema deve ter uma interface amigável e intuitiva, permitindo que traders e investidores configurem alertas e acessem informações rapidamente.
O painel de controle deve ser responsivo e adaptável a diferentes dispositivos (desktop, tablet, mobile).
### 5. Escalabilidade
O sistema deve ser projetado para escalar horizontalmente à medida que o número de usuários e transações aumenta.
O sistema deve ser capaz de suportar centenas de milhares de transações diárias.
### 6. Manutenibilidade
O sistema deve ser modular, facilitando futuras atualizações e a adição de novos recursos.
O código deve seguir boas práticas de documentação para garantir manutenibilidade e suporte por diferentes equipes.

# Priorização dos Requisitos

### Essenciais

* Autenticação de usuários.
* Monitoramento de transações em tempo real.
* Envio de notificações baseadas em critérios de alerta.
* Visualização de transações e saldos de carteiras.
* Segurança com criptografia e controle de acesso.

### Importantes

* Geração de relatórios personalizados.
* Auditoria de transações e ações do usuário.
* Verificação de conformidade com regulamentações.

### Desejáveis

* Interface responsiva e adaptada para dispositivos móveis.
* Exportação de relatórios em múltiplos formatos (CSV, PDF).
* Suporte a diferentes criptomoedas.

### Versões futuras

* Integração com outros sistemas financeiros para análise cruzada de dados.
* Suporte a análise preditiva de tendências de mercado.

# Regras de Negócio
As regras de negócio especificam como o sistema deve operar dentro de restrições legais ou organizacionais.

### 1. Conformidade Regulatória
O sistema deve garantir que todas as transações sejam auditáveis e que os relatórios gerados estejam em conformidade com as regulamentações financeiras locais e internacionais.
As transações acima de um valor específico (por exemplo, 10.000 USD) devem ser automaticamente sinalizadas para verificação de conformidade.
### 2. Limite de Transações Suspeitas
Transações realizadas para carteiras ou endereços previamente sinalizados como suspeitos devem ser bloqueadas automaticamente, e o usuário deve ser notificado.
### 3. Alertas e Notificações
Os usuários podem configurar alertas para transações que excedam um limite financeiro específico.
Notificações sobre atividades suspeitas devem ser enviadas aos profissionais de segurança cibernética para análise.
### 4. Auditoria e Rastreamento de Ações
Todas as ações do usuário dentro do sistema devem ser registradas para fins de auditoria, incluindo login, configuração de alertas, geração de relatórios, e visualização de transações.
Logs de auditoria devem ser mantidos por pelo menos 5 anos para garantir rastreabilidade e conformidade.
