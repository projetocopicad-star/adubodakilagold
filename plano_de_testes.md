## Plano de Testes do Sistema PDV

Este documento detalha o plano de testes para o sistema de Ponto de Venda (PDV), cobrindo todas as funcionalidades e integrações implementadas. O objetivo é garantir a estabilidade, segurança e correto funcionamento do sistema antes da implantação final.

### 1. Testes de Backend (APIs)

#### 1.1. Autenticação de Usuário

| Cenário de Teste | Descrição | Resultado Esperado | Status | Observações |
|---|---|---|---|---|
| **Registro de Usuário** | Registrar um novo usuário com dados válidos. | Usuário criado com sucesso, token JWT retornado. | Pendente | |
| | Registrar usuário com email/username já existente. | Erro de validação, mensagem de usuário/email já em uso. | Pendente | |
| | Registrar usuário com senha fraca (menos de 6 caracteres). | Erro de validação, mensagem de senha fraca. | Pendente | |
| **Login de Usuário** | Fazer login com credenciais válidas. | Login bem-sucedido, token JWT e dados do usuário retornados. | Pendente | |
| | Fazer login com credenciais inválidas. | Erro de autenticação, mensagem de credenciais inválidas. | Pendente | |
| **Verificação de Token** | Verificar um token JWT válido. | Token válido, dados do usuário retornados. | Pendente | |
| | Verificar um token JWT expirado ou inválido. | Erro de autenticação, mensagem de token expirado/inválido. | Pendente | |
| **Atualização de Perfil** | Atualizar informações de perfil de um usuário logado. | Perfil atualizado com sucesso. | Pendente | |
| | Tentar atualizar perfil sem token ou com token inválido. | Erro de autenticação. | Pendente | |

#### 1.2. Gestão de Produtos

| Cenário de Teste | Descrição | Resultado Esperado | Status | Observações |
|---|---|---|---|---|
| **Listar Produtos** | Obter lista de todos os produtos. | Retorna lista de produtos. | Pendente | |
| | Obter lista de produtos por categoria. | Retorna produtos da categoria especificada. | Pendente | |
| | Obter lista de produtos com termo de busca. | Retorna produtos que correspondem ao termo de busca. | Pendente | |
| **Obter Detalhes do Produto** | Obter detalhes de um produto existente. | Retorna detalhes do produto. | Pendente | |
| | Tentar obter detalhes de um produto inexistente. | Erro 404 (Não encontrado). | Pendente | |
| **Criar Produto (Admin)** | Criar um novo produto como administrador. | Produto criado com sucesso. | Pendente | |
| | Tentar criar produto sem ser administrador. | Erro 403 (Acesso negado). | Pendente | |
| **Atualizar Produto (Admin)** | Atualizar um produto existente como administrador. | Produto atualizado com sucesso. | Pendente | |
| | Tentar atualizar produto sem ser administrador. | Erro 403 (Acesso negado). | Pendente | |
| **Deletar Produto (Admin)** | Deletar um produto existente como administrador. | Produto deletado com sucesso. | Pendente | |
| | Tentar deletar produto sem ser administrador. | Erro 403 (Acesso negado). | Pendente | |
| **Listar Categorias** | Obter lista de categorias de produtos. | Retorna lista de categorias com contagem de produtos. | Pendente | |

#### 1.3. Gestão de Carrinho

