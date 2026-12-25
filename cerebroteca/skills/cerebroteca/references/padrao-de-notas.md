# Padrão de notas

Todas as notas seguem este padrão para serem fáceis de consultar e conectar.

## Estrutura

- Título H1 claro e específico (igual ou muito próximo do nome do arquivo).
- Resumo de 1 a 3 linhas no topo.
- Seções curtas (H2): Contexto, Conceitos-chave, Explicação, Exemplos, Erros comuns, Perguntas de revisão, Ligações, Fontes.
- No fim: tags (`#estudo`, `#skill`, `#regra`, `#few-shot`...) e data.

## Convenções

- Um assunto principal por nota; se crescer, divida e ligue as partes.
- Pastas: `Estudos/` para conteúdo, `Skills/` para procedimentos, `Rules/` para regras, `Manual/` para documentação.
- Caminho nas ferramentas sem `.md`: ex. `Estudos/Computacao Quantica`.
- Links `[[Nome da Nota]]`; não crie links para notas inexistentes sem marcar como "sugerida".
- Fontes sempre que houver afirmações externas, sem fontes inventadas. Sem fonte, escreva "fonte: conversa com o usuário" ou "sem fonte verificada".
- Prefira bullets e frases curtas.

## Template da nota de estudo

```markdown
# <Título descritivo>

**Resumo:** uma a três linhas explicando a ideia central.

## Contexto
Por que isso importa / onde se encaixa.

## Conceitos-chave
- Conceito 1: definição curta.
- Conceito 2: definição curta.

## Explicação
Explicação em parágrafos curtos, com exemplos se possível.

## Exemplos
- ...

## Erros comuns
- ...

## Perguntas de revisão
1. ...
2. ...

## Ligações
- [[Nota relacionada]]

## Fontes
- Fonte (URL ou "conversa com o usuário"), AAAA-MM-DD, confiança alta/média/baixa.

#estudo #<tema>
```
