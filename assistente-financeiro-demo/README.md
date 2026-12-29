# Assistente Financeiro

App web instalável (PWA) para organizar receitas, despesas, contas e parcelas do mês — pensado para quem recebe num mês e já quer enxergar o mês seguinte.

**Demonstração pública (dados fictícios):** https://victorantunes2.github.io/portfolio/assistente-financeiro-demo/

## O que ele faz

- **Dashboard do mês** — saldo, receitas, despesas e quanto sobra depois dos compromissos fixos, a partir do salário líquido cadastrado.
- **Competência no mês seguinte** — por padrão, o que você lança num mês conta para o mês seguinte (lançou em dezembro, vale para janeiro). Um interruptor "Vale para o próprio mês" mantém o lançamento no mês atual quando é o caso.
- **Lançamento rápido por texto** — digite `50 mercado` ou `recebi 100 do freela` e o app interpreta valor, tipo e categoria.
- **Parcelas** — lance o valor total e o número de parcelas; o app distribui mês a mês (ex.: `Notebook (1/4)`, `(2/4)`…), mostra o progresso de pagas/restantes e permite concluir cada parcela, que sai do saldo pendente dos meses seguintes.
- **Contas e vencimentos** — contas fixas com dia de vencimento, destaque para vencidas/vencendo e marcação de paga por mês.
- **Gráficos** — despesas por categoria e evolução dos últimos 6 meses, com seletor de tipo: barras, rosca ou linha.
- **Instalável e offline** — PWA que instala no Android e no Windows e continua funcionando sem internet.
- **Backup** — exportar/importar os dados em JSON para levar de um aparelho para outro.

## Tecnologias

- HTML, CSS e JavaScript puro (sem framework), em arquivo único
- PWA: `manifest.json` + service worker (cache offline)
- Persistência local no aparelho (`localStorage`)
- Na versão pessoal de uso diário, os lançamentos também sincronizam com uma planilha do **Google Sheets** via **Google Apps Script** — essa integração não faz parte desta demonstração pública, que roda só com dados fictícios e não envia nada para servidor nenhum.

## Como testar

1. Abra a [demonstração](https://victorantunes2.github.io/portfolio/assistente-financeiro-demo/) — ela já vem com salário, gastos, contas e um parcelado de exemplo.
2. Teste o lançamento rápido, troque o tipo de gráfico, conclua uma parcela e navegue entre os meses.
3. Para voltar ao estado inicial, use o botão **"Restaurar dados de exemplo"**.
4. No Chrome (Android ou Windows), dá para instalar pelo menu "Instalar app".

---

Projeto de portfólio de [Victor Antunes](https://github.com/VictorAntunes2).
