# Sondagem Empresarial Web

Abra o arquivo `index.html` em qualquer navegador moderno. Não é necessário instalar programas ou conectar-se à internet.

## Como usar

1. Informe o nome da empresa e o faturamento anual.
2. Em **Escopo da sondagem**, escolha todas as dimensões ou uma dimensão específica.
3. Responda às dimensões da sondagem. Cada pergunta aceita Não, Parcial, Sim ou Não se aplica.
4. Na última dimensão, selecione **Ver dashboard final**.
5. Use **Imprimir / Salvar em PDF** se desejar compartilhar o resultado.

Os dados permanecem no armazenamento local do navegador usado. O botão **Nova sondagem** remove os dados daquele navegador.

## Regras de cálculo

- Não = 0%, Parcial = 33,33% e Sim = 100%.
- Não se aplica é removido do denominador da dimensão.
- Operações é a média simples das dimensões Produção, Compras e Estoques e Distribuição selecionadas e aplicáveis (mesma regra do `diagnostico360`). A regra anterior dividia apenas pelas dimensões com nota maior que zero.
- Índice de maturidade empresarial: média ponderada das áreas, com Operações e Inovação em peso 2 e as demais em peso 1. O nível (informal até 50%, organizada até 80%, madura acima de 80%) é definido sem arredondar a nota.
- Dimensão em que todas as respostas são Não se aplica fica sem nota (N/A) e sai das médias.
- O dashboard só é exibido quando todas as perguntas das dimensões selecionadas foram respondidas; use Não se aplica quando for o caso.
- A indicação de horas/turnos usa as tabelas da planilha, calculadas pela média simples das oito áreas originais (sem Inovação e sem os pesos acima). Exige as oito áreas originais selecionadas e um faturamento válido. O faturamento aceita formatos como `350.000,00`, `350000` ou `1.000.000`; até R$ 360.000,00 usa-se a tabela de microempresa e, acima disso, a de pequena empresa.
- Ao avaliar somente uma dimensão, o dashboard mostra o selo **RESULTADO PARCIAL**. A indicação de horas permanece idêntica à planilha: está disponível isoladamente para Financeiro, Marketing, Pessoas e Operações; Estratégica e Qualidade não possuem tabela isolada no arquivo original.