| Cenário de Teste | Descrição | Resultado Esperado | Status | Observações |
|---|---|---|---|---|
| **Obter Carrinho** | Obter itens do carrinho de um usuário logado. | Retorna itens do carrinho e total. | Pendente | |
| | Obter carrinho de usuário não logado. | Erro de autenticação. | Pendente | |
| **Adicionar ao Carrinho** | Adicionar um produto ao carrinho. | Produto adicionado, mensagem de sucesso. | Pendente | |
| | Adicionar produto já existente no carrinho. | Quantidade do item atualizada. | Pendente | |
| | Adicionar produto indisponível ou sem estoque. | Erro de validação. | Pendente | |
| **Atualizar Item do Carrinho** | Atualizar quantidade de um item no carrinho. | Quantidade atualizada. | Pendente | |
| | Atualizar quantidade para zero (remover item). | Item removido do carrinho. | Pendente | |
| **Remover do Carrinho** | Remover um item específico do carrinho. | Item removido. | Pendente | |
| **Limpar Carrinho** | Limpar todos os itens do carrinho. | Carrinho vazio. | Pendente | |

#### 1.4. Gestão de Pedidos e Pagamentos

| Cenário de Teste | Descrição | Resultado Esperado | Status | Observações |
|---|---|---|---|---|
| **Obter Métodos de Pagamento** | Listar métodos de pagamento disponíveis. | Retorna lista de métodos (Cartão, PIX, Boleto). | Pendente | |
| **Calcular Parcelas** | Calcular opções de parcelamento para um valor. | Retorna lista de parcelas com valores. | Pendente | |
| **Criar Pagamento (Stripe)** | Criar um Payment Intent com Stripe. | Retorna `client_secret` e `pedido_id`. | Pendente | |
| **Criar Pagamento (PIX)** | Criar um pagamento PIX simulado. | Retorna `pix_code` e `qr_code_url`. | Pendente | |
| **Confirmar Pagamento** | Confirmar pagamento após processamento (simulado). | Status do pedido atualizado para 'pago', carrinho limpo. | Pendente | |
| **Webhook Stripe** | Simular webhook do Stripe para `payment_intent.succeeded`. | Pedido atualizado para 'pago'. | Pendente | |
| | Simular webhook do Stripe para `payment_intent.payment_failed`. | Pedido atualizado para 'falha_pagamento'. | Pendente | |
| **Listar Pedidos (Usuário)** | Listar pedidos de um usuário logado. | Retorna lista de pedidos do usuário. | Pendente | |
| **Obter Detalhes do Pedido (Usuário)** | Obter detalhes de um pedido específico do usuário. | Retorna detalhes do pedido. | Pendente | |
| **Cancelar Pedido (Usuário)** | Cancelar um pedido pendente. | Pedido cancelado. | Pendente | |
| | Tentar cancelar pedido já pago/enviado. | Erro de validação. | Pendente | |
| **Listar Todos os Pedidos (Admin)** | Listar todos os pedidos como administrador. | Retorna lista completa de pedidos. | Pendente | |
| **Atualizar Status do Pedido (Admin)** | Atualizar status de um pedido como administrador. | Status do pedido atualizado. | Pendente | |

#### 1.5. Integração Fiscal (NF-e/NFC-e)

| Cenário de Teste | Descrição | Resultado Esperado | Status | Observações |
|---|---|---|---|---|
| **Emitir NF-e (Admin)** | Emitir NF-e para um pedido pago como administrador. | NF-e emitida, status 'processando'. | Pendente | |
| | Tentar emitir NF-e para pedido não pago. | Erro de validação. | Pendente | |
| **Emitir NFC-e (Admin)** | Emitir NFC-e para um pedido pago como administrador. | NFC-e emitida, status 'processando'. | Pendente | |
| **Consultar NF-e (Admin)** | Consultar status de uma NF-e emitida. | Retorna status da NF-e. | Pendente | |
| **Cancelar NF-e (Admin)** | Cancelar uma NF-e com justificativa. | NF-e cancelada, status atualizado. | Pendente | |
| **Obter PDF NF-e (Usuário/Admin)** | Obter PDF de uma NF-e. | Retorna arquivo PDF. | Pendente | |
| | Tentar obter PDF de NF-e de outro usuário sem ser admin. | Erro de acesso negado. | Pendente | |
| **Obter Status NF-e (Usuário/Admin)** | Obter status de NF-e/NFC-e de um pedido. | Retorna status. | Pendente | |
| **Listar NF-e (Admin)** | Listar todas as NF-e emitidas. | Retorna lista de NF-e. | Pendente | |
| **Atualizar Status NF-e Automático (Admin)** | Executar atualização automática de status de NF-e. | Status das NF-e processadas atualizados. | Pendente | |
| **Prévia NF-e (Admin)** | Gerar prévia dos dados da NF-e. | Retorna JSON com dados da NF-e. | Pendente | |
| **Obter Configurações NF-e (Admin)** | Obter configurações da integração NF-e. | Retorna configurações. | Pendente | |

