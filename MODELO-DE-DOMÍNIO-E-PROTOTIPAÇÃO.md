# Modelo de Domínio #
[DES.SOFT.1-TG2.pdf](https://github.com/user-attachments/files/19303999/DES.SOFT.1-TG2.pdf) <br><br>

# Descrição Textual Complementar #
- Usuário: pesquisa/seleciona Vaga.<br>
- Usuário: acessa o Aplicativo.<br>
- Aplicativo: tem métodos para buscar vagas, calcular rota e guardar localização do carro.<br>
- Vaga: Vaga pertence a um Estacionamento (1 Estacionamento → N Vagas).<br>
- Usuário: pode estacionar em uma VagaDeRua também (variação de tipo de vaga).<br><br>

# Como a modelagem foi realizada #

- **Partes definidas com base nos casos de uso:**  
  As classes **Usuário**, **Vaga**, **Estacionamento** e **Aplicativo** foram identificadas diretamente a partir dos casos de uso descritos no projeto (UC01 a UC05). Essas entidades representam os principais elementos manipulados pelas funcionalidades do sistema, como localizar vagas, realizar reservas, obter rotas e avaliar estacionamentos.

- **Partes definidas com base em padrões de análise:**  
  Foram aplicados princípios de modelagem orientada a objetos para estruturar corretamente as responsabilidades:
  - A classe **Aplicativo** foi representada como um serviço com métodos associados ao comportamento do sistema (buscarVagas, calcularRota, guardarLocalizaçãoCarro).
  - A classe **Estacionamento** foi estruturada como entidade agregadora de várias vagas, conforme o padrão de composição.
  - Foi identificada a necessidade de representar **VagaDeRua** como uma especialização de Vaga, evidenciando um padrão de generalização/especialização.

- **Modificações realizadas durante a modelagem:**  
  Durante o processo, foi necessário adaptar o modelo incluindo o conceito de **VagaDeRua**, para representar situações em que a vaga está disponível em via pública, com possíveis restrições. Essa adição tornou o modelo mais aderente ao domínio real do problema.



# Prototipação
https://www.canva.com/design/DAGiA_vf7N0/6vpil9RmG7jDzLUmuobyIQ/edit