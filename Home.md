Welcome to the desenvolvimentodesistemasII wiki!

TG1 - Cenário de negócio, concepção do sistema e modelo de caso de uso

Projeto - Sistema de indicação de estacionamento via Waze

Cenário de negócio/ Concepção

1. O problema 
Atualmente, motoristas enfrentam dificuldades para encontrar vagas de estacionamento em tempo real, principalmente em grandes centros urbanos. O processo de busca pode ser demorado, causando atrasos, estresse e aumento no consumo de combustível. Muitos estacionamentos particulares possuem espaços vagos, mas os motoristas não têm visibilidade sobre essas opções.

2. Justificativa
A criação de um sistema integrado ao Waze para indicar vagas de estacionamento disponíveis pode reduzir o tempo gasto na busca por vagas, melhorar a mobilidade urbana e otimizar o uso de espaços de estacionamento. O sistema beneficiará tanto motoristas quanto estabelecimentos que oferecem vagas.

3. Descrição do produto de software
O sistema será um módulo que se integra ao Waze e permite aos usuários:
- Visualizar estacionamentos e vagas disponíveis em tempo real.
- Reservar vagas em estacionamentos parceiros.
- Filtrar opções com base na proximidade, preço e segurança.
- Receber direções automáticas até a vaga escolhida.

4. Clientes, usuários e demais envolvidos
- Clientes: Motoristas que precisam encontrar vagas rapidamente.
- Usuários: Motoristas e proprietários de estacionamentos.
- Stakeholders:
  - Empresas de estacionamento.
  - Parceiros tecnológicos (como Waze e Google Maps).
  - Autoridades municipais interessadas na mobilidade urbana.

5. Critérios de qualidade do produto
- Usabilidade: Interface intuitiva para facilitar o uso durante a direção.
- Performance: Atualização em tempo real da disponibilidade de vagas.
- Segurança: Proteção de dados do usuário e segurança das transações.
- Confiabilidade: Informar com precisão a disponibilidade das vagas.


Modelo de Caso de Uso

Identificador: UC01

Nome: Localizar Estacionamento Próximo

Atores
- Principal: Motorista
- Outros: Sistema Waze

Sumário
Quando um motorista deseja encontrar uma vaga de estacionamento, ele acessa o sistema via Waze. O sistema deve processar a busca e exibir opções de estacionamentos próximos, incluindo informações sobre preço, segurança e disponibilidade.

Pré-condição
- O motorista deve estar autenticado no sistema.
- O GPS do dispositivo deve estar ativado.

Pós-condição
- O sistema exibe uma lista de estacionamentos disponíveis.
- O motorista pode selecionar um estacionamento e obter direção até ele.
- Se o motorista fizer uma reserva, o estacionamento receberá a notificação.

Fluxo Principal

Ações do Ator | Ações do Sistema
--- | ---
1. Motorista acessa o aplicativo e solicita uma busca de estacionamento. | 2. O sistema identifica a localização via GPS.
3. O sistema exibe uma lista de estacionamentos próximos com detalhes. | 4. Motorista seleciona um estacionamento.
5. O sistema exibe informações detalhadas sobre o estacionamento. | 6. Motorista pode reservar a vaga ou obter direção.
7. Se selecionado, o sistema fornece a rota até o estacionamento. | 8. Caso encerrado.

Fluxo Alternativo

5a. GPS não está ativado: O sistema solicita que o motorista insira manualmente um endereço.

Fluxo de Exceção

4a. Nenhum estacionamento encontrado: O sistema informa que não há estacionamentos disponíveis na área e sugere locais alternativos.

Diagrama UML de Casos de Uso




