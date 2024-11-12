| - | UC-01: Gerenciar Usuários do Sistema |
| - | ------------------------------------ |
| Função | Permitir que o usuário master gerencie as permissões e configure os acessos de outros operadores ao sistema de controle |
| Atores | Usuário Master, Controlador|
| Pré-condição | O usuário master está autenticado no sistema |
| Fluxo principal | 1. O usuário master acessa a interface de gerenciamento de usuários.<br>2. Cria, edita, ou remove usuários.<br>3. Define os níveis de autorização.
| Pós-condição | Usuários atualizados e com acesso adequado |

| - | UC-02: Registrar Log de Atividades |
| - | ------------------------------------ |
| Função | Registra toda ação de controle realizada pelo operador para fins de auditoria |
| Atores | Sistema, Controlador |
| Pré-condição | O controlador está autenticado e possui permissão de configuração |
| Fluxo principal | 1. O operador realiza uma ação (ex: intervenção no sistema, cadastro/alteração de usuário vip).<br>2. O sistema registra a ação em um log auditável com data e hora. |
| Pós-condição | Registro salvo no log de atividades |

| - | UC-03: Configurar Andares e Elevadores |
| - | ------------------------------------ |
| Função | Permite configurar quantos elevadores atendem os andares de acordo com a disposição da unidade |
| Atores | Sistema, Controlador |
| Pré-condição | O controlador está autenticado e possui permissão de configuração |
| Fluxo principal | 1. O operador acessa a interface de configuração.<br>2. Define quantos elevadores atenderão a cada faixa de andares. |
| Pós-condição | Configuração de atendimento de andares concluída |

| - | UC-04: Chamar Elevador |
| - | ------------------------------------ |
| Função | Permite usuários a solicitar um elevador |
| Atores | Sistema, Hóspede | 
| Pré-condição | - |
| Fluxo principal | 1. O hóspede pressiona o botão de chamada para o andar desejado.<br>2. O sistema seleciona um elevador disponível e o direciona ao andar solicitado. |
| Pós-condição | Elevador chamado e movendo-se para o andar requisitado |

| - | UC-05: Acessar Andares VIP |
| - | ------------------------------------ |
| Função | Controle de acesso ao andar VIP através de reconhecimento facial |
| Atores | Sistema, Hóspede VIP | 
| Pré-condição | O hóspede está no elevador com o reconhecimento facial habilitado |
| Fluxo principal | 1. O sistema ativa a câmera para reconhecimento facial.<br>2. Identifica o hóspede e concede acesso ao andar VIP. |
| Pós-condição | Acesso ao andar VIP permitido |


| - | UC-06: Exibir Status do Elevador |
| - | -------------------------------- |
| Função | O elevador mostra ao usuário o andar atual e os andares de destino |
| Atores | Sistema | 
| Pré-condição | - |
| Fluxo principal | 1. O sistema atualiza o display interno do elevador com o andar atual.<br>2. Exibe também o próximo andar de parada. |
| Pós-condição | Status atualizado no display interno do elevador |

| - | UC-07: Monitorar Sentido e Posição do Elevador |
| - | -------------------------------- |
| Função |  Exibe o sentido e o andar atual do elevador no display externo do elevador |
| Atores | Sistema | 
| Pré-condição | - |
| Fluxo principal | 1. O sistema atualiza o display externo com a direção (subindo ou descendo).<br>2. Atualiza também a posição atual. |
| Pós-condição | Informação exibida no display externo |

| - | UC-08: Procedimento de Incêndio |
| - | -------------------------------- |
| Função |  Em caso de incêndio, o sistema direciona todos os elevadores para o térreo |
| Atores | Sistema | 
| Pré-condição | - |
| Fluxo principal | 1. O sistema reconhece um alerta de incêndio gerado pelo hotel.<br>2. O sistema faz com que todos os elevadores desçam ao térreo e abram as portas. |
| Pós-condição | Elevadores no térreo com portas abertas |

| - | UC-09: Procedimento para Outras Emergências |
| - | -------------------------------- |
| Função |  Parar os elevadores no andar mais próximo, em caso de outras emergências |
| Atores | Sistema, Controlador | 
| Pré-condição | - |
| Fluxo principal | 1. O controlador aciona o alerta de emergência.<br>2. O sistema direciona os elevadores ao andar mais próximo e abre as portas.<br>3. Após todos passageiros saírem, as portas são fechadas e o elevador permanece parado. |
| Pós-condição | Elevador parado e com portas fechadas |

| - | UC-10: Controle de Carga do Elevador |
| - | -------------------------------- |
| Função | Monitora a carga e emite um aviso se a capacidade for excedida |
| Atores | Sistema | 
| Pré-condição | - |
| Fluxo principal | 1. O sistema monitora a carga do elevador.<br>2. A carga limite é excedida.<br>3. O sistema emite um aviso e para a operação. |
| Pós-condição | Elevador permanece parado até regularização da carga |

| - | UC-11: Exibir Data/Hora do Último Login |
| - | -------------------------------- |
| Função | Exibe o horário do último login de cada operador |
| Atores | Sistema, Controlador | 
| Pré-condição | - |
| Fluxo principal | 1. O controlador faz login no sistema.<br>2. O sistema exibe a data e hora do último login do usuário. |
| Pós-condição | Último login exibido |
