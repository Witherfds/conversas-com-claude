---
layout: post
title: "A IA faz a conta, a física decide"
resumo: "Como planejei com o Claude uma aula de cinemática em que os estudantes usam IA para derivar e integrar, e registram tudo num diário de prompts."
---

Numa turma de Física 1, eu quis testar uma ideia: e se a IA entrasse na aula não como atalho, mas como objeto de estudo? Sentei com o Claude para planejar um encontro de duas horas, e este post conta o que saiu dessa conversa.

## O problema de partida

A turma já sabia calcular velocidade instantânea, mas não tinha estudado cálculo. Derivadas e integrais costumam assustar. A pergunta que levei para a conversa foi simples: dá para usar a IA para fazer as contas e deixar os estudantes concentrados na física?

## O desenho da atividade

Chegamos a um formato em que cinco grupos recebem situações do cotidiano: um avião decolando, um ônibus freando numa rodovia, os 100 m de Usain Bolt, um elevador e uma bola chutada para cima. Cada grupo estima os dados, conversa com a IA para obter as funções de movimento e anota tudo num **diário de prompts**. Depois da aula, cada grupo analisa o diário de outro.

Para mostrar o caminho, o material traz um exemplo resolvido: a queda de um coco do coqueiro. Nele aparece a diferença entre um prompt vago ("um coco cai de um coqueiro, qual é a equação?") e um prompt completo:

<div class="fala fala-eu" markdown="1">
<span class="quem">Estudante (exemplo do tutorial)</span>
Sou estudante de Física 1 e ainda não estudei cálculo. Um coco cai de um coqueiro de 15 m de altura, partindo do repouso. Use um eixo y vertical apontando para cima, com origem no chão. Integre a aceleração para obter v(t) e depois y(t), e mostre onde entram as constantes de integração.
</div>

## O erro que virou conteúdo

No exemplo, a IA acerta as integrais, mas erra uma conversão boba: diz que o coco chega ao chão a 4,8 km/h, a velocidade de alguém caminhando. O certo é cerca de 62 km/h. Quem pega o erro não é a matemática, é o bom senso. Decidimos deixar esse erro no tutorial de propósito, porque ele ensina mais do que uma resposta perfeita.

## O que eu levo dessa experiência

O lema da atividade acabou resumindo também o que aprendi planejando com a IA: **a IA faz a conta; nós decidimos as condições iniciais e verificamos se o resultado faz sentido.** A integral sempre devolve uma constante que a máquina não conhece. Quem sabe de onde o coco partiu somos nós.

Ainda vou aplicar a atividade com a turma. Quando isso acontecer, volto aqui para contar o que os diários dos estudantes revelaram.
