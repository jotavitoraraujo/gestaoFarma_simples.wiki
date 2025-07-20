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

## 🚧 Decisão em Andamento (O Foco da Fase 2)

Desenho do Sistema de Vendas: Estamos atualmente projetando as funcionalidades de "Registrar Venda". As decisões em debate incluem:

O desenho final das tabelas pedidos e itens_pedido.

O método exato de validação de lote no ponto de venda (PVPS), equilibrando segurança e agilidade.

O fluxo de trabalho para o login e logoff dos usuários a cada transação.