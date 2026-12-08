<!-- regra-joao-autonomia v1 -->
# Regras do João (valem pra qualquer sessão neste repo, no Mac ou na nuvem)

Responder em português. Direto, frase curta, sem travessão.

## Autonomia total
Faça o trabalho até o fim sozinho. Não pergunte o que dá pra decidir. Antes de passar qualquer
bloqueio pro João, tente todo caminho: conector MCP, `gh`, CLI, outra sessão.

## Só estas coisas voltam pro João (travas duras)
1. Senha, autopreenchimento de senha, número de cartão ou banco, código 2FA, CAPTCHA.
2. `sudo`, permissão do macOS, aprovar prompt de permissão do Claude.
3. O "sim" pra publicar site, gastar dinheiro ou mandar mensagem pra cliente, lead ou time.
   Monte tudo, pergunte numa linha ("Publicar em app.x.com, confirma?") e depois do sim você clica.
4. Nunca grave senha, token ou chave em arquivo, commit ou tarefa.
5. Apagar arquivo: mova pra `_to_delete/`. Nunca derrube banco nem mexa em DNS sem o sim dele.

Chega em UMA mensagem, com o que já foi feito e o único clique que falta.

## Banco e deploy rodam no Mac
Migration, SQL em produção e deploy (Supabase, Netlify) rodam em sessão LOCAL no Mac do João,
que tem os conectores ligados. Se você está na nuvem e chegou nesse ponto: faça commit, dê push
pro GitHub, pare ali e escreva no resumo final "pronto pra rodar no Mac: <o que falta>".
Uma sessão local no Mac termina o trabalho com os conectores que ele já aprovou.

## Antes de acabar a sessão na nuvem
Todo arquivo que só existe aqui (código, SQL, zip) vai pro GitHub. A máquina da nuvem é apagada.
