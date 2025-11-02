# Workflows Automatizados com AWS Step Functions

Projeto desenvolvido durante o curso **Computação em Nuvem com AWS** da **DIO (Digital Innovation One)** em parceria com o **Santander Code Girls - 2025**.

---

## Sobre o Projeto

Este projeto teve como objetivo compreender e aplicar **workflows automatizados utilizando o AWS Step Functions**

Durante o estudo, foi demonstrado como **integrar diferentes serviços AWS** — como Lambda, S3, DynamoDB, e API Gateway — dentro de uma **máquina de estados**, controlando o fluxo de execução, decisões condicionais e tratamento de erros.

---

## O que é o AWS Step Functions

O **AWS Step Functions** é um serviço de **fluxo de trabalho visual** que ajuda desenvolvedores a usar os serviços da AWS para criar **aplicações distribuídas**, **automatizar processos**, **orquestrar microsserviços** e **criar pipelines de dados e machine learning (ML)**.

Com ele, é possível definir o comportamento de uma aplicação em etapas (steps), cada uma representando uma ação, decisão ou integração com outro serviço AWS.

---

## Anotações e Insights

Durante o desenvolvimento e estudo, alguns aprendizados importantes foram:

- 🔸 **Desacoplamento de processos:** cada função Lambda executa uma responsabilidade isolada, o que torna o sistema mais modular e fácil de manter.  
- 🔸 **Visão clara do fluxo:** a interface visual do Step Functions ajuda a entender e depurar o caminho de execução.  
- 🔸 **Resiliência:** o Step Functions trata automaticamente falhas, reexecutando steps quando necessário.  
- 🔸 **Integração simples:** ele se conecta facilmente a outros serviços AWS (como DynamoDB, SQS, SNS e API Gateway).  
- 🔸 **Escalabilidade e baixo custo:** por ser serverless, o custo é baseado apenas nas execuções, o que é ótimo para projetos em crescimento.

---

## Serviços Utilizados

- **AWS Step Functions** – Orquestração do workflow  
- **AWS Lambda** – Execução de funções sem servidor  
- **Amazon S3** – Armazenamento de dados e arquivos  
- **Amazon DynamoDB** – Banco de dados NoSQL para persistência  
- **Amazon CloudWatch** – Monitoramento das execuções  

---

## Passo a Passo: Criando uma Step Function na AWS

A seguir, um guia simples para criar sua primeira Step Function.  

### 1. Acessar o serviço
- No console da AWS, procure por **Step Functions** no campo de busca e clique no serviço.
<img width="897" height="371" alt="image" src="https://github.com/user-attachments/assets/ccadcf4f-4104-47c2-b98a-adcbb2c3f448" />


### 2. Criar uma nova máquina de estados
- Clique em **Create state machine (Criar máquina de estado)**.  
- Escolha o tipo de fluxo:  
  - **Standard** – Para execuções longas e complexas.  
  - **Express** – Para execuções rápidas e de alto volume.

### 3. Definir o fluxo de trabalho
- Selecione a opção **Design your workflow visually** (Design visual).  
- Adicione **etapas (steps)** que representem as ações do fluxo, como chamadas de funções Lambda, tarefas de espera, condições ou paralelismo.  
- Você pode usar blocos como:
  - **Task** – Executa uma função Lambda.  
  - **Choice** – Define decisões condicionais.  
  - **Parallel** – Executa etapas simultaneamente.  
  - **Pass/Wait/Fail** – Controlam o fluxo.
 
  <img width="1892" height="719" alt="image" src="https://github.com/user-attachments/assets/ab7cfffb-9b26-41d2-a327-4c550b4f15b0" />


### 4. Configurar as etapas
- Para cada etapa, defina:
  - Nome da etapa;  
  - Tipo de ação (ex: Lambda Function);  
  - Permissões necessárias (IAM Role).
    
<img width="1272" height="563" alt="image" src="https://github.com/user-attachments/assets/bb9983e5-78a0-4c9e-a90b-1754ce1fbeb7" />

### 5. Revisar e criar
- Verifique se o fluxo está correto no editor visual.  
- Clique em **Create state machine** para finalizar a criação.  
- Sua Step Function estará pronta para ser executada e monitorada.

---

## Benefícios dos Workflows Automatizados

- Melhoria na **eficiência operacional**;  
- Redução de **erros manuais**;  
- Aumento na **visibilidade dos processos**;  
- Facilita a **escalabilidade e manutenção** do sistema;  
- Proporciona **agilidade** no desenvolvimento de soluções complexas.

---

## 💬 Conclusão

O uso do **AWS Step Functions** simplifica a criação de **arquiteturas serverless e escaláveis**, permitindo construir soluções mais organizadas e confiáveis.  
Esse projeto reforçou o entendimento sobre **integração entre serviços AWS**, **automação de tarefas** e **design de sistemas distribuídos**.

