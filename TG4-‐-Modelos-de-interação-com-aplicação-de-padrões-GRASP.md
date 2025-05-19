# DIAGRAMA DE SEQUENCIA

![tg4 drawio](https://github.com/user-attachments/assets/2153ffba-eb4b-4419-a5f2-d20625b84737)

---

<br>

# GRASP

---

## 1. Controller

**Classe:** `ControladorDeEstacionamento`  
**Responsabilidade:** Coordenar a interação entre a interface de usuário (UI), o componente `BuscadorDeVagas`, e o `DAOEstacionamento`.

**Justificativa:**  
O padrão Controller foi aplicado ao `ControladorDeEstacionamento` para centralizar a lógica de coordenação do sistema. Ele atua como ponto de entrada para as requisições do usuário, controlando o fluxo entre UI e as regras de negócio (busca, reserva e rotas). Isso permite uma separação clara entre apresentação e lógica de negócio, facilitando manutenção e testes.

---

## 2. Especialista na Informação

**Classes:** `BuscadorDeVagas`, `GerenciadorDeReserva`, `DAOEstacionamento`  
**Responsabilidade:**  
- `BuscadorDeVagas`: responsável por aplicar filtros e critérios de localização.  
- `GerenciadorDeReserva`: conhece regras de reserva, cancelamento e tempo limite.  
- `DAOEstacionamento`: gerencia comunicação com o banco de dados e APIs externas.

**Justificativa:**  
Cada classe é especialista em seu próprio domínio de dados e operações. Isso garante encapsulamento e coesão, permitindo que cada objeto execute suas responsabilidades de forma autônoma e eficaz, sem depender de outras classes para conhecer os dados que já possui.

---

## 3. Criador

**Classe Criadora:** `ControladorDeEstacionamento`  
**Classe Criada:** `BuscadorDeVagas`, `GerenciadorDeReserva`, `DAOEstacionamento`

**Justificativa:**  
De acordo com o padrão Criador, o `ControladorDeEstacionamento` é o responsável por instanciar as classes que ele utiliza diretamente. Como ele coordena as ações principais e utiliza fortemente essas classes, torna-se o local natural para criar suas instâncias. Isso facilita o controle de dependências e mantém o acoplamento sob controle.

---

## 4. Alta Coesão

**Componentes Coesos:**  
- `ControladorDeEstacionamento`: orquestra as ações do sistema.  
- `BuscadorDeVagas`: cuida apenas da lógica de localização e filtros.  
- `GerenciadorDeReserva`: trata apenas da lógica de reservas e cancelamentos.  
- `DAOEstacionamento`: lida exclusivamente com dados persistentes e APIs externas.

**Justificativa:**  
Cada classe é responsável por um conjunto bem definido de tarefas, o que aumenta a legibilidade, facilita testes unitários e torna o sistema mais robusto a mudanças. Essa divisão clara de responsabilidades torna o código mais limpo e sustentável a longo prazo.

---

## 5. Baixo Acoplamento

**Exemplos:**  
- A UI interage somente com o `ControladorDeEstacionamento`.  
- O `Controlador` apenas chama métodos de outras classes sem conhecer sua implementação.  
- O `DAOEstacionamento` encapsula o acesso à `ApiWaze`, sem expor detalhes ao restante do sistema.

**Justificativa:**  
O sistema foi projetado para minimizar dependências entre componentes. Isso facilita alterações futuras, como substituir a API externa ou modificar a lógica de reserva, sem que o restante do sistema seja impactado. O baixo acoplamento aumenta a flexibilidade e a testabilidade do sistema.


---