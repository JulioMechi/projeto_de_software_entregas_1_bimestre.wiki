# Entrega N1: Protótipo de Telas e Modelo de Domínio

**Sistema:** Plataforma Minha Refeição
**Cenário de Uso:** Assinar Plano de Refeições
**Ator Principal:** Assinante

Bem-vindos à documentação da nossa primeira entrega (N1) da disciplina de Projeto de Software. Esta página detalha a interface elaborada pelo nosso grupo para o fluxo principal de assinatura de marmitas e o mapeamento das regras de negócio para o Modelo de Classes de Domínio.

Integrantes: 
Giovani de Oliveira Cestari Ra: 10738542.
/ Guilherme Ruotolo da Costa Ra: 10736376.
/ Julio Cesar Nunes Mechi Ra: 10737836. 

---
### 🔗 Links Importantes da N1
*   **▶️ Vídeo de Apresentação:** [Clique aqui para assistir ao nosso vídeo explicativo](https://www.youtube.com/watch?v=VBZklIOlx2I)
*   **📱 Protótipo Interativo:** [Acesse o fluxo completo das telas aqui](https://revamp-fog-56444308.figma.site)
*   **🖥️ Apresentação PowerPoint:** [Entrega_N1_Minha_Refeicao.pptx](https://github.com/user-attachments/files/32167554/Entrega_N1_Minha_Refeicao.pptx)

---

---

## 1. Storyboard: Sequência de Navegação (Caminho Feliz)

Desenvolvemos o nosso protótipo estruturado em 7 etapas principais de navegação, guiando o assinante de forma intuitiva até a conclusão e aprovação do pedido[cite: 1]. Abaixo detalhamos o comportamento de cada tela:

*   **Passo 1: Autenticação (`ScreenAuth`)**
    *   O usuário insere o celular (com máscara de formatação automática `(XX) XXXXX-XXXX`).
<img width="441" height="582" alt="image" src="https://github.com/user-attachments/assets/ad58b080-90a9-402a-b322-d3a99c0d5163" />

    *   Ao clicar em "Enviar SMS", o sistema simula o envio e exibe o campo para inserir o código de 6 dígitos.
<img width="436" height="719" alt="image" src="https://github.com/user-attachments/assets/611fe9d6-ed24-43ad-abc9-038f80c617ef" />

    *   A validação ocorre ao inserir um código válido e confirmar a ação.
*   **Passo 2: Seleção de Planos (`ScreenPlans`)**
    *   O sistema lista os planos disponíveis, configurados com *badges* de destaque (ex: "Popular", "Melhor custo").
    *   O usuário visualiza a periodicidade da entrega (Semanal/Mensal), a quantidade de refeições (15 ou 20) e o valor total.
<img width="436" height="857" alt="image" src="https://github.com/user-attachments/assets/99b24973-aedc-4f08-9af3-62c42b4ff790" />

    *   Ao selecionar um card, o fluxo avança automaticamente.
*   **Passo 3: Preferências Alimentares (`ScreenPreferences`)**
    *   O usuário seleciona suas restrições ou preferências (Tradicional, Vegetariana, Sem Lactose, Low Carb).
<img width="428" height="891" alt="image" src="https://github.com/user-attachments/assets/19cbb9b6-be2a-4ee8-9a9f-8410a94ba1f3" />

    *   Essas escolhas são salvas no estado da aplicação e atuam como filtros essenciais para o cardápio no passo seguinte.
<img width="424" height="889" alt="image" src="https://github.com/user-attachments/assets/8d07adde-6e5e-4ed6-a02f-2222b197367f" />

*   **Passo 4: Cardápio (`ScreenMenu`)**
    *   A interface é dividida em abas de navegação: Pratos Principais, Acompanhamentos e Sobremesas.
    *   A tela exibe fotos, tags nutricionais e a contagem de calorias de cada prato.
<img width="439" height="909" alt="image" src="https://github.com/user-attachments/assets/002bb9d5-5638-4b32-a93e-dcd85b8c483d" />
<img width="433" height="905" alt="image" src="https://github.com/user-attachments/assets/56b8049d-d08f-400e-87ec-c1afbe1a9290" />
<img width="441" height="903" alt="image" src="https://github.com/user-attachments/assets/d891d787-6eb0-4ffe-b892-39ffe53d3325" />

    *   Implementamos uma barra de progresso no topo que compara as refeições selecionadas com o limite do plano contratado.
<img width="453" height="901" alt="image" src="https://github.com/user-attachments/assets/005172af-5dac-42e8-a53f-48162c96ace8" />

*   **Passo 5: Resumo & Endereço (`ScreenCheckout`)**
    *   Apresentação de uma tabela com o carrinho de compras, agrupando os itens escolhidos por categoria e mostrando suas quantidades.
<img width="443" height="806" alt="image" src="https://github.com/user-attachments/assets/c48e902f-fa1c-4757-8def-ef844fe2dcb7" />

    *   Disponibilizamos o formulário completo para preenchimento e validação dos dados de entrega (Rua, Número, Complemento, Bairro, Cidade, UF, CEP).
<img width="407" height="374" alt="image" src="https://github.com/user-attachments/assets/dfa1d074-5442-4bf4-b663-b299e3903796" />

*   **Passo 6: Pagamento (`ScreenPayment`)**
    *   Exibição do total a pagar com o status interno definido como "Aguardando Pagamento".
<img width="433" height="257" alt="image" src="https://github.com/user-attachments/assets/25d4ea91-6478-4089-a6ec-45ba87db9951" />

    *   Formulário para os dados do cartão de crédito validando Nome, Número (16 dígitos), Validade (MM/AA) e CVV.
<img width="409" height="329" alt="image" src="https://github.com/user-attachments/assets/d4eecc66-7210-43fc-ae5e-a1ab09e9fd51" />

    *   Ao confirmar, exibimos uma simulação visual de processamento (*spinner* animado) que representa a integração em *background* com a operadora do cartão.
<img width="442" height="774" alt="image" src="https://github.com/user-attachments/assets/2861d1f2-3025-4d68-8213-287c832841f4" />

*   **Passo 7: Confirmação de Sucesso (`ScreenSuccess`)**
    *   Exibição das mensagens de "Assinatura Ativa" e "Pedido Aprovado".
<img width="233" height="174" alt="image" src="https://github.com/user-attachments/assets/572e86e5-1a14-436a-a06c-0e792c3d77e2" />

    *   O sistema gera e exibe um número de protocolo único (ex: `MR-XXXXXXXX`).
<img width="413" height="113" alt="image" src="https://github.com/user-attachments/assets/4ae9ef20-9cd6-4988-93ec-f8baacf1ea6a" />

    *   Por fim, apresentamos um resumo final com a previsão automática da primeira entrega (D+3) e o detalhamento completo do endereço e do plano contratado.
<img width="376" height="880" alt="image" src="https://github.com/user-attachments/assets/1c429cd9-c3b8-41e7-85c3-a9a0512ccc03" />


---

## 2. Tratamento de Fluxos Alternativos na Interface

Para garantir a robustez da experiência do usuário, mapeamos os fluxos alternativos[cite: 1] diretamente nas regras de bloqueio e alertas da nossa interface:

*   **FA1 (Bloqueio de Menu por Preferência):** No Passo 4, caso nenhuma refeição da aba atual seja compatível com a preferência alimentar previamente selecionada (ex: uma aba inteira de carnes para um usuário vegetariano), a interface exibe um *Empty State* informando "Nenhum item disponível" e orienta a navegação para outras categorias.
*   **FA2 (Limite de Refeições do Plano):** Durante a seleção do cardápio, ao atingir o limite exato de refeições permitidas pelo plano (`remaining === 0`), a barra de progresso fica verde e o sistema desabilita instantaneamente todos os botões de adição (`+`), impedindo que o usuário ultrapasse a cota contratada.
*   **FA3 (Validação de Formulários e Pagamento):** Os botões de avanço ("Ir para Pagamento", "Confirmar Assinatura") permanecem bloqueados visualmente e funcionalmente até que todas as regras de preenchimento sejam satisfeitas (ex: CEP incompleto ou dados de cartão inválidos), prevenindo requisições incorretas.

---

## 3. Diagrama de Classes de Domínio

Com base na implementação das telas e das entidades que manipulamos no estado da aplicação, modelamos a seguinte estrutura para o negócio.
<img width="855" height="827" alt="image" src="https://github.com/user-attachments/assets/808f0e52-e00a-4e3d-b184-d769925c5bba" />


## 3.1. Justificativas do nosso Design (Orientação a Objetos)
Associação de Preferências: Projetamos a classe Refeicao com uma relação direta com PreferenciaAlimentar, o que nos permite filtrar o cardápio dinamicamente com base nas restrições do cliente.

Composição de Pedido: Centralizamos a lógica do carrinho na própria entidade Assinatura (através da composição forte *-- com ItemPedido), refletindo exatamente o estado global da nossa interface.

Tipagem Forte: Optamos por utilizar Enums (Periodicidade, CategoriaRefeicao e PreferenciaAlimentar) para proteger as regras de negócio, garantir a integridade dos dados inseridos e manter o baixo acoplamento do sistema.