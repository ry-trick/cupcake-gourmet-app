# Cupcake Gourmet App — Documentação e MVP (PIT II)

## 1. Visão Geral do Projeto
Aplicação web mobile-first desenvolvida como continuidade da **Situação-Problema 1 (PIT I)** para uma loja de cupcakes gourmet. O objetivo é oferecer uma experiência clara, responsiva e livre de ambiguidades para pedidos online e gerenciamento básico de catálogo/pedidos, superando falhas de projetos anteriores.

## 2. Atualização e Melhoria da Documentação (PIT I -> PIT II)
Com base na revisão dos conceitos de Engenharia de Requisitos Ágeis e Qualidade de Software:
- **Refinamento das Histórias de Usuário:** Inclusão explícita de critérios de aceite e regras de negócio (bloqueio de pedido vazio, validação de campos obrigatórios no checkout e cálculo automático de subtotal/total).
- **Rastreabilidade:** Mapeamento direto entre o Product Backlog priorizado e as funcionalidades entregues no MVP.
- **Ciclo de Qualidade:** Incorporação de testes exploratórios e de usabilidade com 5 usuários, seguidos de registro de não conformidades e correções antes da entrega final.

## 3. Product Backlog Refinado (Histórias de Usuário)
1. **HU01 (Catálogo):** Como cliente, quero visualizar os sabores de cupcakes gourmet com descrição e preço, para escolher meus produtos facilmente.
   - *Critério de aceite:* Exibir foto/ícone, nome, descrição e valor formatado em R$.
2. **HU02 (Carrinho):** Como cliente, quero adicionar e remover unidades de cupcakes no carrinho, para ajustar meu pedido antes de finalizar.
   - *Critério de aceite:* Atualizar quantidade e valor total em tempo real; não permitir quantidade negativa.
3. **HU03 (Checkout e Validação):** Como cliente, quero informar meu nome, endereço e forma de pagamento para concluir o pedido.
   - *Critério de aceite:* Impedir finalização com carrinho vazio ou campos de nome/endereço em branco.
4. **HU04 (Acompanhamento):** Como cliente, quero visualizar o status do meu pedido após a compra, para acompanhar o preparo.
   - *Critério de aceite:* Exibir código do pedido e status atualizado ("Recebido", "Em preparo", "Saiu para entrega").
5. **HU05 (Gestão de Pedidos):** Como administrador da loja, quero visualizar os pedidos recebidos e atualizar seus status, para organizar a produção.
   - *Critério de aceite:* Persistir os pedidos no navegador e permitir alteração de status com um clique.

## 4. Arquitetura e Tecnologias
- **Front-end / Lógica:** HTML5, CSS3 (Mobile-First) e JavaScript (ES6+).
- **Persistência (Banco de Dados):** Web Storage API (`LocalStorage`) simulando armazenamento local de pedidos e catálogo.
- **Hospedagem:** GitHub Pages.
