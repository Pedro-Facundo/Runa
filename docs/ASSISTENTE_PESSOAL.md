# Runa como assistente pessoal

Frente ativa da Runa para usuários comuns, ao lado da [assistente técnica para laboratórios](ASSISTENTE_LABORATORIO.md). As duas usam a mesma base.

## O que faz

- **Conversa em linguagem natural**, inclusive pelo WhatsApp, com texto, áudio e imagem.
- **Agenda, tarefas e lembretes** organizados a partir da conversa.
- **Automações autorizadas**: só executa o que a pessoa permitiu, e as regras de permissão são determinísticas, fora do modelo.
- **Memória persistente**: lembra preferências e contexto entre conversas, com recuperação por significado.
- **Registro rastreável**: cada ação executada fica registrada, com o que foi pedido e o que foi feito.

## Exemplo (inventado)

> **Pessoa:** me lembra de renovar o seguro do carro na sexta às 9h
> **Runa:** Combinado: lembrete na sexta, 9h, "renovar o seguro do carro".

> **Pessoa:** apaga todos os meus lembretes
> **Runa:** Essa ação apaga 12 lembretes e precisa da sua confirmação. Confirma?

## Mais detalhes

- [Arquitetura da base](ARCHITECTURE.md)
- [Memória persistente](MEMORY_ARCHITECTURE.md)
- [Visão](VISION.md) e [direção](ROADMAP.md)

Fluxos, instruções dos modelos, dados e infraestrutura permanecem privados.
