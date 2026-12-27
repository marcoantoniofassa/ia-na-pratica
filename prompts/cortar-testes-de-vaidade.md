# Cortar testes de vaidade sem perder proteção

**Para quem:** responsável técnico com uma suíte de testes grande, em que ninguém sabe o que pode ser apagado.
**Precisa de:** agente com terminal, acesso ao repositório e uma suíte que roda fora da produção e passa inteira. **Resultado:** testes que contam a história de um cliente e a lista dos antigos que podem sair, cada um com a prova.

## A ideia

Teste de vaidade é o que continua verde quando você estraga o que ele promete proteger. Também é o que só fica vermelho junto com outro mais simples.

Para descobrir quais são, estrague o código de propósito, um defeito por vez, e veja quem acusa. A técnica se chama teste de mutação e tem ferramenta pronta: [Stryker](https://stryker-mutator.io/) (JavaScript, TypeScript, C# e Scala), [PIT](https://pitest.org/) (Java), [mutmut](https://mutmut.readthedocs.io/) (Python), [Infection](https://infection.github.io/) (PHP) e [cargo-mutants](https://mutants.rs/) (Rust).

## Copie este prompt

```text
Quero menos testes repetidos nesta parte do sistema, sem perder
proteção.
Área: [pasta ou módulo, por exemplo cobrança].
Comando que roda os testes dela: [comando].
O que não pode quebrar: [dinheiro, acesso, dado de cliente].
Erros reais que já tivemos aqui: [lista ou "nenhum registrado"].

Trabalhe numa cópia isolada do repositório, com banco e serviços de
teste. Não toque em produção, não envie nada ao repositório remoto sem
eu pedir e não apague nenhum teste até a revisão da etapa 6 terminar e
eu aprovar a lista.

1. Meça o ponto de partida. Rode tudo três vezes e confirme que passa.
   Teste que oscila não serve de prova: separe e me avise. Anote
   quantidade de testes, linhas e tempo. Diga se algum teste percorre
   a história de um cliente do começo ao fim.

2. Proponha as jornadas: poucas, cada uma com um cliente e uma
   história. Se dois passos podem trocar de lugar sem mudar nada, são
   dois testes. Mostre a lista e espere meu ok.

3. Escreva as jornadas com estas regras:
   - Valor esperado escrito à mão. Nunca lido do próprio sistema nem
     do serviço simulado.
   - O estado nasce pelo mesmo caminho que o cliente usa. Mexer direto
     no banco, só para mudar data.
   - Serviço externo simulado só devolve campo que o real devolve.
   - Mesmas configurações da produção, sem copiar credencial.
   - Cada passo tem nome, e a falha mostra em qual parou.
   - A jornada só entra depois de ficar vermelha com o defeito que ela
     diz cobrir.

4. Plante defeitos na área inteira, um por vez: condição invertida ou
   retirada, resposta fixa, chamada apagada, filtro de cliente
   esquecido.
   - Antes, desligue a parada na primeira falha, no executor de testes
     e na ferramenta de mutação. Preciso de todos os testes que acusam
     cada defeito. Se não der para desligar, rode os testes um a um.
   - Defina um tempo limite. Erro de compilação ou de ambiente não
     conta como defeito acusado.
   - Não rode em paralelo sobre o mesmo banco.
   - Desfaça e confira que o arquivo voltou igual antes do próximo.
   - Use amostra para estimar o tempo, nunca para decidir o que sai.

5. Liste o que pode sair, sem apagar ainda. O conjunto que fica
   precisa acusar todo defeito que o conjunto de hoje acusa. Confira
   pelo conjunto: dois testes repetidos não podem sair juntos, um
   contando com o outro.
   Deixe fora do corte o que os defeitos plantados não medem, como
   permissão, login, duas execuções ao mesmo tempo e regra dentro do
   banco de dados.

6. Peça revisão independente a outra pessoa ou a uma sessão nova, que
   receba o antes, o depois e os dados, sem a sua conclusão. Prova que
   faltou tira o teste da lista. Depois, me mostre a lista final.

Entregue o antes e depois em números, cada teste da lista com quem
cobre o lugar dele, os defeitos que nenhum teste acusa e o que ficou
sem medir. Não diga que os testes ficaram mais rápidos sem comparar o
tempo da mesma seleção.
```

**Confira:** todo teste da lista aponta quem acusa os mesmos defeitos, e o que não foi medido aparece na entrega?

## O que costuma dar errado

- **Confiar na amostra.** Ela aponta um número baixo e bonito. O teste que protege o caso raro só aparece quando a área inteira é medida.
- **Parar na primeira falha.** Muitas ferramentas param no primeiro teste que acusa o defeito. Sem a lista completa, não dá para saber quem é repetido. No StrykerJS, a opção é [`disableBail`](https://stryker-mutator.io/docs/stryker-js/configuration/#disablebail-boolean).
- **Tratar defeito sem teste como falha do sistema.** Às vezes outra trava do código segura o caso. Olhe um a um antes de escrever teste novo.
- **Esperar velocidade.** O ganho garantido é ter menos código de teste para manter. O tempo precisa ser medido à parte.

[Voltar ao início](../README.md)
