# Assistente técnica para laboratórios: fluxo e exemplos

Documento conceitual. Equipamentos, documentos, trechos e valores abaixo são **inventados** e não servem como orientação técnica.

## Base de conhecimento

| Tipo de material | Para que é usado |
| --- | --- |
| Manual de fabricante | operação, manutenção, mensagens de erro |
| POP | como o procedimento é feito na rotina |
| Tabela de valores críticos | limites que exigem ação e comunicação |

Cada documento é dividido em trechos que guardam título, versão, seção e página. É isso que permite citar a fonte.

## Fluxo de uma dúvida técnica

```mermaid
sequenceDiagram
    participant P as Pessoa
    participant R as Runa (n8n)
    participant B as Base de conhecimento
    P->>R: pergunta no WhatsApp
    R->>B: busca por palavra-chave
    R->>B: busca por significado
    B-->>R: trechos candidatos
    R->>R: junta, ordena e verifica a cobertura
    alt há trecho que sustenta
        R-->>P: resposta com documento, seção e página
    else material não cobre
        R-->>P: "não encontrei"
    end
```

A busca por palavra-chave acerta códigos e siglas exatos. A busca por significado acerta perguntas feitas com outras palavras. As duas listas são combinadas antes da resposta.

## Exemplos inventados

**Dúvida com fonte**

> **Pessoa:** o que significa o erro E-07 no Analisador Modelo X1?
>
> **Runa:** E-07 indica volume insuficiente de diluente. Confira o nível do frasco, substitua se preciso e execute a rotina de preenchimento.
> *Fonte: Manual do Analisador Modelo X1 (fictício), seção 8.2, p. 41.*

**Fora do material**

> **Pessoa:** posso usar o reagente de outro fabricante no X1?
>
> **Runa:** não encontrei essa informação no material que tenho. Vale confirmar com o responsável técnico ou com o fabricante.

**Passagem de controle de qualidade**

> **Pessoa:** quero passar o controle no X1.
>
> **Runa:** passo 1 de 4: retire os frascos de controle da refrigeração e aguarde o tempo indicado na bula. Responda "ok" para continuar.
>
> **Pessoa:** ok
>
> **Runa:** passo 2 de 4: homogeneíze por inversão suave, sem formar espuma. Confira lote e validade.
> *Fonte: POP de controle interno (fictício), item 3.*

```mermaid
stateDiagram-v2
    [*] --> Equipamento: pede para passar controle
    Equipamento --> Passo: roteiro encontrado
    Equipamento --> [*]: não encontrei roteiro
    Passo --> Passo: confirmação da pessoa
    Passo --> [*]: último passo ou cancelamento
```

## Limites

A Runa apoia a rotina; não libera resultado, não altera equipamento e não substitui o POP vigente nem a decisão do responsável técnico.
