
# TG3 - Levantamento e Especificação de Requisitos  
**Sistema: Indicação de Estacionamento via Waze**  

---

## Requisitos Funcionais

Os requisitos funcionais descrevem o que o sistema deve fazer em termos de funcionalidades específicas. A partir dos casos de uso e da modelagem de domínio, foram levantados os seguintes requisitos:

1. **Busca e Localização de Estacionamento em Tempo Real**  
O sistema deve permitir que motoristas visualizem estacionamentos próximos disponíveis com base em sua localização atual.

2. **Filtragem de Estacionamentos**  
O sistema deve permitir que o usuário aplique filtros (preço, distância, segurança, horário de funcionamento) antes de exibir os resultados.

3. **Reserva de Vagas**  
O sistema deve possibilitar ao usuário reservar uma vaga disponível, informando data e hora de chegada.

4. **Geração de Rota até a Vaga Reservada**  
Após a reserva ou seleção da vaga, o sistema deve gerar automaticamente a melhor rota até o local.

5. **Avaliação de Estacionamentos**  
O sistema deve permitir que o motorista avalie o estacionamento após o uso, com nota e comentário.

6. **Visualização de Histórico de Vagas e Reservas**  
O sistema deve mostrar ao usuário seu histórico de reservas e avaliações.

---

## Requisitos Não Funcionais

Os requisitos não funcionais se referem à qualidade do sistema e às restrições técnicas que devem ser atendidas:

1. **Desempenho**  
O sistema deve localizar e exibir estacionamentos em até 1 segundo. Deve suportar uso simultâneo por múltiplos usuários sem lentidão.

2. **Confiabilidade**  
O sistema deve garantir uma taxa de disponibilidade mínima de 99,9% para que a busca por vagas seja contínua.

3. **Segurança**  
As transações devem ser protegidas por criptografia. Dados do usuário, localização e histórico devem ser confidenciais.

4. **Usabilidade**  
A interface deve ser intuitiva e amigável, acessível em dispositivos móveis (Android e iOS). A navegação deve ser fluida.

5. **Escalabilidade**  
A infraestrutura deve suportar expansão do número de usuários e integrações com novos estabelecimentos.

6. **Manutenibilidade**  
O sistema deve ser modular, permitindo fácil atualização e evolução de funcionalidades sem impacto em outras partes.

---

## Priorização dos Requisitos

### Essenciais
- Localização de estacionamento em tempo real  
- Filtragem de estacionamentos  
- Reserva de vagas  
- Geração de rota até a vaga  
- Segurança da informação e criptografia

### Importantes
- Avaliação de estacionamentos  
- Visualização de histórico  
- Interface responsiva e adaptada

### Desejáveis
- Integração com apps de pagamento  
- Suporte a diferentes tipos de estacionamento (públicos, privados, rua)  
- Suporte offline para rotas já geradas

---

## Regras de Negócio

As regras de negócio definem como o sistema opera sob restrições legais e operacionais.

1. **Tempo de Tolerância de Reserva**  
Após reservar uma vaga, o motorista deve chegar em até 10 minutos do horário agendado. Após esse prazo, a vaga será liberada.

2. **Limite de Reservas Simultâneas**  
Cada motorista pode ter, no máximo, 1 reserva ativa por vez.

3. **Política de Avaliação**  
O usuário só pode avaliar um estacionamento após utilizá-lo. Avaliações anônimas não são permitidas.

4. **Cancelamento de Reserva**  
O motorista pode cancelar a reserva até 5 minutos antes do horário previsto sem penalidade.

---

## Versões Futuras

- Integração com sistemas de estacionamento inteligentes para liberação automática da cancela  
- Parcerias com estabelecimentos comerciais para indicar vagas próximas de lojas conveniadas  
- Notificações baseadas em aprendizado de máquina para sugerir melhores horários e regiões
