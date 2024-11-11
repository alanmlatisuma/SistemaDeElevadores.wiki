| - | UC-01: Gerenciar Usuários do Sistema |
| - | ------------------------------------ |
| Função | Permitir que o usuário master gerencie as permissões e configure os acessos de outros operadores ao sistema de controle |
| Atores | Usuário Master, Operador |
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

5 Acessar Andares VIP

Descrição: Controle de acesso ao andar VIP através de reconhecimento facial.
Atores: Hóspede VIP, Sistema.
Pré-condição: O hóspede está no elevador com o reconhecimento facial habilitado.
Fluxo principal:
O sistema ativa a câmera para reconhecimento facial.
Identifica o hóspede e concede acesso ao andar VIP.
Pós-condição: Acesso ao andar VIP permitido.

6 Exibir Status do Elevador

Descrição: O elevador mostra ao usuário o andar atual e os andares de destino.
Atores: Sistema.
Fluxo principal:
O sistema atualiza o display interno do elevador com o andar atual.
Exibe também o próximo andar de parada.
Pós-condição: Status atualizado no display interno do elevador.

7 Monitorar Sentido e Posição do Elevador

Descrição: Exibe o sentido e o andar atual do elevador no display externo.
Atores: Sistema.
Fluxo principal:
O sistema atualiza o display externo com a direção (subindo ou descendo) e a posição atual.
Pós-condição: Informação exibida no display externo.

8 Procedimento de Incêndio

Descrição: Em caso de incêndio, o sistema direciona todos os elevadores para o térreo.
Atores: Sistema, Operador.
Fluxo principal:
O operador aciona o alerta de incêndio.
O sistema faz com que todos os elevadores desçam ao térreo e abram as portas.
Pós-condição: Elevadores no térreo com portas abertas.

9 Procedimento para Outras Emergências

Descrição: Em outras emergências, os elevadores param no andar mais próximo.
Atores: Sistema, Operador.
Fluxo principal:
O operador aciona o alerta de emergência.
O sistema direciona os elevadores ao andar mais próximo e abre as portas.
Pós-condição: Elevador parado e com portas abertas.

10 Controle de Carga do Elevador

Descrição: Monitora a carga e emite um aviso se a capacidade for excedida.
Atores: Sistema.
Fluxo principal:
O sistema monitora a carga do elevador.
Se a carga for excedida, o sistema emite um aviso e para a operação.
Pós-condição: Elevador permanece parado até regularização da carga.

11 Exibir Data/Hora do Último Login

Descrição: Exibe o horário do último login de cada operador.
Atores: Operador, Sistema.
Fluxo principal:
O operador faz login no sistema.
O sistema exibe a data e hora do último login do usuário.
Pós-condição: Último login exibido.