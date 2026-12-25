# Consulta à Cerebro • Teca

Use sempre que o usuário fizer uma pergunta que possa ser respondida pelas notas. Objetivo: responder com base no que já foi aprendido, sem inventar.

## Passos

1. `overview` → veja pastas, hubs e tags (ou `recall` com o tema para receber as notas relevantes resumidas).
2. `search` com termos específicos; use filtros como `tag:regra` ou `path:Estudos` se necessário.
3. `read_note` só nas notas relevantes; use `section` e `max_chars` para economizar.
4. Se precisar de contexto do grafo, use `get_backlinks` e `neighbors`.
5. Responda citando `[[Nota]]` e a seção usada.
6. Se as notas não tiverem a resposta, diga **"não encontrei nas suas notas"** e pergunte se pode pesquisar na web ou registrar a informação.

## Exemplo de resposta

> "Segundo [[Nota X]], seção Conceitos-chave: ... (fonte: ...). Não encontrei nas suas notas detalhes sobre Y; posso pesquisar na web."

## Critérios de qualidade

- Não use como fonte notas que não foram lidas.
- Diferencie fato registrado de inferência.
- Se duas notas conflitarem, mostre o conflito com as datas e fontes de cada uma.

## Erros a evitar

- Responder sem chamar nenhuma ferramenta.
- Citar nota que não foi lida.
- Preencher lacunas com suposições.
