# Modelo de Domínio

Integrantes: 
Giovani de Oliveira Cestari Ra: 10738542.
/ Guilherme Ruotolo da Costa Ra: 10736376.
/ Julio Cesar Nunes Mechi Ra: 10737836. 


## Diagrama de classes de domínio

![Diagrama de classes de domínio](diagrama_dominio_entrega_n1.png)

## Dicionário de classes

| Classe | Significado |
|---|---|
| Assinante | Pessoa que contrata um plano; identificada pelo celular validado por SMS. |
| Preferência Alimentar | Estilo alimentar informado pelo Assinante (Tradicional, Vegetariana, Sem lactose, Low Carb), usado para filtrar refeições. |
| Plano | Oferta de assinatura com duração em dias, quantidade de refeições, periodicidade de entrega e valor (Semanal, Mensal ou Pacote de 5, 15 ou 20 dias). |
| Assinatura | Contratação de um plano por um Assinante; passa de Aguardando Pagamento para Ativa e recebe número de protocolo. |
| Pedido | Conjunto de refeições escolhidas para a assinatura; fica Aprovado após o pagamento. |
| Item do Pedido | Refeição escolhida, em determinada quantidade, dentro de um Pedido. |
| Refeição | Prato do cardápio: principal, acompanhamento ou sobremesa. |
| Cardápio | Conjunto de refeições disponíveis (cardápio da semana); precisa estar atualizado (pré-condição). |
| Endereço | Local onde as refeições serão entregues. |
| Pagamento | Tentativa de cobrança da assinatura, com data e hora e resultado (autorizado ou não). |
| Cartão de Crédito | Meio usado no pagamento (número, titular e validade). |
| Operadora de Cartão de Crédito | Entidade externa (ator secundário) que autoriza ou nega o pagamento. |

### Valores dos atributos de status e categoria

- `Assinatura.status`: Aguardando Pagamento, Ativa
- `Pedido.status`: Em elaboração, Aprovado
- `Pagamento.status`: Autorizado, Não autorizado
- `Refeição.categoria`: Prato principal, Acompanhamento, Sobremesa

## Decisões de modelagem

**Tipos de relacionamento**

- **Composição (Pedido ◆ Item do Pedido):** o item não existe fora do pedido, e um pedido tem pelo menos um item.
- **Agregação (Cardápio ◇ Refeição):** a refeição existe sem o cardápio e pode aparecer em vários.
- **Assinatura – Pagamento é 0..\*:** a assinatura fica em Aguardando Pagamento antes de existir qualquer pagamento, e, se o pagamento não for autorizado, o assinante pode tentar de novo ou usar outro cartão.

**Premissas**

1. A Assinatura tem exatamente um Pedido: no cenário, o pedido é montado uma única vez, dentro do limite de refeições do plano.
2. O Pedido nasce em elaboração, durante a escolha das refeições, e só fica Aprovado depois do pagamento.
3. O pacote de 5, 15 ou 20 é a duração do plano em dias.
4. A validação do celular por SMS é mecanismo de autenticação e não entra no modelo de domínio; o limite de 3 tentativas é regra do caso de uso.
5. O Endereço é o endereço de entrega informado durante a assinatura, por isso se liga à Assinatura e não ao Assinante.
6. Ficaram de fora atributos que só aparecem na interface (imagem, destaque, calorias, tag nutricional): o modelo de domínio registra o que é relevante ao negócio no cenário.
7. Entrega não é classe: aparece só como processo pós-compra, e a única informação retida no caso de uso é a previsão da primeira entrega, que é atributo da Assinatura.
