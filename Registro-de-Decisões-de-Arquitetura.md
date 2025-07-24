## Arquitetura e Ferramentas:

Versionamento: Utilizar Git e um repositório Público no GitHub. Adotar a prática de "Commits Atômicos".

Banco de Dados: Utilizar SQLite e refatorar a arquitetura para um modelo relacional com tabelas produtos, lotes e usuarios para garantir a integridade dos dados.

Código: Migrar a arquitetura do projeto de procedural para Programação Orientada a Objetos (POO). Organizar as classes em um módulo modelos com um arquivo para cada classe (produto.py, lote.py).

Modularização: Extrair lógicas de negócio do main.py para módulos especializados como importador_nfe.py, users.py, validadores_input.py e relatorios.py.

--------------------------------------------------------------------------------------------------------------

## Lógica do Produto (Fase 1 e 2):

Automação Assistida: O sistema deve interagir com o usuário para obter dados críticos que não vêm do XML, como preco_venda e data_validade.

Validação de Entrada Robusta: Implementar loops while True com try/except para validar as entradas do usuário, tratando erros e formatos incorretos para preços e datas.

Segurança de PIN: Armazenar o PIN do usuário como um hash SHA-256 e mascarar a entrada no terminal com a biblioteca externa pwinput.

Recuperação de Conta: Adotar um sistema de recuperação de conta offline de duas camadas (códigos individuais para funcionários e uma Chave Mestra para o administrador) para a V1, evitando a complexidade e os riscos da LGPD de um sistema por e-mail/SMS.

--------------------------------------------------------------------------------------------------------------

## Decisões da Fase 2 (Sistema de Vendas)

Estrutura de Dados: A funcionalidade de vendas será suportada por uma nova arquitetura de tabelas (pedidos e itens_pedido) para garantir um registro histórico preciso de cada transação.

Lógica de Negócio (PVPS): A baixa de estoque seguirá rigorosamente a regra PVPS (Primeiro que Vence, Primeiro que Sai). O sistema sempre identificará e dará baixa no lote com a data de validade mais próxima.

Validação de Lote: Para garantir a integridade dos dados, o sistema exigirá uma validação manual do lote no ponto de venda. A abordagem será a de "Validação por 4 Dígitos" (os 2 primeiros e os 2 últimos), forçando uma verificação ativa do produto pelo funcionário.

Gestão de Usuários: O sistema terá contas individuais com login por PIN. Haverá um logoff ou nova autenticação após cada venda para garantir a rastreabilidade.

Auditoria de Estoque: A correção de eventuais discrepâncias de estoque será tratada em um futuro "Módulo de Ajuste de Estoque", separado do fluxo de venda.