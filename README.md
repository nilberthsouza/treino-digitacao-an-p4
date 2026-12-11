# Treino de Digitação — Análise Numérica P4

Site: **https://nilberthsouza.github.io/treino-digitacao-an-p4/**

Treino de digitação de algoritmos de Análise Numérica (Prova 4), na ordem em que os tópicos aparecem nos slides da disciplina. Cada algoritmo é escrito de memória, várias vezes por rodada, com fórmulas de referência (incluindo recortes dos slides originais) disponíveis para consulta.

## Conteúdo

- **[index.html](index.html)** — menu inicial, escolhe entre os três módulos abaixo.
- **Ajuste de Curvas** — Regressão Linear Simples (via Cholesky, com r² e s²), Transformação Não Linear (exponencial), Regressão Linear Múltipla, Regressão Polinomial, Critério de Akaike (AIC/AICc). Cholesky/LU aparecem só como referência (resolução de sistemas), não como item de treino.
- **Integração Numérica** — Newton-Cotes Regra Simples e Regra Composta (fórmula geral + coeficientes de Cotes, cobrindo Trapézio/1-3/3-8 Simpson como casos particulares), Quadratura de Gauss-Legendre, Integral Dupla (regra simples e composta).
- **Desafio: Montar f(x)** — treino à parte focado em quando usar `.^`, `.*` e `./` ao escrever f(x) em Octave, com 3 modos: Certo ou Errado, Complete os Operadores e Escreva Tudo. Tem dois níveis: Básico e "Nível da prova" (expressões aleatórias de 3 a 5 termos no estilo das listas do professor, como `7*x.^6 + 9*cos(y.^5) + 5*exp(x.^7)`). A conferência avalia a expressão num mini-interpretador Octave, então qualquer forma vetorizada equivalente é aceita.

## Como usar

Nos dois treinos de algoritmo: escolha um item na lista lateral, escreva o código de memória no editor e clique em **Concluir repetição** (ou `Ctrl+Enter`) para registrar. **Ver referência** mostra o código oficial lado a lado para conferência. O progresso (contagens, melhores tempos, rodadas) fica salvo no `localStorage` do navegador.

No Desafio f(x): escolha o modo nas abas, responda e clique em **Próxima pergunta** para continuar.

## img/

Imagens usadas nas fórmulas de referência: recortes dos slides originais do professor, incluídos aqui só como apoio ao estudo.
