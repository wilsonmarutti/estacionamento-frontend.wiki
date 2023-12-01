# Objetivo do Projeto
O objetivo principal do projeto é aprimorar e automatizar integralmente o processo de estacionamento. Isso inclui a automatização do preenchimento dos canhotos de estacionamento, substituindo-os por tickets eletrônicos. Esses tickets não só registrarão a entrada do veículo, mas também selecionarão automaticamente uma vaga, otimizando o uso do espaço disponível. Além disso, o sistema capturará automaticamente informações cruciais do veículo, como a placa, no momento em que ele desejar entrar no estacionamento. Isso visa melhorar a eficiência, a segurança e a experiência do usuário no estacionamento.

# Projeto.
* Identificação do Cliente
   * Nossos clientes são proprietários de pequenos estacionamentos rotativos, buscando soluções inovadoras para otimizar seus negócios.
* Problemas e Oportunidades
   * A principal oportunidade reside na automatização da entrada e saída de veículos, garantindo um controle eficiente baseado em características como cor e placa, além de monitorar o tempo de permanência de cada veículo. Isso abre caminho para melhor gestão e utilização do espaço.

* Benefícios para o Cliente
   * O cliente se beneficiará de uma maior agilidade e precisão nas informações relativas à gestão do estacionamento. Isso inclui detalhes sobre ocupação, tempo de permanência dos veículos e cobranças.

* Necessidades e Desejos do Cliente
   * Os proprietários desejam automatizar as tarefas cotidianas, como o preenchimento de canhotos e o cálculo de tarifas para cobrança dos clientes. A simplificação desses processos é uma necessidade fundamental para eles.
* Experiência do Cliente com o Novo Serviço
   * O serviço proporcionará uma experiência simplificada e intuitiva. Todas as informações necessárias, tanto para o cliente final quanto para o gestor do estacionamento, serão apresentadas de forma clara e acessível. Isso inclui a disponibilidade de vagas, informações de estacionamento e gerenciamento simplificado para o proprietário, garantindo uma experiência sem complicações e eficiente para ambas as partes.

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

# Coberturas de teste e Sonar
* fizemos testes unitários no projeto para garantir a usabilidade e integridade do que foi feito desenvolvido, 
![image](https://github.com/wilsonmarutti/estacionamento-frontend/assets/45435418/0dae4e9e-c38a-4860-b8db-aef389a08217)
* Métricas do sonar 
  * Métricas frontend
![image](https://github.com/wilsonmarutti/estacionamento-frontend/assets/45435418/2e77e981-c624-4567-94b5-c13edb7d21fa)
  * Métricas Backend
![image](https://github.com/wilsonmarutti/estacionamento-frontend/assets/45435418/b92777f1-b02a-4eba-a528-4ac0368da5b6)
     * Considerações sobre métricas falhando: Identificamos que as falhas atuais estão associadas à abordagem implementada no CORS. Apesar disso, é importante destacar que esta foi a única solução que alcançou uma eficácia de 100% em nossos testes operacionais. Estamos comprometidos em revisar continuamente nossas práticas para otimizar a performance e a segurança do sistema.

# Diagrama de classe 
![image](https://github.com/wilsonmarutti/estacionamento-frontend/assets/45435418/eed0404d-8bf2-4dc3-8afb-cf5b939530ad)

# Pacotes do Feature Driven Development (FDD)

* Como você organizou os requisitos do projeto?
   * Foi organizado de forma a seguir um passo a passo logico, onde cada tarefa teria uma continuidade e avanço no projeto. Fazendo com que cada feature se iniciasse e concluísse em um único círculo. 

* Quais foram os requisitos em cada um dos pacotes que você organizou no Jira 
   * Foi organizado da forma em que cada pacote entregue o valor ao cliente. No caso cada pacote é completo e independente


# Tecnologias aplicadas
* Linguagens 
   * Node.Js
   * Angular 16

* Ferramentas 
   * Jira
   * GitHub
   * Vercel
   * Azure

* Banco de dados
   * MongoDb

