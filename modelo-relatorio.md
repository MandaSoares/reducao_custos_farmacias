# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS  
**Empresa:** Farma Vida  
**Responsável:** Amanda Silva Soares  

## Introdução  
Este relatório apresenta o processo de implementação de serviços AWS na empresa **Farma Vida**, realizado por **Amanda Silva Soares**.  
O objetivo principal foi selecionar três serviços estratégicos da AWS para reduzir custos operacionais, aumentar a eficiência no armazenamento e garantir a segurança dos dados sensíveis da rede de farmácias.  

## Descrição do Projeto  
O projeto foi dividido em três etapas, cada uma voltada para otimizar uma área crítica de custos da empresa.

### Etapa 1: **AWS Savings Plans**  
- **Objetivo:** reduzir custos com computação em workloads previsíveis.  
- **Implementação:** aplicação do plano para workloads de banco de dados de estoque e sistemas de ERP utilizados diariamente.  
- **Benefício:** descontos de até **72%** comparados ao uso sob demanda, garantindo estabilidade no orçamento de TI.  

### Etapa 2: **Amazon S3 Intelligent-Tiering**  
- **Objetivo:** otimizar os custos de armazenamento de dados.  
- **Implementação:** migração de registros de clientes, notas fiscais digitalizadas e relatórios de auditoria para o S3 com camadas de acesso automático.  
- **Benefício:** economia de até **40%** ao mover automaticamente dados pouco acessados para classes de menor custo, sem necessidade de gerenciamento manual.  

### Etapa 3: **AWS Trusted Advisor**  
- **Objetivo:** monitorar recursos para eliminar desperdícios e reforçar boas práticas de segurança.  
- **Implementação:** configuração de alertas para detectar volumes EBS não utilizados, instâncias EC2 ociosas e regras de segurança expostas.  
- **Benefício:** prevenção de custos desnecessários, aumento da segurança e conformidade com normas do setor farmacêutico.  

## Conclusão  
A implementação das soluções AWS na **Farma Vida** resultou em:  

- **Redução de até 72%** em custos de computação com **Savings Plans**.  
- **Economia de até 40%** em armazenamento com **S3 Intelligent-Tiering**.  
- **Otimização contínua** de recursos e maior governança através do **Trusted Advisor**.  

Essas medidas fortalecem a estratégia da empresa para manter a competitividade no setor farmacêutico, permitindo que recursos economizados sejam direcionados para inovação e expansão.  
Recomenda-se a continuidade do monitoramento via Trusted Advisor e a avaliação de novos serviços AWS para ampliar ainda mais a eficiência.  

**Assinatura do Responsável pelo Projeto:**  Amanda Silva Soares
