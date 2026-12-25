# Estudo de Caso — Redução de Custos com Serviços AWS

![AWS](https://img.shields.io/badge/AWS-S3%20%7C%20EC2%20%7C%20Lambda-FF9900?style=flat-square&logo=amazonaws&logoColor=white)
![Tipo](https://img.shields.io/badge/Tipo-Relatório%20de%20Arquitetura-1F6FEB?style=flat-square)

> *Nota: estudo de caso fictício desenvolvido como entrega de projeto prático na DIO (18/01/2026) por Demanxier Sampaio Rodrigues.*

## Contexto

**Empresa fictícia:** PharmaSG Distribuidora S.A. (hub farmacêutico)
**Objetivo:** reduzir custos imediatos trocando infraestrutura física fixa (*CapEx*) por despesas variáveis sob demanda (*OpEx*) na AWS, mantendo conformidade regulatória (ANVISA) e eliminando servidores ociosos.

## Arquitetura proposta

```mermaid
flowchart LR
    PARC["Farmácias e Laboratórios (EDI / XML)"] --> LAM["AWS Lambda (Serverless)"]
    LAM --> S3["Amazon S3 (Notas Fiscais / Logs)"]
    S3 -->|"Lifecycle Policy"| GLAC["S3 Glacier Deep Archive"]
    ERP["ERP / WMS"] --> EC2["Amazon EC2 + Auto Scaling"]
    EC2 --> S3
```

## As 3 etapas da migração

### Etapa 1 — Armazenamento e retenção legal (`Amazon S3` + `S3 Glacier Deep Archive`)
- **Cenário:** guarda obrigatória de terabytes de notas fiscais, canhotos digitalizados e logs de rastreabilidade de medicamentos por vários anos.
- **Ação:** migrar servidores de arquivos locais e fitas físicas para o Amazon S3 com *Lifecycle Policies* movendo documentos antigos automaticamente para o S3 Glacier Deep Archive.
- **Ganho:** elimina compra/manutenção de discos locais e reduz drasticamente o custo por GB arquivado.

### Etapa 2 — Computação elástica para ERP/WMS (`Amazon EC2` + `Auto Scaling`)
- **Cenário:** servidores locais ligados 24/7 com baixa carga à noite e gargalo nos picos de fechamento de mês.
- **Ação:** hospedar ERP/WMS em instâncias EC2 controladas por Auto Scaling.
- **Ganho:** escala horizontal apenas nos horários e datas de pico e reduz capacidade em madrugadas e fins de semana.

### Etapa 3 — Integração orientada a eventos (`AWS Lambda`)
- **Cenário:** recebimento esporádico de arquivos EDI e XMLs de parceiros em um servidor middleware ocioso a maior parte do dia.
- **Ação:** processar os arquivos sob demanda via funções AWS Lambda.
- **Ganho:** cobrança estrita por execução/milissegundo — sem custo quando não há tráfego.

## Conclusão e próximos passos

A combinação de **S3/Glacier**, **EC2 com Auto Scaling** e **Lambda** ataca os três principais centros de desperdício do cenário legado (armazenamento rígido, ociosidade de servidores 24/7 e middleware subutilizado). Como passo seguinte, vale avaliar *Spot Instances* para rotinas batch não críticas e *Savings Plans* para a carga base do ERP.

## Referências oficiais

- [Documentação Amazon S3](https://docs.aws.amazon.com/pt_br/AmazonS3/latest/userguide/Welcome.html)
- [Documentação Amazon EC2](https://docs.aws.amazon.com/pt_br/ec2/)
- [Documentação AWS Lambda](https://docs.aws.amazon.com/pt_br/lambda/)
