# LedgerViper Pro

## Autores:
Lucas de Oliveira

## Descrição do Projeto

### Problema ou Oportunidade Percebida:
À medida que as criptomoedas ganham terreno no cenário financeiro global, os investidores se deparam com a complexidade de acompanhar e administrar suas transações de maneira eficaz. A ausência de um sistema sólido e integrado para análise e gerenciamento de dados de log para carteiras de criptomoedas representa uma oportunidade inexplorada no mercado contemporâneo. Esta lacuna destaca a necessidade de uma solução inovadora que possa simplificar o monitoramento de transações, otimizar a gestão de investimentos e, ao mesmo tempo, oferecer insights valiosos para os investidores no dinâmico universo das criptomoedas.

### Justificativa:
A demanda por um sistema desse tipo surge da necessidade premente de rastrear transações, identificar tendências de mercado, detectar atividades suspeitas e tomar decisões de investimento informadas. Além disso, um sistema de gerenciamento de logs eficiente é essencial para garantir a conformidade com as regulamentações financeiras, promovendo a transparência e a confiança no mercado de criptomoedas.

### Descrição do Produto de Software:
O produto será um sistema de software abrangente projetado para coletar, armazenar, analisar e visualizar dados de log de diversas carteiras de criptomoedas. Ele oferecerá aos usuários a capacidade de monitorar suas transações em tempo real, identificar padrões de comportamento, detectar atividades suspeitas e gerar relatórios personalizados para facilitar a tomada de decisões de investimento.

## Clientes, Usuários e Envolvidos/Impactados:

### Clientes: 
Investidores individuais, institucionais, gerentes de fundos de hedge e empresas de auditoria financeira.
### Usuários Principais: 
Traders de criptomoedas, analistas de mercado, gerentes de compliance e profissionais de segurança cibernética.
### Demais Envolvidos/Impactados: 
Agências reguladoras e autoridades governamentais responsáveis pela supervisão do mercado de criptomoedas.

## Principais Critérios de Qualidade para o Produto:

* Precisão dos Dados: Fornecimento de dados precisos e atualizados.
* Facilidade de Uso: Interface do usuário intuitiva e amigável.
* Segurança: Segurança robusta com criptografia e controle de acesso.
* Desempenho: Capacidade de lidar eficientemente com grandes volumes de dados.
* Conformidade: Adequação às regulamentações financeiras e de segurança cibernética.

## Auditar Transações e Relatórios:

### Ator Principal: 
Profissional de Segurança Cibernética, Agências Reguladoras
### Objetivo: 
Garantir a integridade e conformidade dos dados.
### Especificação do Caso de Uso: 
Monitorar Transações em Tempo Real
### Descrição:
Permite que os traders de criptomoedas monitorem suas transações em tempo real, recebendo notificações sobre atividades relevantes.

### Ator Principal:
Trader de Criptomoedas

### Pré-condições:

O trader está autenticado no sistema e tem as permissões necessárias.

## Fluxo Principal:

O trader loga no sistema.
O sistema verifica a identidade e permissões do trader.
O trader acessa o painel de controle.
O sistema exibe as transações mais recentes em tempo real.
O trader configura alertas e notificações para transações específicas.
O sistema monitora transações e atividades, enviando notificações ou alertas conforme necessário.
O trader revisa os detalhes das transações e toma ações apropriadas.

## Fluxos Alternativos:

### Registro e Notificação de Incidentes: 
Em caso de problemas técnicos, o sistema registra o incidente e notifica os administradores.
### Investigação e Solução Temporária: 
Administradores investigam e implementam soluções temporárias.
### Análise Pós-Incidente:
Administradores realizam análise pós-incidente para prevenir futuros problemas.
## Requisitos Não Funcionais
### Desempenho: 
O sistema deve processar transações em tempo real com latência mínima.
### Confiabilidade: 
As notificações e alertas devem ser entregues de forma rápida e confiável.
### Segurança: 
Implementação de criptografia e controle de acesso robustos para proteger os dados monitorados.

| Caso de Uso         | Monitorar Transações em Tempo Real                |
|---------------------|---------------------------------------------------|
| Descrição           | Este caso de uso permite que os traders de criptomoedas monitorem suas transações em tempo real e recebam notificações sobre atividades relevantes para suas operações de investimento. Isso é crucial para permitir uma resposta rápida a oportunidades de negociação ou atividades suspeitas.  |
| Ator Principal      | Trader de Criptomoedas                            |
|                     | |
| Pré-condições    | 1. O trader está autenticado no sistema e tem as permissões necessárias para acessar a funcionalidade de monitoramento em tempo real.|
|                     | |
|  Fluxo Principal    | 1.1 O trader loga no sistema utilizando suas credenciais. |
|                     | 1.2 O sistema verifica a identidade e as permissões do trader. |
|                     | 1.3 O trader acessa o painel de controle do sistema. |
|                     | 1.5 O sistema exibe as transações mais recentes do trader em tempo real, incluindo detalhes como criptomoeda envolvida, quantidade, remetente/destinatário e timestamp. |
|                     | 1.6 O trader configura alertas e notificações para transações específicas ou atividades suspeitas, como transações acima de um determinado valor ou transações para endereços não autorizados. |
|                     | 1.7 O sistema monitora continuamente as transações e atividades, verificando se correspondem aos critérios definidos pelo trader. |
|                     | 1.8 Se uma transação que corresponde aos critérios definidos é identificada, o sistema envia uma notificação ou alerta imediato para o trader. |
|                     | 1.9 O trader recebe a notificação ou alerta e pode revisar os detalhes da transação suspeita diretamente no sistema. |
|                     | 1.10 O trader toma ação apropriada com base na transação identificada, como cancelar a transação, investigar mais a fundo ou reportar a atividade para as autoridades competentes. |
|                     | |
|---------------------|---------------------------------------------------|
| Fluxo Alternativos  |                                                   |
| 3a. Registro e Notificação de Incidentes | Se o sistema encontrar problemas técnicos durante o monitoramento em tempo real, ele registra o incidente em um log de erros para fins de rastreamento e auditoria. Após o registro, os administradores do sistema são automaticamente notificados sobre o incidente. |
| 3b. Investigação e Implementação de Solução Temporária | Após serem notificados sobre o incidente, os administradores iniciam uma investigação detalhada para identificar a causa raiz. Se possível, uma solução temporária é implementada para restaurar a funcionalidade normal do sistema enquanto a causa raiz é identificada e corrigida. |
| 3c. Análise Pós-Incidente e Prevenção de Problemas Futuros  | Após resolver o problema técnico, os administradores realizam uma análise pós-incidente para identificar maneiras de prevenir problemas semelhantes no futuro. Isso pode incluir revisão de processos, implementação de melhorias no sistema e atualizações de software para aumentar a estabilidade e confiabilidade do sistema.|
|---------------------|---------------------------------------------------|
| Requisitos Não-Funcionais  |                                                   |
|   |  O sistema deve ser capaz de monitorar e processar transações em tempo real com latência mínima.           |
|   |      As notificações e alertas devem ser entregues de forma rápida e confiável ao trader.                                             |
|   |            A segurança dos dados e transações monitoradas deve ser mantida em alto nível, com medidas adequadas de criptografia e controle de acesso.                                       |


![diagrama_caso_de_uso](https://github.com/user-attachments/assets/c116d8b7-c130-4832-9db2-3313b9911e7b)

