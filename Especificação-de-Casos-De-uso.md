
![image](https://user-images.githubusercontent.com/32944009/192165719-dd844c75-b136-4663-a4a6-92b8e80f56a1.png)


|Casos de uso Enviar Solicitação de Serviço |Visão Cliente |
| ------------- | ------------- |
| Nome  | Enviar Solicitação de Serviço  |
| Atores  | Cliente, Gestor e Funcionário  |
| Sumário  | Cliente envia solicitação ao gestor que encaminha ao funcionário e da uma resposta  |
| Complexidade  | Alta  |
| Pré-condições | Fornecimento do endereço do cliente, seleção de serviço e horário |
| Pós-condição | Pedido de serviço registrado e estado da aprovação do pedido de serviço pelo funcionário |
| Ponto de Inclusão | Inclui a resposta do pedido pelo funcionário |
| Ponto de Extensão | Estende para verificação da disponibilidade do funcionário |

## Fluxo Principal
|Ações do Cliente | Ações do Sistema |Ações do Gestor| Ações do Funcionário|
| ------------- | ------------- | ------------- | ------------- |
| 1- Cliente informa endereço ou faz Login<br>| 2- Verifica se há serviços disponíveis no endereço fornecido |
| 3- Cliente seleciona um serviço <br>4- Cliente escolhe agendar um serviço<br>| 5- Sistema fornece opções de horários  |
| 6- Cliente seleciona um horário | | 7- Gestor verifica disponibilidade com os funcionários <br> 8- Enviar solicitação de serviço para os funcionários| 9- Funcionário aceita solicitação de serviço|
|||10- Gestor confirma agendamento do cliente para o cliente|
||11- Sistema registra confirmação de serviço||

## Fluxos alternativos
### Passo 2 - Endereço fora da área de cobertura
|Ações do Cliente | Ações do Sistema |
| ------------- | ------------- |
||2- Sistema informa que área não é coberta pela empresa|

### Passo 6 - Cliente não encontra horário adequado para sua agenda
|Ações do Cliente | Ações do Sistema |
| ------------- | ------------- |
|6- Cliente não encontra horário adequado para sua agenda||

### Passo 9 - Nenhum funcionário aceita solicitação
|Ações do Cliente | Ações do Sistema |Ações do Gestor|
| ------------- | ------------- |------------- |
|||8- Gestor informa cliente que no horário e endereço indicados não há disponibilidade do serviço selecionado|

