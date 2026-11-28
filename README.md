# 🍷 Sommelier de Bolso

Cardápio digital para bares e restaurantes que usa **IA generativa** para sugerir harmonizações de sabores a partir do próprio cardápio. A cada item escolhido, o cliente recebe a **sugestão da casa** (o item que mais combina, com uma frase explicando o porquê) e continua livre para escolher qualquer outro item. Cada item também mostra um aviso de **possíveis alérgenos**, vindo de um cadastro fixo e não decidido pela IA.

> Projeto de portfólio (AWS re/Start). O estabelecimento e o cardápio são fictícios.

## 🏗️ Arquitetura Proposta (Serverless na AWS)

> A arquitetura abaixo é uma **proposta** e ainda não está implantada.

```
[Cliente no cardápio digital (celular)]
       │ (1. Escolhe um item do cardápio)
       ▼
[Amazon API Gateway] ──▶ [AWS Lambda (Python)]
                                │
                                ▼ (2. Consulta cardápio, perfis de sabor e alérgenos)
                         [Amazon DynamoDB]
                                │
                                ▼ (3. Pede a harmonização, com o cardápio como contexto)
                         [Amazon Bedrock]
                                │
                                ▼ (4. Valida a resposta; se inválida, usa as regras de reserva)
[Cliente no cardápio digital] ◀── [AWS Lambda / API Gateway]
                                   (5. Sugestão da casa + aviso de alérgenos)
```

- **Amazon S3 + CloudFront:** hospedagem e entrega do cardápio web.
- **Amazon DynamoDB:** armazenamento de itens, perfis de sabor, alérgenos e disponibilidade.
- **Amazon Bedrock:** geração da sugestão e da justificativa, usando o cardápio como contexto.
- **AWS Lambda & API Gateway:** integração serverless em Python entre o cardápio e o modelo de IA, com validação da resposta.
- **Amazon CloudWatch:** monitoramento de logs, latência e disponibilidade.

## 💻 Protótipo Funcional em Python

Para validar a lógica do pedido, da sugestão e dos alérgenos antes da implantação na nuvem, foi desenvolvido um protótipo local em Python, sem dependências externas. Nele, a etapa de IA é simulada por uma tabela de 50 harmonizações cadastradas, que na arquitetura final continua como reserva.

**Funcionalidades implementadas:**
- **Cardápio na tela inicial:** os itens aparecem por categoria, escolhidos por número (os códigos internos ficam ocultos).
- **Sugestão da casa:** após cada item, mostra o perfil de sabor e uma frase explicando a harmonização. A sugestão considera o pedido inteiro e vale nos dois sentidos (comida → bebida e bebida → comida).
- **Cliente livre:** a sugestão nunca é obrigatória, e o cliente pode escolher qualquer item a qualquer momento.
- **Aviso de possíveis alérgenos:** o ícone **ⓘ** ao lado do nome indica itens com alérgenos. O comando `I` + número (ex.: `I5`) abre o aviso com cada alérgeno e sua origem.
- **Validação da sugestão:** só são sugeridos itens existentes, disponíveis e ainda não pedidos.
- **Pedido:** itens indisponíveis ocultos, remoção de itens e finalização com confirmação. Preços e total são opcionais.
- **Testes automatizados** das regras de sugestão, dos alérgenos e do pedido.

**Comandos no terminal:** `número` (pedir), `I`+número (alérgenos), `M` (cardápio), `P` (pedido), `R` (remover), `F` (finalizar).

## 🚀 Como Executar Localmente

1. Clone este repositório:

```bash
git clone https://github.com/Marieligois/cardapio-sommelier-ia.git
cd cardapio-sommelier-ia
```

2. Execute o script em Python (requer Python 3.7+):

```bash
python sommelier.py
```

3. Para rodar os testes:

```bash
python -m unittest test_sommelier -v
```

## Autor:

Desenvolvido por **Marieli Góis** — Estudante de Cloud Computing (AWS re/Start). 
