# Arquitetura

```
voz → texto → IA interpreta → código calcula → resposta no WhatsApp (texto, áudio ou PDF)
                                             → painel no site (opcional)
```

1. **Voz → texto:** a empreendedora manda áudio ou mensagem; o áudio vira texto (pt-BR).
2. **IA interpreta:** a frase vira um JSON: lançamento (tipo, valor, descrição, meio, cliente), pedido de resumo (casa ou negócio, período, áudio ou PDF) ou pedido do link do painel.
3. **Régia pergunta o que faltar:** todo lançamento pergunta "casa ou negócio?"; todo resumo pergunta casa ou negócio, o período e o formato.
4. **Código calcula:** todas as contas (entrou, saiu, sobrou, resumos e extrato por mês) são feitas por código, nunca pela IA.
5. **Saídas:** no WhatsApp, resumo em áudio ou PDF e recibo da venda em dinheiro. No site (opcional, aberto pelo link que a Régia manda), o mesmo painel, resumo e PDF. Os dois canais funcionam de forma independente.

Sem IA, voz ou microfone, regras simples continuam interpretando as frases (modo de reserva).

Hoje, a interface simula o WhatsApp. Próximo passo: WhatsApp Cloud API.
