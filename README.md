# 🍷 Sommelier de Bolso

## Sobre o projeto

O **Sommelier de Bolso** é um cardápio digital para bares e restaurantes que usa **IA generativa** para sugerir harmonizações de sabores a partir do próprio cardápio. A cada item escolhido, o cliente recebe a **sugestão da casa**: o item que mais combina com o pedido, com uma frase curta explicando o porquê. Ele continua livre para escolher qualquer outro item.

Cada item também mostra um aviso de **possíveis alérgenos**, que vem de um cadastro fixo e não é decidido pela IA.

> Projeto de portfólio (AWS re/Start). O estabelecimento e o cardápio são fictícios.

## Arquitetura proposta ☁️

```mermaid
flowchart LR
    C(["👤 Cliente<br/>cardápio no celular"])

    subgraph FRONT["🌐 Front-end"]
        CF["Amazon CloudFront"]
        S3["Amazon S3<br/>cardápio web"]
    end

    subgraph BACK["⚙️ Back-end serverless"]
        APIGW["Amazon API Gateway"]
        LAMBDA["AWS Lambda · Python<br/>regras do pedido, validação<br/>e reserva por regras"]
    end

    subgraph DADOS["🧠 Dados e IA"]
        DDB[("Amazon DynamoDB<br/>itens, perfis, alérgenos<br/>e disponibilidade")]
        BR["Amazon Bedrock<br/>harmonização e justificativa"]
    end

    CW["📊 Amazon CloudWatch<br/>logs e métricas"]

    C -->|"1. abre o cardápio"| CF
    CF --> S3
    C -->|"2. escolhe um item"| APIGW
    APIGW --> LAMBDA
    LAMBDA -->|"3. lê cardápio e alérgenos"| DDB
    LAMBDA -->|"4. pede a sugestão"| BR
    LAMBDA -.->|"logs"| CW
```

### Como uma sugestão é gerada

1. O cliente abre o cardápio, entregue pelo CloudFront a partir do S3.
2. Ao escolher um item, o front-end chama a API.
3. A Lambda lê no DynamoDB o cardápio, os perfis de sabor, os alérgenos e a disponibilidade.
4. A Lambda envia ao Bedrock o cardápio e o pedido atual e recebe a sugestão com a justificativa.
5. A Lambda **valida a resposta** (o item precisa existir, estar disponível e não estar no pedido). Se for inválida, usa as regras de harmonização cadastradas como reserva.
6. A sugestão volta ao cliente, junto com o aviso de alérgenos do item.

| Serviço | Função |
|---|---|
| **S3 + CloudFront** | Hospedam e entregam o cardápio web |
| **API Gateway** | Recebe as requisições do cardápio |
| **Lambda (Python)** | Aplica as regras do pedido, chama a IA e valida a resposta |
| **Amazon Bedrock** | Gera a sugestão e a justificativa, usando o cardápio como contexto |
| **DynamoDB** | Guarda itens, perfis de sabor, alérgenos e disponibilidade |
| **CloudWatch** | Registra logs e métricas |

## Status

Protótipo em **Python no terminal**, ainda sem os serviços da AWS e sem a chamada à IA. A arquitetura acima é uma **proposta** e ainda não está implantada.
