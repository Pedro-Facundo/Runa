# Runa: assistente no WhatsApp, com duas frentes

A Runa é uma só base (identidade, autorização, memória e rastreabilidade) usada em duas frentes que seguem ativas:

| Frente | Para quem | O que faz |
| --- | --- | --- |
| **Assistente técnica para laboratórios** | equipes de laboratório | dúvidas técnicas com fonte citada e passagem de controles de qualidade |
| **Assistente pessoal** | usuários comuns | agenda, tarefas, lembretes e automações autorizadas, com memória persistente ([`docs/ASSISTENTE_PESSOAL.md`](docs/ASSISTENTE_PESSOAL.md)) |

## Frente 1: assistente técnica para laboratórios

A Runa tira dúvidas técnicas de quem trabalha no laboratório, direto no WhatsApp. Ela consulta manuais de fabricantes, POPs e tabelas de valores críticos, guia passo a passo a passagem de controles de qualidade nos equipamentos, cita a fonte de cada resposta e diz "não encontrei" quando o material não cobre a pergunta.

> *Runa is a WhatsApp assistant with two active fronts built on one base: a personal assistant for everyday users and a technical assistant for clinical laboratories. As a laboratory assistant it it answers from manufacturer manuals, standard operating procedures and critical-value tables, walks users through quality-control runs, cites its sources and says when the material does not cover a question. This public repository is the sanitized presentation layer; production workflows, knowledge base and configuration are private.*

### O que ela faz

- **Dúvidas técnicas** respondidas a partir de manuais de fabricantes, POPs e tabelas de valores críticos.
- **Passagem de controles de qualidade** guiada passo a passo, um passo por vez, conforme o equipamento.
- **Fonte citada** em cada resposta: documento e trecho de onde a informação saiu.
- **"Não encontrei"** quando o material disponível não cobre a pergunta, em vez de completar por suposição.
- **Busca combinada** por palavra-chave (códigos, siglas, nomes exatos) e por significado (perguntas em linguagem comum).

Feita com n8n, APIs e uma base de conhecimento própria.

### Arquitetura conceitual

```mermaid
flowchart TD
    U[Pessoa no laboratório] --> W[WhatsApp]
    W --> N[Fluxos no n8n]
    N --> I{Tipo de pedido}
    I -->|Dúvida técnica| B[Busca combinada]
    I -->|Controle de qualidade| G[Roteiro passo a passo]
    K[(Base de conhecimento<br/>manuais, POPs, valores críticos)] --> B
    K --> G
    B --> S{O material cobre?}
    S -->|Sim| R[Resposta com fonte citada]
    S -->|Não| X[Não encontrei]
    G --> R
    R --> W
    X --> W
```

Detalhes do fluxo e exemplos de conversa em [`docs/ASSISTENTE_LABORATORIO.md`](docs/ASSISTENTE_LABORATORIO.md).

## Princípios

- **Fonte antes da resposta.** Sem trecho que sustente, não há afirmação.
- **A IA interpreta, não decide permissão.** Autorização fica em regras determinísticas.
- **Autorização antes de relevância.** A busca só alcança o que a pessoa pode consultar.
- **Apoio, não substituição.** A Runa não substitui o manual, o POP vigente nem a responsabilidade técnica do laboratório.

## Base do projeto

## Frente 2: assistente pessoal

Para usuários comuns, a Runa conversa em linguagem natural (inclusive pelo WhatsApp), cuida de agenda, tarefas e lembretes e executa automações autorizadas, com memória persistente e registro rastreável de cada ação. Resumo em [`docs/ASSISTENTE_PESSOAL.md`](docs/ASSISTENTE_PESSOAL.md).

## Base comum

As duas frentes usam a mesma base de identidade, autorização, memória e rastreabilidade, documentada aqui:

- [`docs/VISION.md`](docs/VISION.md): visão de longo prazo;
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md): arquitetura da base;
- [`docs/MEMORY_ARCHITECTURE.md`](docs/MEMORY_ARCHITECTURE.md): memória persistente e recuperação semântica;
- [`docs/STATUS.md`](docs/STATUS.md): marcos públicos da base;
- [`docs/ROADMAP.md`](docs/ROADMAP.md): direção de desenvolvimento;
- [`docs/REFERENCES.md`](docs/REFERENCES.md): referências técnicas externas.

## O que não está aqui

Este repositório é apresentação e documentação. Fluxos completos, instruções dos modelos, documentos da base de conhecimento, conversas, configurações e infraestrutura permanecem privados. Todos os exemplos são inventados.

Comentários sobre arquitetura e segurança podem ir em [Issues](../../issues). Mais em [`SECURITY.md`](SECURITY.md).

## Direitos autorais

**Copyright © 2026 Pedro Facundo. Todos os direitos reservados.** A visibilidade pública não concede autorização para copiar, redistribuir ou explorar comercialmente este material. Veja [`NOTICE.md`](NOTICE.md).
