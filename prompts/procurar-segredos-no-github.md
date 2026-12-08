# Procurar segredos esquecidos no GitHub

**Para quem:** responsável técnico que quer saber se alguma senha, token ou webhook ficou exposto em repositório público, inclusive em cópias pessoais de quem é do time.
**Precisa de:** agente com terminal, [GitHub CLI](https://cli.github.com/) autenticado (`gh auth login`), `git` e [gitleaks](https://github.com/gitleaks/gitleaks). **Resultado:** lista de segredos expostos, com onde estão, desde quando e o que fazer com cada um, sem mostrar o valor.

## Por que olhar além dos repositórios da empresa

Auditoria de código costuma olhar só a organização no GitHub. Um caso comum fica de fora: alguém copia um projeto da empresa para a conta pessoal, deixa público e esquece. O histórico vai junto, com o que estiver escrito no código. Robôs varrem o GitHub atrás disso o tempo todo e usam o que acham.

O gitleaks com as regras padrão não pegou dois formatos frequentes em projeto web: URL de webhook do Discord e segredo escrito como valor padrão de variável de ambiente (`process.env.API_TOKEN || "valor-real"`). O arquivo [gitleaks-segredos-extra.toml](../recursos/gitleaks-segredos-extra.toml) soma regras para os dois às regras padrão.

## Copie este prompt

```text
Quero saber se algum segredo nosso está exposto em repositório público.
Organização no GitHub: [nome da organização].
Contas pessoais a incluir: [todas as de membros da organização / lista].
Regras extras do gitleaks: [caminho do gitleaks-segredos-extra.toml].

Trabalhe só em leitura e nunca mostre o valor de um segredo, nem em
parte. Use sempre --redact no gitleaks. Não teste se o segredo funciona
e não altere repositórios.

1. Monte o inventário com o gh: repositórios públicos da organização
   e, para cada membro, os repositórios públicos que ele próprio criou
   (users/<login>/repos?type=owner). Anote nome, tamanho e último push.
2. Clone cada um como bare numa pasta temporária e rode:
   gitleaks git --redact -c <regras-extras> -f json -r - <pasta>
   O gitleaks lê o histórico inteiro, não só a versão atual.
3. Para cada achado, registre repositório, arquivo, linha, regra,
   commit, data e autor. Repositório grande demais ou que não terminou
   vira "não varrido", nunca "limpo".
4. Separe o que é da empresa do que é pessoal ou de teste: vetor de
   teste de biblioteca, chave de exemplo e projeto de estudo antigo
   não pedem a mesma ação que uma credencial de produção.
5. Para cada segredo da empresa, diga onde ele ainda é usado hoje
   (código e variáveis de ambiente que você conseguir ler) e se a
   mesma credencial aparece em outros lugares.

Entregue uma tabela por achado: repositório, arquivo, desde quando,
de quem é o segredo, ainda em uso (sim, não ou não verificável) e
ação recomendada. Apague os clones ao final.
```

## Depois do resultado

- **Troque a credencial primeiro.** Deixar o repositório privado ou apagar o arquivo não invalida o que já foi copiado. Quem varre o GitHub pode ter pego antes.
- **Antes de trocar, veja onde ela é usada.** A mesma chave costuma estar em mais de um serviço. Trocar num lugar só derruba os outros.
- **Avise o dono do repositório em particular.** O objetivo é fechar a exposição, não expor a pessoa.
- **Repita sempre que houver push.** Uma varredura recorrente que só olha repositório com commit novo custa pouco e encurta o tempo de exposição.
