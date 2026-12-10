# Planejador Temporada 2027

Planejador interativo do workshop **Temporada 2027 – O ano da virada** da Mais Alunos, para academias, boxes de CrossFit, escolas de luta e studios montarem o plano de 2027 trimestre por trimestre.

É uma página única (`index.html`), sem build e sem dependências para instalar.

## Etapas

1. **Raio-x e meta**: como o negócio está hoje (alunos, ticket, leads, custo por lead e as taxas de lead → experimental, experimental → matrícula e evasão, com atalhos e referências de mercado) ao lado da meta de dezembro de 2027. A página projeta a base mês a mês, mostra onde o aluno chegaria "se nada mudar" e calcula matrículas, experimentais, leads e investimento em anúncio por trimestre.
2. **Ofertas**: planos mensal, trimestral e semestral opcionais e o anual, com os diferenciais de cada um. Avisa quando um plano tem desconto sem diferenciais ("vendendo preço").
3. **Trimestres**: campanha, retenção, treinamento da equipe, novidade, datas sugeridas e datas próprias, e lista de ações com sugestões por segmento.
4. **Painel e PDF**: indicadores para acompanhar todo mês e relatório completo em PDF no visual da marca.

## Como funciona

- Os dados ficam salvos no navegador de quem preenche (`localStorage`).
- O PDF é gerado no navegador com [html2canvas](https://html2canvas.hertzen.com/) e [jsPDF](https://github.com/parallax/jsPDF), carregados do cdnjs na hora do clique.
- O PDF baixa em qualquer navegador: dentro do Claude usa a capacidade `downloads` dos artifacts e fora dele faz o download normal do navegador.
- Fonte: Mona Sans (Google Fonts). Cores: grafite `#343331`, creme `#FAF0D7`, laranja `#FD5F00`.

## Referências de mercado usadas

- Evasão: 40% a 60% da base por ano (ACAD Brasil), cerca de 4% a 7% ao mês.
- Experimental → matrícula: 19% sem acompanhamento, 38% com processo estruturado (Fitness Business Pro 2024).

## Links

- Pelo GitHub Pages (depois de ativado em Settings → Pages, branch `main`, pasta `/ (root)`): https://startarget-finance.github.io/maisalunos/planejador-temporada-2027/
- No Claude: https://claude.ai/artifact/FCeZz8Scrp92y24gDBDepa
