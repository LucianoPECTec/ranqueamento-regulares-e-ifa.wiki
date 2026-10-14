# 🧮 Calculadora do IFA

A calculadora permite lançar a presença semanal de cada escola e recalcular automaticamente o acompanhamento do IFA.

## Quando utilizar

Use a calculadora sempre que houver novo percentual semanal de **Aluno Presente**, a partir da semana 38.

## Passo a passo

1. Abra a aba **Aluno Presente / IFA**.
2. Localize a **Calculadora semanal do IFA**.
3. Selecione a semana atual: 38, 39, 40, 41 ou 42.
4. Informe o percentual de presença de cada escola.
5. Clique em **Calcular e salvar semana**.
6. O painel recalculará:
   - Presença consolidada.
   - Média necessária nas semanas restantes.
   - Situação da escola em relação ao IFA.

## O que acontece ao salvar

O sistema soma o percentual informado à presença já consolidada e recalcula a média geral.

Exemplo:

- Presença consolidada até a semana 37: 81,70%.
- IFA da escola: 82,90%.
- Presença informada na semana 38: 95%.
- Nova média consolidada: aproximadamente 81,87%.

O painel também recalcula a média necessária nas semanas restantes.

## Exportar os lançamentos

1. Após lançar os dados, clique em **Exportar lançamentos**.
2. O sistema baixará o arquivo `lancamentos-ifa-atualizados.json`.
3. Utilize esse arquivo para atualizar o `dados.js` no GitHub.

## Restaurar a base original

O botão **Restaurar base original** apaga apenas os lançamentos salvos no navegador atual.

Ele não altera o arquivo `dados.js` publicado no GitHub.

## Importante

O salvamento no navegador é local. Para que todas as pessoas vejam a mesma atualização, é necessário atualizar o arquivo `dados.js` no repositório e fazer o commit no GitHub.