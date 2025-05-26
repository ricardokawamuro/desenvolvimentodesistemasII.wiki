# Diagrama de Componentes 
![image](https://github.com/user-attachments/assets/e89e21cd-4371-4964-a56f-5856c426e476) <br>

# Motivos das Conexões entre os Componentes

## Frontend → API Backend
O **Frontend** (interface do usuário) se conecta com a **API Backend** para realizar todas as operações do sistema, como:
- Buscar vagas.
- Reservar vagas.
- Visualizar avaliações.
- Obter rotas até o estacionamento.
Essa comunicação permite que o usuário interaja com todas as funcionalidades através de uma interface amigável.

## API Backend → Banco de Dados de Usuários
O backend acessa o **Banco de Dados de Usuários** para:
- Gerenciar cadastro, login e informações pessoais.
- Verificar permissões de acesso e autenticação.
- Controlar dados como localização atual, e histórico do usuário.

##  API Backend → Banco de Dados de Estacionamentos e Vagas
É responsável por:
- Consultar vagas disponíveis.
- Atualizar status de vagas (livre, ocupada, reservada).
- Gerenciar dados dos estacionamentos (endereço, preço, horário de funcionamento, quantidade de vagas, etc.).

##  API Backend → Banco de Dados de Avaliações e Histórico
Essa conexão permite:
- Registrar avaliações feitas pelos usuários.
- Consultar feedbacks de outros usuários.
- Manter o histórico de reservas e ocupações.

##  API Backend → Serviço de Autenticação e Autorização
Responsável por:
- Validar login e senha dos usuários.
- Gerenciar permissões e autenticações.
- Garantir acesso seguro às funcionalidades do sistema.

##  API Backend → Módulo de Busca de Vagas
O backend utiliza esse módulo para:
- Processar pesquisas de vagas baseadas em localização, preço e horário.
- Avaliar a proximidade e critérios definidos pelo usuário.
- Integrar informações do Waze para oferecer rotas otimizadas.

##  API Backend → Módulo de Reserva de Vagas
Permite que o backend:
- Controle o processo de reserva de uma vaga.
- Atualize o status de ocupação imediatamente no sistema.
- Gerencie cancelamentos, liberações e conflitos de reservas.

## API Backend → Módulo de Avaliação e Feedback
Esse módulo possibilita que:
- Usuários publiquem avaliações e comentários sobre estacionamentos.
- Consultem a reputação dos estacionamentos antes de escolher uma vaga.

## API Backend → Integração com API Waze/Google Maps
Permite que o sistema:
- Obtenha rotas em tempo real até a vaga escolhida.
- Calcule o tempo estimado de deslocamento, considerando trânsito.
- Exiba no frontend informações de distância, tempo e melhor rota.

##  Módulo de Autenticação → Banco de Dados de Usuários
É responsável por:
- Verificar credenciais de login.
- Validar tokens de sessão.
- Proteger os dados dos usuários contra acessos não autorizados.

## Módulo de Busca de Vagas → Banco de Dados de Estacionamentos e Vagas
Utiliza essa conexão para:
- Consultar a base de dados de vagas disponíveis.
- Filtrar vagas por critérios como distância, preço, horário e disponibilidade.

## Módulo de Reserva → Banco de Dados de Estacionamentos e Vagas
Realiza:
- Atualização do status das vagas (reservada, livre, ocupada).
- Controle de disponibilidade em tempo real.

## Módulo de Avaliação → Banco de Dados de Avaliações e Histórico
Permite:
- Registrar novas avaliações.
- Consultar avaliações e comentários anteriores feitos por outros usuários.
- Armazenar histórico de feedbacks.

## Módulo de Busca de Vagas → API Waze/Google Maps
Conexão responsável por:
- Obter dados de localização, tempo de deslocamento e rotas.
- Considerar condições de trânsito em tempo real.
- Oferecer ao usuário uma melhor experiência na escolha da vaga, considerando o caminho mais eficiente.
