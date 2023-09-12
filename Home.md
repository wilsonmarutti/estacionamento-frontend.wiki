# Objetivo do Projeto

Principal objeto é automatizar os processos de estacionamento, no nosso caso o preenchimento do canhoto e transforma-lo em ticket com vaga já selecionada pelo sistema, além disso, capturar informações como cor e placa do veículo que deseja entrar no estacionamento. 
Fazendo tudo isso utilizando as ferramentas como **Angular 16** para o _Frontend _ e **C#** para _Backend_, com Python vamos fazer a captura das informações dos veículos através da câmera. 

# Projeto.
* Quem é o cliente?
   * Cliente são proprietários de pequenos estacionamentos rotativos.
* Quais os problemas ou oportunidades temos para resolver?
   * Oportunidade de automatizar entrada e saída dos veículos mantendo o controle por cor e placa dos veículos juntamente com o tempo de permanência no local.
* Qual o benefício claro que o cliente pode ter?
   * Agilidade e consistência nas informações do seu estabelecimento.
* Qual a necessidade e desejo do cliente?
   * Automatizar as tarefas diárias para como o preenchimento de canhoto do estacionamento, calcular valores para cobranças de seus clientes.
* Como será a experiência do cliente neste novo serviço ?
   * Será uma experiência simples, onde todas as informações referentes as vagas para o cliente final e a gestão para o proprietário serão apresentadas de forma simples e clara.

# Metodologia 
Utilizando board modelo Kanban com scrum trabalhando com sprints com prazos definidos entre duas a três semanas conforme demandas do a serem trabalhadas.
![image](https://github.com/wilsonmarutti/estacionamento-frontend/assets/45435418/5303f238-5599-40ab-9516-5da36c9af581)

# Caso de Uso
![Diagrama de caso de uso estacionamento drawio (3)](https://github.com/wilsonmarutti/estacionamento-frontend/assets/45435418/ad440b80-66c2-4baf-bb10-7f63d9cb97ef)

# Requisitos
## Requisitos funcionais 
* Registro de Entrada:
   *  O sistema deve permitir que os clientes solicitem a entrada no estacionamento.
   *  O sistema deve registrar a hora e a data da entrada.
* Atribuição de Vaga:
   * O sistema deve verificar a disponibilidade de vagas.
   * O sistema deve atribuir uma vaga disponível ao cliente.
   * O número da vaga deve ser exibido ao cliente.
* Cálculo de Tarifa:
   * O sistema deve calcular a tarifa com base na data e hora de entrada.
   * As tarifas devem ser diferenciadas para dias de semana e fins de semana.
* Pagamento:
   * O sistema deve permitir que os clientes efetuem o pagamento das tarifas.
   * O sistema deve gerar um código QRcode que inclui informações da placa e horário de entrada.
* Registro de Saída:
   * O sistema deve permitir que os clientes notifiquem a saída.
   * O sistema deve registrar a hora e a data de saída.
   * O sistema deve liberar a vaga ocupada.
* Monitoramento de Vagas:
   * O sistema deve fornecer ao administrador informações em tempo real sobre a quantidade de carros estacionados.
* Configuração de Tarifas:
   * O administrador deve ter a capacidade de configurar as tarifas para dias da semana e fins de semana.

## Requisitos não funcionais 
* Segurança de Dados:
   * O sistema deve garantir a segurança e a privacidade dos dados dos clientes, incluindo informações da placa do veículo.
* Desempenho:
   * O sistema deve ser capaz de lidar com um grande número de solicitações de entrada e saída de veículos.
   * As consultas ao banco de dados devem ser eficientes e rápidas.
* Disponibilidade:
   * O sistema deve estar disponível 24 horas por dia, 7 dias por semana.
Integração de Pagamento:
   * O sistema deve integrar-se a sistemas de pagamento para processar transações financeiras com segurança.
* Usabilidade:
   * A interface do sistema deve ser amigável e intuitiva para clientes e administradores.
   * O sistema deve ser de fácil acesso e utilização.
* Implantação na Nuvem:
   * O sistema deve ser implantado em um ambiente de nuvem para garantir escalabilidade e acessibilidade.
* Códigos QRcode:
   * O sistema deve gerar códigos QRcode para facilitar o pagamento e a validação da saída dos veículos.

# Diagrama de classe 
![image](https://github.com/wilsonmarutti/estacionamento-frontend/assets/45435418/eed0404d-8bf2-4dc3-8afb-cf5b939530ad)

# Pacotes do Feature Driven Development (FDD)

* Como você organizou os requisitos do projeto?
   * Foi organizado de forma a seguir um passo a passo logico, onde cada tarefa teria uma continuidade e avanço no projeto. Fazendo com que cada feature se iniciasse e concluísse em um único círculo. 

* Quais foram os requisitos em cada um dos pacotes que você organizou no Jira 
   * Foi organizado da forma em que cada pacote entregue o valor ao cliente. No caso cada pacote é completo e independente


# Tecnologias aplicadas
* Linguagens 
   * C#
   * Angular 16
   * Python

* Ferramentas 
   * Jira
   * GitHub
   * Vercel
   * AWS

* Banco de dados
   * MySql

