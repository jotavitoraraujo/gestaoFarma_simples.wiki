## Arquitetura e Ferramentas:

* **Versionamento:** Utilizar Git e um repositório Público no GitHub. Adotar a prática de "Commits Atômicos".

* **Banco de Dados:** Utilizar SQLite e refatorar a arquitetura para um modelo relacional com tabelas produtos, lotes e usuarios para garantir a integridade dos dados.

* **Código:** Migrar a arquitetura do projeto de procedural para Programação Orientada a Objetos (POO). Organizar as classes em um módulo modelos com um arquivo para cada classe (produto.py, lote.py).

* **Modularização:** Extrair lógicas de negócio do main.py para módulos especializados como importador_nfe.py, users.py, validadores_input.py e relatorios.py.

--------------------------------------------------------------------------------------------------------------

## Lógica do Produto (Fase 1 e 2):

* **Automação Assistida:** O sistema deve interagir com o usuário para obter dados críticos que não vêm do XML, como preco_venda e data_validade.

* **Validação de Entrada Robusta:** Implementar loops while True com try/except para validar as entradas do usuário, tratando erros e formatos incorretos para preços e datas.

* **Segurança de PIN:** Armazenar o PIN do usuário como um hash SHA-256 e mascarar a entrada no terminal com a biblioteca externa pwinput.

* **Recuperação de Conta:** Adotar um sistema de recuperação de conta offline de duas camadas (códigos individuais para funcionários e uma Chave Mestra para o administrador) para a V1, evitando a complexidade e os riscos da LGPD de um sistema por e-mail/SMS.

--------------------------------------------------------------------------------------------------------------

## Decisões da Fase 2 (Sistema de Vendas)

* **Estrutura de Dados:** A funcionalidade de vendas será suportada por uma nova arquitetura de tabelas (pedidos e itens_pedido) para garantir um registro histórico preciso de cada transação.

* **Lógica de Negócio (PVPS):** A baixa de estoque seguirá rigorosamente a regra PVPS (Primeiro que Vence, Primeiro que Sai). O sistema sempre identificará e dará baixa no lote com a data de validade mais próxima.

* **Validação de Lote:** Para garantir a integridade dos dados, o sistema exigirá uma validação manual do lote no ponto de venda. A abordagem será a de "Validação por 4 Dígitos" (os 2 primeiros e os 2 últimos), forçando uma verificação ativa do produto pelo funcionário.

* **Gestão de Usuários:** O sistema terá contas individuais com login por PIN. Haverá um logoff ou nova autenticação após cada venda para garantir a rastreabilidade.

* **Auditoria de Estoque:** A correção de eventuais discrepâncias de estoque será tratada em um futuro "Módulo de Ajuste de Estoque", separado do fluxo de venda.

--------------------------------------------------------------------------------------------------------------

## Decisões da Fase 3 (Operação de Vendas)

* **Componente `Item`:** A lógica de um item de venda será encapsulada em uma classe `Item` dedicada. Esta classe conterá não apenas os dados (produto, lote, quantidade), mas também a lógica de negócio associada a ele, como os métodos `calcular_subtotal()` e `desconto()`.

* **Lógica de Desconto Dinâmico:** Será implementado um sistema de descontos escalonados, baseado na proximidade da data de validade do lote, para otimizar a gestão de estoque e prevenir perdas.

* **Regra de Negócio "Rede de Segurança":** Fica estabelecido que o preço de venda final de um item, após qualquer desconto, nunca poderá ser inferior ao seu `preco_custo`. O sistema deve garantir essa integridade financeira em todas as transações.

* **Auditoria de Desvio de Lote (PVPS):** Para garantir o controle da regra PVPS, o sistema irá ativamente registrar toda vez que um vendedor optar por um lote diferente do recomendado pelo sistema. Esta auditoria será armazenada em uma tabela dedicada (`alertas_lote`).

* **Análise de Conduta (`foi_negligencia`):** O registro de alerta diferenciará desvios por necessidade (ex: falta de estoque do lote correto) de desvios por escolha deliberada do operador, através de um indicador booleano. Isso permitirá uma análise gerencial mais aprofundada.

* **Estratégia de "Produto Avulso":** Para não interromper o fluxo de venda, produtos não encontrados no banco de dados serão vendidos através de um item genérico ("Produto Avulso"), com preço e descrição definidos no momento da venda. Estes registros servirão como uma lista de tarefas para cadastros futuros.