### 2. Testes de Frontend (Interface do Usuário)

#### 2.1. Navegação e Layout

| Cenário de Teste | Descrição | Resultado Esperado | Status | Observações |
|---|---|---|---|---|
| **Navegação Principal** | Testar todos os links do cabeçalho (Home, Carrinho, Login/Usuário, Admin). | Todas as páginas carregam corretamente. | Pendente | |
| **Responsividade** | Verificar layout em diferentes tamanhos de tela (desktop, tablet, mobile). | Layout adaptativo e funcional. | Pendente | |

#### 2.2. Catálogo de Produtos

| Cenário de Teste | Descrição | Resultado Esperado | Status | Observações |
|---|---|---|---|---|
| **Listagem de Produtos** | Visualizar a lista de produtos na página inicial. | Produtos exibidos com imagem, nome, preço, categoria. | Pendente | |
| **Busca de Produtos** | Usar a barra de busca para filtrar produtos. | Produtos filtrados corretamente. | Pendente | |
| **Filtro por Categoria** | Selecionar uma categoria para filtrar produtos. | Produtos da categoria selecionada exibidos. | Pendente | |
| **Página de Detalhes do Produto** | Clicar em um produto e visualizar sua página de detalhes. | Detalhes completos do produto exibidos (descrição, peso, estoque, avaliação). | Pendente | |

#### 2.3. Carrinho de Compras

| Cenário de Teste | Descrição | Resultado Esperado | Status | Observações |
|---|---|---|---|---|
| **Adicionar ao Carrinho** | Adicionar produto da lista ou detalhes ao carrinho. | Contagem do carrinho atualizada, produto aparece no carrinho. | Pendente | |
| **Atualizar Quantidade** | Aumentar/diminuir quantidade de item no carrinho. | Quantidade e subtotal atualizados. | Pendente | |
| **Remover do Carrinho** | Remover item do carrinho. | Item removido, total atualizado. | Pendente | |
| **Carrinho Vazio** | Visualizar carrinho quando vazio. | Mensagem de carrinho vazio e opção de continuar comprando. | Pendente | |

#### 2.4. Autenticação e Perfil

| Cenário de Teste | Descrição | Resultado Esperado | Status | Observações |
|---|---|---|---|---|
| **Registro** | Registrar um novo usuário via formulário. | Usuário registrado e logado automaticamente. | Pendente | |
| **Login** | Fazer login com usuário existente. | Usuário logado, nome de usuário exibido no cabeçalho. | Pendente | |
| **Logout** | Fazer logout. | Usuário deslogado, opção de login exibida. | Pendente | |

#### 2.5. Checkout

| Cenário de Teste | Descrição | Resultado Esperado | Status | Observações |
|---|---|---|---|---|
| **Acesso ao Checkout** | Acessar a página de checkout com itens no carrinho. | Página de checkout carregada com itens e total. | Pendente | |
| **Endereço de Entrega** | Preencher/editar endereço de entrega. | Endereço salvo e exibido. | Pendente | |
| **Seleção de Método de Pagamento** | Selecionar diferentes métodos de pagamento (Cartão, PIX, Boleto). | Opções de parcelamento (se cartão) ou informações PIX/Boleto exibidas. | Pendente | |
| **Finalizar Compra (Stripe)** | Finalizar compra com cartão (simulado). | Redirecionamento para página de confirmação de pedido. | Pendente | |
| **Finalizar Compra (PIX)** | Finalizar compra com PIX (simulado). | Exibição do código PIX e QR Code. | Pendente | |

