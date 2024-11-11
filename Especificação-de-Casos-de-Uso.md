| - | UC-01: Gerenciar Usuários do Sistema |
| - | ------------------------------------ |
| Função | Permitir que o usuário master gerencie as permissões e configure os acessos de outros operadores ao sistema de controle. |
| Atores | Usuário Master, Operador |
| Pré-condição | O usuário master está autenticado no sistema |
| Fluxo principal | 1. O usuário master acessa a interface de gerenciamento de usuários.<br>2. Cria, edita, ou remove usuários.<br>3. Define os níveis de autorização.
| Pós-condição | Usuários atualizados e com acesso adequado. |

| - | UC-02: Registrar Log de Atividades |
| - | ------------------------------------ |
| Função | Registra toda ação de controle realizada pelo operador para fins de auditoria. |
| Atores | Sistema, Controlador|
| Pré-condição | O usuário master autenticar o controlador. |
| Fluxo principal | 1. O operador realiza uma ação (ex: intervenção no sistema, cadastro/alteração de usuário vip).<br>2. O sistema registra a ação em um log auditável com data e hora. |
| Pós-condição | Registro salvo no log de atividades. |