OBS: Documento fictício para entrega de projeto realizado na DIO.


# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 18/01/2026
Empresa: PharmaSG Distribuidora S.A. 
Responsável: Demanxier Sampaio Rodrigues

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa PharmaSG Distribuidora S.A., realizado por Demanxier S. Rodrigues. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar a diminuição de custos imediatos, migrando a infraestrutura física (CapEx) para despesas operacionais variáveis (OpEx) e otimizando a comunicação entre os parceiros do hub.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos focados na substituição de hardware legado e otimização de processamento de dados. A seguir, serão descritas as etapas do projeto:

Etapa 1: Migração de Armazenamento e Backups
- Amazon S3 (Simple Storage Service) com S3 Glacier
- Armazenamento de objetos escalável e de baixo custo (Storage & Archiving).
- Como um hub farmacêutico, a empresa precisa armazenar terabytes de notas fiscais, canhotos de entrega digitalizados e logs de rastreabilidade de medicamentos por anos devido a regulações da ANVISA.

    - Ação: Substituir os servidores de arquivos locais e fitas de backup físicos pelo Amazon S3.

    - Vantagem de Custo: Utilização de Lifecycle Policies para mover dados antigos automaticamente para o S3 Glacier Deep Archive, que custa uma fração do preço do armazenamento comum, eliminando a compra de novos HDs físicos e manutenção de hardware de armazenamento.

Etapa 2: Flexibilidade de Computação para o ERP/WMS
- Amazon EC2 (Elastic Compute Cloud) com Auto Scaling
- Capacidade de computação redimensionável (Compute).
- O sistema de gestão de armazém (WMS) e o ERP da empresa rodam atualmente em servidores físicos que precisam estar ligados 24/7, mesmo com baixa demanda à noite, e sofrem lentidão no fechamento do mês.

    - Ação: Hospedar as aplicações em instâncias EC2.

    - Vantagem de Custo: Implementar o Auto Scaling, que adiciona servidores automaticamente durante picos de pedidos (fechamento de mês) e desliga servidores durante a madrugada/fins de semana. Isso garante que a empresa pague apenas pela computação que está efetivamente utilizando, ao invés de manter uma infraestrutura ociosa cara.

Etapa 3: Integração de Parceiros sem Servidor (Serverless)
- AWS Lambda
- Computação sem servidor orientada a eventos (Serverless Integration).
- O Hub se comunica com várias farmácias e laboratórios para troca de arquivos EDI e XMLs de pedidos. Manter um servidor de integração ligado o tempo todo esperando esses arquivos gera custo desnecessário.

    - Ação: Utilizar funções AWS Lambda para processar os arquivos de pedidos assim que eles chegam.

    - Vantagem de Custo: Com o Lambda, não há cobrança por tempo ocioso. A empresa paga apenas pelos milissegundos que o código leva para processar o pedido. Se nenhum pedido chegar em uma hora, o custo é zero, gerando uma economia massiva comparada a manter servidores de middleware tradicionais ligados.



## Conclusão
A implementação de ferramentas na empresa PharmaHub Distribuidora S.A. tem como esperado a redução drástica de custos com manutenção de hardware físico (ar-condicionado, energia, suporte técnico) e a eliminação de capacidade ociosa de servidores, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias, como o uso de Spot Instances, que possam melhorar ainda mais os processos da empresa.

## Anexos

- https://docs.aws.amazon.com/pt_br/AmazonS3/latest/userguide/Welcome.html
- https://docs.aws.amazon.com/pt_br/ec2/
- https://docs.aws.amazon.com/pt_br/lambda/?icmpid=docs_homepage_featuredsvcs

Assinatura do Responsável pelo Projeto:

Demanxier Sampaio Rodrigues