#### 2.6. Painel Administrativo

| Cenário de Teste | Descrição | Resultado Esperado | Status | Observações |
|---|---|---|---|---|
| **Acesso Admin** | Acessar painel como usuário administrador. | Painel carregado com todas as abas. | Pendente | |
| | Tentar acessar painel sem ser administrador. | Redirecionamento para Home ou acesso negado. | Pendente | |
| **Gestão de Produtos** | Adicionar, editar e deletar produtos. | Operações CRUD bem-sucedidas, lista atualizada. | Pendente | |
| **Gestão de Pedidos** | Visualizar pedidos, atualizar status. | Pedidos exibidos, status atualizado. | Pendente | |
| **Gestão de Usuários** | Visualizar usuários, editar (is_admin), deletar. | Usuários exibidos, alterações aplicadas. | Pendente | |
| **Configurações NF-e** | Visualizar configurações da NF-e. | Configurações exibidas corretamente. | Pendente | |
| **Emissão de NF-e/NFC-e** | Emitir NF-e/NFC-e para um pedido. | Mensagem de sucesso, status atualizado. | Pendente | |

#### 2.7. Comparação de Produtos

| Cenário de Teste | Descrição | Resultado Esperado | Status | Observações |
|---|---|---|---|---|
| **Adicionar para Comparar** | Adicionar produtos da lista ou detalhes para comparação. | Produtos aparecem na barra de comparação. | Pendente | |
| | Tentar adicionar mais de 4 produtos. | Mensagem de limite atingido. | Pendente | |
| | Tentar adicionar produto já na lista. | Mensagem de produto já adicionado. | Pendente | |
| **Remover da Comparação** | Remover produto da barra de comparação. | Produto removido. | Pendente | |
| **Limpar Lista de Comparação** | Limpar todos os produtos da barra. | Lista de comparação vazia. | Pendente | |
| **Página de Comparação** | Acessar a página de comparação completa. | Tabela comparativa exibida com detalhes dos produtos. | Pendente | |
| | Remover produtos da página de comparação. | Produtos removidos, tabela atualizada. | Pendente | |

### 3. Testes de Integração

| Cenário de Teste | Descrição | Resultado Esperado | Status | Observações |
|---|---|---|---|---|
| **Frontend-Backend (Geral)** | Interações básicas (carregar produtos, login, adicionar ao carrinho). | Dados exibidos corretamente, ações refletidas no backend. | Pendente | |
| **Pagamento-Pedido** | Criar pedido via frontend, verificar status no backend. | Pedido criado com status correto. | Pendente | |
| **NF-e-Pedido** | Emitir NF-e via admin, verificar status no pedido. | NF-e associada ao pedido, status atualizado. | Pendente | |

### 4. Testes de Performance e Segurança

| Cenário de Teste | Descrição | Resultado Esperado | Status | Observações |
|---|---|---|---|---|
| **Carregamento de Página** | Avaliar tempo de carregamento das principais páginas. | Tempos de carregamento aceitáveis. | Pendente | |
| **Autenticação (Segurança)** | Testar injeção SQL, XSS em campos de login/registro. | Vulnerabilidades não exploráveis. | Pendente | |
| **Autorização (Segurança)** | Tentar acessar rotas de admin sem permissão. | Acesso negado corretamente. | Pendente | |

### Próximos Passos

1.  Executar os testes listados e registrar os resultados.
2.  Corrigir quaisquer bugs ou problemas encontrados.
3.  Atualizar o status dos testes no plano.
4.  Documentar quaisquer novas funcionalidades ou alterações durante os testes.

**Autor:** Manus AI
**Data:** 30 de Setembro de 2025

