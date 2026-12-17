# Instruções para agentes (Codex, ChatGPT e outros)

As regras deste repositório estão no `CLAUDE.md`. Leia e siga o `CLAUDE.md` inteiro antes de qualquer mudança: ele vale para qualquer agente, não só para o Claude. Se este arquivo e o `CLAUDE.md` discordarem, vale o `CLAUDE.md`.

## Regras gerais

- Trabalhe numa branch própria e abra Pull Request para o Gabriel revisar. Nunca faça commit direto na `main`, push forçado, merge ou deploy.
- Rode as verificações do projeto (abaixo) antes de abrir o PR. PR com verificação falhando não sai: descreva o problema no PR.
- Nunca leia, grave ou peça segredos, chaves, tokens ou senhas.
- Não invente números, resultados, clientes ou textos de marketing. Todo número precisa de fonte.
- Fale com o Gabriel em português.

## Verificações

```
npm ci
npm run lint
npm run format:check
npm test
npm run build
```

## Lembretes deste projeto

- O `CLAUDE.md` é a especificação e a fonte de verdade.
- Inegociável: tudo roda no navegador, sem backend, sem chave de API, sem CDN externa e só com bibliotecas de licença permissiva (MIT, Apache-2.0, ISC, BSD).
- Toda fórmula nova precisa de teste e de entrada na aba Metodologia.
- `README.md` (inglês) e `README.pt-BR.md` (português) mudam juntos.
