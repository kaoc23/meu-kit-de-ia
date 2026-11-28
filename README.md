# Meu Kit de IA

Desafio de Projeto da [DIO](https://dio.me): monte o seu kit de IA para o dia a dia e delegue uma tarefa real, com você no comando.

O kit foi criado pelo Expert Bruno Lima com os prompts, templates, checklists e skills usados nas Aulas. Ele não é uma apostila: abra a pasta que resolve o seu problema, copie o modelo, adapte e use.

**Copie → adapte → teste → confira → melhore**

## Como Fazer o Desafio

Você não precisa instalar nada nem saber programar. Tudo acontece no navegador.

1. Clique em **Use this template**, depois em **Create a new repository**. Dê um nome simples, como `meu-kit-de-ia`, deixe **Public** e confirme.
2. Siga os passos abaixo com uma tarefa real da sua semana.
3. Preencha a seção [Minha Entrega](#minha-entrega) da sua cópia e entregue o link dela na DIO.

## Os Passos

1. **Escolha uma tarefa real.** Comece pelo trabalho que se repete na sua semana, como preparar uma reunião ou montar um relatório, e não pela ferramenta.
2. **Pegue um modelo.** Abra a pasta do kit que combina com a sua tarefa. Cada modelo tem um botão de copiar no canto.
3. **Adapte.** Troque o que está entre colchetes pelo seu contexto, objetivo, dados, limites e formato.
4. **Teste.** A primeira resposta é um ponto de partida. Ajuste até funcionar para a sua realidade.
5. **Delegue.** Com o [template de delegação](02-templates/03-delegacao.md), entregue a tarefa à IA. Peça o plano antes de ela começar, acompanhe e valide o resultado.
6. **Confira.** Provável não é o mesmo que verdadeiro. Revise com o [Pare, Confira, Use](03-checklists/01-pare-confira-use.md) antes de usar.

## O Que Tem no Kit

| Pasta | Para que serve |
|---|---|
| [01-prompts](01-prompts) | Pedidos prontos para adaptar: escrita, comunicação, pesquisa, comparação e preparação de reuniões |
| [02-templates](02-templates) | Estruturas para preencher: bom pedido, pesquisa e decisão, e delegação |
| [03-checklists](03-checklists) | Revisão de respostas, de textos e de tarefas delegadas |
| [04-skills](04-skills) | Como criar uma skill, e a Skill Preparador de Reuniões usada nas Aulas |
| [05-delegacao-e-automacao](05-delegacao-e-automacao) | Gatilhos de automação, supervisão e checkpoints |

## Os Frameworks das Aulas

- **Bom pedido:** contexto + instrução + objetivo + formato. Quanto menos a IA precisa adivinhar, melhor você consegue avaliar a resposta.
- **Pesquisa e decisão:** pergunta → pesquisa → critérios → comparação → você. Peça fontes quando precisar de informação externa. A decisão final é sua.
- **Segurança:** pare → confira → use. Valide fatos, números, datas, fontes e contexto.
- **Atalhos reutilizáveis:** criar → testar → ajustar → salvar. Separe as instruções fixas das informações que mudam a cada uso.
- **Delegação:** objetivo + contexto + recursos + limites + sucesso. Autonomia funciona melhor quando o resultado esperado está claro.
- **Supervisão:** definir → delegar → acompanhar → validar. Em tarefas maiores, confira o plano, acompanhe os checkpoints e valide o resultado.

> A IA pode ajudar você a escrever, pesquisar, organizar e executar. A responsabilidade pelo resultado continua sendo sua.

---

## Minha Entrega

Na sua cópia, abra este README, clique no lápis (**Edit this file**) e role até aqui. Troque cada frase em itálico pelo que você fez e cole o texto dentro dos blocos já prontos. Para pôr um print, é só colar a imagem com Ctrl+V. No fim, clique em **Commit changes**.

Nada de e-mail, nome de cliente, dado da empresa, senha ou informação pessoal nos textos e nos prints.

### Minha Tarefa Real

Organizar as refeições da semana e planejar as compras do mercado para 4 pessoas durante 7 dias, com marmitas congeladas, estilo low carb moderada e orçamento de R$ 350,00. Vale a pena porque evita compras repetidas, organiza o preparo antecipado e ajuda a manter o controle de gastos sem depender de decisões na hora.

### Meus Atalhos

Adaptei o modelo de pedido estruturado do kit para criar dois atalhos: indicar marmitas congeladas e indicar cardápios estilo low carb. O que fica fixo é a estrutura do pedido, evitar suposições não informadas e separar o que já tenho em casa do que preciso comprar; o que muda a cada uso é a quantidade de pessoas e dias, as preferências alimentares, os ingredientes disponíveis e o orçamento.

```text
CONTEXTO: Quero organizar opções de marmitas para congelar considerando quantidade de pessoas, dias da semana, preferências alimentares, ingredientes disponíveis em casa e orçamento. INSTRUCAO: Atue como assistente de organização de refeições focadas em marmitas congeladas. Faça perguntas para entender minhas necessidades antes de elaborar a sugestão, sem presumir restrições ou necessidades nutricionais não informadas. Sugira preparações viáveis para congelar, quantidades de porções, o que pode ser congelado e cuidados de preparo e descongelamento. OBJETIVO: Facilitar o preparo antecipado de marmitas, evitar desperdícios e listar os ingredientes necessários. FORMATO: Tabela com preparações e quantidades de porções, lista de compras por categorias (Hortifruti, Proteínas, Laticínios, Mercearia, Outros), itens já disponíveis em casa e resumo do planejamento.
```

```text
CONTEXTO: Quero montar um cardápio semanal no estilo low carb considerando quantidade de pessoas, dias da semana, refeições do dia, preferências alimentares, ingredientes já disponíveis em casa e orçamento. INSTRUCAO: Atue como assistente de organização de refeições no estilo low carb. Faça perguntas para entender minhas necessidades antes de montar o cardápio, sem presumir restrições ou necessidades nutricionais não informadas. Sugira refeições variadas e práticas e identifique os ingredientes necessários. OBJETIVO: Estruturar um cardápio semanal low carb sem compras desnecessárias. FORMATO: Tabela do cardápio por dia e refeição, lista de compras por categorias (Hortifruti, Proteínas, Laticínios, Mercearia, Outros), itens já disponíveis em casa e resumo do planejamento.
```

### Minha Delegação
```text
CONTEXTO
Quero organizar as refeições da minha semana e planejar as compras do mercado para 4 pessoas durante 7 dias (segunda a domingo, 3 refeições: café, almoço e jantar), com estilo low carb moderada, frango com osso e ovos, preparo de marmitas para congelar e orçamento máximo de R$ 350,00.

RECURSOS
Modelo de organização do kit e ingredientes já disponíveis em casa (incluindo cerca de 15 ovos).

INSTRUÇÃO
Atue como um assistente de organização de refeições. Levante as premissas necessárias (quantidades de porções, carnes e ovos, itens já disponíveis em casa e cuidados de congelamento), sugira refeições variadas e práticas e indique os ingredientes necessários sem presumir restrições ou necessidades nutricionais não informadas.

LIMITES
Tratar os R$ 350,00 como estimativa sujeita aos preços reais do mercado e não executar nenhuma decisão ou compra sem a minha conferência e aprovação prévia.

OBJETIVO E CRITÉRIO DE SUCESSO
Facilitar a organização da semana, evitar compras desnecessárias e gerar um planejamento claro, com sucesso medido pela conferência das porções, separação do que já existe em casa e validação humana antes do uso.

FORMATO
Tabela por dia e refeição, estimativa de porções/marmitas e quantidades de frango e ovos, lista de compras por categorias (Hortifruti, Proteínas, Laticínios, Mercearia, Outros), o que já tenho em casa, estimativa orçamentária, etapas de preparo/congelamento e resumo do planejamento.
```


### O Plano da IA

Antes de seguir, conferi o plano da IA: validei o detalhamento das 56 porções principais (28 almoços e 28 jantares), o cálculo de frango com osso e ovos considerando os cerca de 15 ovos já em casa, e mantive o aviso de que os R$ 350,00 são estimativa sujeita à cotação real no mercado.

<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/f7186e80-a9f4-42df-8b7f-4b5577ef7221" />


### O Resultado

Conferi o resultado da IA separando o que é estimativa de planejamento do que precisa ser validado na prática: cardápio de segunda a domingo, distribuição das marmitas, estimativas de frango com osso e ovos, lista de compras por categorias, itens já disponíveis em casa, estimativa de orçamento (R$ 350,00 como referência), etapas de preparo/congelamento e resumo final. A decisão final de compra e preparo segue sob meu controle.

<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/f7186e80-a9f4-42df-8b7f-4b5577ef7221" />

### Como Foi para Você

Ter os atalhos prontos e pedir o plano antes de validar o resultado deixou a organização semanal mais rápida e segura, porque a IA ajuda a estruturar e eu continuo conferindo quantidades, itens em casa e preços reais antes de decidir.


