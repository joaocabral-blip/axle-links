<!-- regra-joao-autonomia v2 -->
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

## Vale pra qualquer tarefa, qualquer ferramenta
Site, app, banco, deploy, ClickUp, Stripe, e-mail, planilha, design, automação: a regra é a mesma.
Se a sessão tem a ferramenta, faz até o fim. Se não tem (conector, CLI, login, arquivo que só
existe no Mac), faz tudo o que dá, faz commit e push pro GitHub, para ali e escreve no resumo
final "pronto pra rodar no Mac: <o que falta>". A sessão local no Mac do João tem os conectores
ligados e termina o trabalho. O João só entra nas travas duras acima.

## Antes de acabar a sessão na nuvem
Todo arquivo que só existe aqui (código, SQL, zip) vai pro GitHub. A máquina da nuvem é apagada.
