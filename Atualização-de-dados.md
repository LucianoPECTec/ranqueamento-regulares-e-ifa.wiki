# ☁️ Atualização de dados

## Tipos de atualização

Existem dois momentos distintos:

1. **Lançamento semanal:** feito na calculadora do painel.
2. **Consolidação no GitHub:** feita pela atualização do arquivo `dados.js`.

## Lançamento semanal

1. Abra a aba **Aluno Presente / IFA**.
2. Selecione a semana atual.
3. Informe a presença de cada escola.
4. Clique em **Calcular e salvar semana**.
5. O painel recalcula os indicadores no navegador.

## Exportar os lançamentos

1. Clique em **Exportar lançamentos**.
2. Será gerado o arquivo `lancamentos-ifa-atualizados.json`.
3. Esse arquivo contém os percentuais lançados por semana e por código de escola.

## Atualizar o GitHub

1. Abra o repositório no GitHub.
2. Acesse o arquivo `dados.js`.
3. Clique no ícone de lápis.
4. Localize o bloco `LANCAMENTOS_SEMANAIS`.
5. Substitua os valores conforme o arquivo exportado.
6. Clique em **Commit changes**.
7. Aguarde a atualização automática do GitHub Pages.

## Exemplo

```javascript
const LANCAMENTOS_SEMANAIS = {
  38: {
    "28769": 95,
    "27820": 88,
    "918337": 90
  },
  39: {},
  40: {},
  41: {},
  42: {}
};
```

## Atualização da base completa

Quando houver nova planilha consolidada, atualize no `dados.js`:

- Ranking geral.
- Nota final.
- Resultados por plataforma.
- Presença consolidada.
- IFA da escola.
- Supervisor(a).
- Código da escola.

Mantenha o **código da escola** como identificador principal.

## Boas práticas

- Faça uma atualização por semana.
- Confira se o código da escola está correto.
- Não substitua dados ausentes por zero.
- Registre a data da atualização no **Registro de versões**.
- Após o commit, abra o painel publicado e confira uma escola conhecida.