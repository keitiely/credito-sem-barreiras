# Régia — Crédito sem Barreiras

> **Hackathon Conectadas · Desafio 1 (Crédito)** · Equipe **Tech Winx**

Assistente financeira no WhatsApp que ajuda mulheres empreendedoras chefes de família a separar contas de casa e do negócio, criar hábito financeiro e gerar um **Extrato do Negócio** na linguagem que bancos e cooperativas analisam para conceder crédito justo.

## O Problema

Empreendedoras chefes de família misturam o dinheiro da casa com o do negócio e não registram o que vendem e gastam. Sem histórico, não provam que são boas pagadoras e acabam com o crédito negado ou caro.

- **10,4 milhões** de mulheres donas de negócio no Brasil (Sebrae/IBGE, 2025) e **81%** sem reserva de emergência (Serasa, 2026).
    
- **61%** dos pequenos negócios pagam despesas da empresa na conta pessoal (Sebrae, 2025) e **67%** dos MEIs que tentaram crédito foram negados (Sebrae/FGV, 2025).
    
- O rotativo do cartão chegou a **428% a.a.** (BC, mar/2026), mas a inadimplência no Fampe Mulher é de apenas **0,06%** — quando o crédito chega, elas pagam em dia.
    

## A Solução: Régia

Atua no **WhatsApp** — principal canal de vendas de **8 em cada 10** pequenos negócios (Sebrae, 2026):

1. **Fala:** no fim do dia, a empreendedora envia áudio, texto ou foto com vendas e gastos.
    
2. **Confirma:** a IA separa **Casa × Negócio** e a forma de pagamento (Pix, dinheiro, débito ou crédito), confirma dúvidas com botões e responde em linguagem simples.
    
3. **Prepara:** envia resumos, lembretes de contas (DAS e boletos), missões semanais (meta: 4 dias/semana), **Termômetro de Prontidão** e cálculo de **quanto cabe de parcela**.
    
4. **Prova:** gera o **Extrato do Negócio em PDF** e oferece página web de consulta sem senha (via link seguro).
    

> **Diferencial:** enquanto planilhas exigem controle manual e apps como Porquim IA e Pierre focam em finanças pessoais, a Régia separa casa × negócio por áudio, funciona sem exigir vínculo bancário no início e prepara a empreendedora para o crédito.

## Como Abrir e Testar

Este repositório contém a **demo e o protótipo navegável** do hackathon, rodando direto no navegador (sem instalação):

- **Demo interativa:** abra `demo/index.html` _(use o **Google Chrome** para falar pelo microfone)_.
    
- **Vídeo da demo (30s):** abra `prototipo/index.html`.
    
- **Arquivo do vídeo:** `prototipo/regia-demo.mp4`.
    

> _Demonstração com dados fictícios baseados na persona Josiane._

```
credito-sem-barreiras/
├── demo/index.html                 # Demo interativa (com microfone no Chrome)
├── docs/
│   ├── arquitetura.md              # Arquitetura técnica prevista
│   ├── persona.png                 # Persona Josiane
│   └── prototipo.png               # Prévia visual do protótipo
├── prototipo/
│   ├── index.html                  # Página do vídeo da demo
│   └── regia-demo.mp4              # Vídeo da demo (30s)
└── README.md
```

## Arquitetura, Viabilidade e Próximos Passos

- **Arquitetura prevista:** WhatsApp Cloud API (oficial da Meta), transcrição de áudio, LLM leve apenas para interpretação e linguagem simples, **cálculos em código determinístico** (a IA não faz contas), automação com n8n, PostgreSQL/Supabase e gerador de PDF (Fase 2: Open Finance via parceira regulada). Detalhes em [`docs/arquitetura.md`](docs/arquitetura.md "null").
    
- **Sustentação:** modelo **freemium** (1º mês grátis completo, seguido de assinatura mensal).
    
- **Próximos passos:** 1) conectar à WhatsApp Cloud API, n8n e banco; 2) teste piloto com 5 a 10 empreendedoras; 3) validar o Extrato do Negócio com uma cooperativa de crédito.
    

## Uso de IA

- **No projeto:** Gemini Pro no refinamento da documentação, do protótipo visual e da demo.
    
- **No produto (previsto):** IA leve apenas para entender mensagens/áudios e explicar números; cálculos rodam em código determinístico.
    

## Entregas e Equipe

- **Protótipo e código:** este repositório (`demo/` e `prototipo/`)
    
- **Pitch (slides):** [Visualizar no Canva](https://canva.link/26vks7v1xppfs78 "null")

- **Persona (Figma):** [Visualizar no Figma](https://www.figma.com/design/HXctjMUqNh43bpd7nfNflF/Tech-winx---Hackaton?node-id=120-566&t=0hNu25Jt6gyl8Am8-4 "null")

- **Persona (Figma):** [Visualizar no Figma](https://www.figma.com/design/HXctjMUqNh43bpd7nfNflF/Tech-winx---Hackaton?node-id=120-566&t=0hNu25Jt6gyl8Am8-4 "null")
    
- **Documentação técnica:** [`docs/arquitetura.md`](docs/arquitetura.md "null")
    

**Equipe Tech Winx:** Ana Clara Caldeira · Ana Karoline Medeiros · Keitiely Viana · Késia Viana · Luciana Liebl