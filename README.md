# Seletores-CSS

1. Qual a diferença entre .atividade.destaque e .atividade .destaque?

   Em ".atividade.destaque", o elemento precisa conter as duas classes, se uma classe conter apenas "atividade" ou apenas "destaque", não será formatada.
   Já em ".atividade .destaque", buscaria um elemento com .destaque dentro de uma atividade.

2. Por que .atividade p alcança nove elementos e .atividade > p alcança seis?
   
   Pois ".atividade p" representa descendência, ou seja, seleciona todos os p dentro de .atividade.
   Diferente de ".atividade > p" que seleciona apenas filhos diretos de .atividade.

3. Qual a diferença entre + e ~? O que os elementos precisam ter em comum?
   
   Quando usado "+", é selecionado apenas os irmãos adjacentes, ou seja, que vem imediatamente seguintes.
   O "~" representa irmãos gerais, são selecionados os que possuem o mesmo pai.

4. Em input:checked + span, qual elemento recebe a formatação?
   
   Um elemento span que é irmão imediato de input e contém :checked.

5. Por que o aviso continua azul mesmo se uma regra .recado com outra cor for movida para o final?

   Quando 2 regras têm mesma origem, importância e especificidade,
   a última ação no código vence apenas se todas as declarações anteriores empatarem.
   
