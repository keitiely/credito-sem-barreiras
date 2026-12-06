# Arquitetura

```
voz → texto → IA interpreta → código calcula → painel, resumo em voz e extrato
```

1. **Voz → texto:** a empreendedora fala e o áudio vira texto (pt-BR). Também dá para digitar.
2. **IA interpreta:** a frase vira um JSON com tipo, valor, descrição, meio, destino (negócio, casa ou dúvida) e cliente. Se for dúvida, a assistente pergunta.
3. **Código calcula:** todas as contas (entrou, saiu, sobrou, casa e extrato por mês) são feitas por código, nunca pela IA.
4. **Saídas:** painel do dia, resumo falado e Extrato do Negócio em PDF.

Sem IA, voz ou microfone, regras simples continuam interpretando as frases (modo de reserva).

Hoje, a interface simula o WhatsApp. Próximo passo: WhatsApp Cloud API.
