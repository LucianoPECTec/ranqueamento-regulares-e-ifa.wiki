# ❓ Perguntas frequentes

## O painel é público?

O painel é publicado pelo GitHub Pages e destinado ao uso interno da URE São José do Rio Preto.

## Os lançamentos feitos na calculadora aparecem para todos?

Não automaticamente. O lançamento é salvo no navegador utilizado.

Para que todos vejam a mesma informação, é necessário atualizar o arquivo `dados.js` no GitHub e fazer o commit.

## O que significa “Sem dado”?

Significa que não há informação disponível na base para aquele indicador. Não significa que o resultado seja zero.

## O que significa “Fora do alcance da meta”?

Significa que, considerando as semanas restantes, a escola não conseguirá alcançar o IFA dentro do período analisado.

## A escola “Fora do alcance da meta” pode melhorar?

Sim. A escola pode melhorar sua presença e seus indicadores, mas a meta específica do IFA não é mais alcançável dentro do prazo considerado.

## Posso alterar o IFA de uma escola?

Sim, mas apenas se houver informação oficial atualizada. O IFA deve ser alterado no arquivo `dados.js`, no campo `ifa` da escola correspondente.

## Por que algumas escolas não têm supervisor(a)?

Porque o campo não estava preenchido na base de origem. Nesses casos, o painel exibe “Sem dado”.

## Como sei se a atualização funcionou?

Após o commit no GitHub:

1. Aguarde de 1 a 3 minutos.
2. Atualize o painel com `Ctrl + F5`.
3. Consulte uma escola conhecida.
4. Confira se a presença consolidada e a média necessária foram recalculadas.