# Exemplos

## Retomar a Cerebro • Teca

Chame `resume_session` com `{"project":"cerebroteca","limit":1}`. Confirme o estado atual no projeto antes de executar tarefas do checkpoint.

## Registrar uma decisão

Envie a `remember` apenas fatos confirmados. Exemplo de argumentos para uma escolha comunicada pelo usuário.

```json
{"type":"decision","title":"Linguagem do backend","project":"cerebroteca","key":"backend.language","source":"user","confidence":"high","content":"Manter o backend em Go."}
```

Se a resposta for `REVIEW`, explique que a proposta aguarda aprovação no painel Memória.

## Selecionar contexto

```json
{"query":"arquitetura do backend","project":"cerebroteca","include":["decision","knowledge","rule"],"max_tokens":1500}
```
