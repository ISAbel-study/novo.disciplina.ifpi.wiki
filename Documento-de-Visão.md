# 1. Escopo do Projeto
O projeto abordado tem por objetivo desenvolver uma solução que permita registrar, acompanhar e concluir infrações disciplinares, garantindo transparência, comunicação eficiente, rastreabilidade e conformidade com a Organização Didática do IFPI. Pois, atualmente, o processo é burocrático e demorado, envolvendo desde o registro da infração até a comunicação com os responsáveis pelos alunos. 

# 2. Problema 
## 2.1 Instrução do Problema
|      |        |
|------|--------|
|**O Problema é** | Dificuldades na gestão das infrações disciplinares cometidas pelos alunos. O processo é fragmentado, com etapas manuais e dependente quase exclusivamente da figura do coordenador, o que gera morosidade, falta de clareza e risco de perda de informações.|
|**O que afeta**  |O corpo docente e coordenações, os alunos e responsáveis e os processos administrativos, o que afeta diretamente a gestão da instituição. |
|**O impacto do problema é** | Demora para realização de uma simples advertência, interrupções e atrasos desnecessários no trabalho dos professores, da coordenação pedagógica e de curso. Descaso do aluno com a advertência escrita, pois o responsável precisa assinar.  |
|**Uma solução seria** | Sistema web para gerenciar de medidas disciplinares, que organize e automatize o fluxo completo de registro e acompanhamento de infrações disciplinares, desde o registro inicial até a comunicação efetiva com os responsáveis. Ele deve garantir que o processo seja acompanhado de forma clara, transparente e dentro das regras. |

## 2.2 Problemas a serem resolvidos

|Problema|Descrição|
|--------|---------|
|Dificuldade de registro pelo professor| Segundo o regulamento oficial, o professor não pode registrar a infração. Apesar de ter uma planilha compartilhada para os professores, ela ainda precisa ser repassada para o coordenador, sendo mais uma etapa que demanda tempo.|
|Descaso por parte do aluno infringido| Se a advertência for escrita, ela precisa ser assinada pelo responsável, e para chegar até o aluno faz isso. Com o grande risco de ele comprometer ativamente uma etapa importante.|
|Dificuldade de acesso pelo responsável| Como o responsável depende da ação do aluno, ele não tem a liberdade ou a possibilidade de acompanhar e participar de perto as infrações do aluno.|
|Dificuldade de classificação de advertência| Dependendo da gravidade uma advertência escrita pode se tornar mais branda ou mais prejudicial, e vice-versa.|

# 3. Descrição da Parte Interessada e do Usuário

## 3.1 Resumo das Partes Interessadas 

|Nome| Descrição|Função|
|----|----------|------|
|Requerente ou Cliente | IFPI |Definir os requisitos e os problemas que devem ser solucionados pelo software.|
|Time de Gerenciamento | Grupo de alunos de APS do IFPI-Campus Angical | Gerenciamento de projeto e dos membros do time de desenvolvimento, assim como contato com o cliente para definição de requisitos.|
|Analistas de Requisitos/Desenvolvedores | Equipe de TI do IFPI | A equipe que vai desenvolver e implementar o software.|

## 3.2 Resumo dos Usuários

|Nome| Descrição|
|-----------------|----------|
|Professor(a) |Realiza o primeiro registro, porém ainda de forma não oficial.|  
|Coordenador de Curso| Registra infrações de penalidade oral.|
|Direção de Ensino| Registra infrações de penalidade oral, por escrito e suspensão.|
|Pais/Responsáveis| Precisam autorizar/assinar termos.|
|Alunos | Aceitam a advertência.|
|Direção Geral | Contata os responsáveis , e registra infrações de penalidade oral, por escrito, suspensão e cancelamento de matrícula.|

# 4. Visão Geral do Produto
## 4.1 Perspectiva do Produto
O Sistema de Gestão Disciplinar será uma aplicação web centralizada, desenvolvida para atuar como um subsistema de gestão de ocorrências e infrações disciplinares no ambiente institucional.
Esta inovação é uma substituição e aprimoramento do processo demorado atual, que não tem acompanhamento das infrações e uma comunicação estruturada.

## 4.2 Resumo dos Recursos

Módulo de Gestão de Infrações: painel centralizado para Coordenadores analisarem, classificarem (oral/escrita/suspensão) e gerarem automaticamente documentos padronizados.

Módulo de Histórico de Infrações: consulta do histórico de infrações dos alunos de forma organizada.

Módulo de Classificação e Escalonamento Automático: classificação da penalidade com escalonamento.

Módulo de Comunicação Digital com Responsáveis: gerencia o processo de notificação e ciência (assinatura digital ou presencial) da infração disciplinar. 


Módulo de Integração com Sistemas Institucionais: API para sincronização com SUAP (dados de aluno e histórico).

# 5. Recursos do Produto(Funcionalidades)

|Requisitos | Descrição|
|-----------|----------|
|Registar Infração | Professores, coordenadores, direção e equipe pedagógica registram infrações. |
|Classificar Tipo de Penalidade |Ao registrar nova ocorrência, o sistema deve consultar o histórico do aluno e verificar se já atingiu o limite de advertências daquele tipo. Se atingido, o sistema deve automaticamente bloquear a opção de aplicar nova advertência do mesmo tipo e disponibilizar apenas as penalidades superiores. |			
|Gerar Documento de Penalidade com ciência digital| Gerar automaticamente advertências, seguindo o padrão institucional. |
|Enviar Notificação ao Responsável/aluno com link de assinatura | Enviar automaticamente notificação ao responsável/aluno cadastrado via email e/ou WhatsApp contendo link para visualizar o documento da advertência e um código autenticador para segurança a fim de registrar ciência digitalmente. |
|Visualizar Status | Mostrar status da infração registrada. |

# 6. Casos de Uso
## 6.1 Diagrama de Casos de Uso
<img width="305" height="537" alt="diagram_caso_de_uso drawio (2)" src="https://github.com/user-attachments/assets/f552c7c4-ddc0-4965-9899-75d39e019b79" />


## 6.2 Fluxo de Casos de Uso

### 1- Registrar Infração

Ator Principal: Servidor, ou seja qualquer servidor que quiser relatar alguma infração

Fluxo Normal:

1.1-Servidor acessa formulário de registro

1.2-Seleciona aluno

1.3-Seleciona tipo de infração (baseado na Org. Didática)

1.4-Descreve o ocorrido

1.5-Anexa evidências (opcional)

1.6-Sistema registra e notifica envolvidos

### 2 - Analisar Infração

Ator Principal: Coordenador

Fluxo Principal:

2.1- Coordenador visualiza infração pendente

2.2- Consulta histórico do aluno

2.3- Avalia gravidade segundo critérios (Art. 137)

2.4- Define penalidade (oral, escrita, suspensão, cancelamento)

2.5- Sistema registra decisão

### 3- Definir Penalidade

Ator Principal: Coordenador

Fluxo Principal:

Sistema sugere penalidade baseada em regras

Coordenador confirma ou ajusta

Sistema vincula penalidade à infração

Extensões:

=> Se aluno tem 3 ou mais infrações orais: bloqueia opção "Advertência Oral":

=> Se aluno tem 3 ou mais infrações escritas: sugere suspensão, mas bloqueia caso o servidor não seja Diretor de Ensino/Geral

=> Se aluno tem 2 ou mais suspensões: sugere cancelamento, mas bloqueia caso o servidor não seja Diretor de Ensino/Geral

### 4 - Notificar Envolvidos

Ator Principal: Sistema (automático)

Fluxo Principal:

Sistema gera notificação após definição de penalidade

Envia a notificação para aluno e responsáveis

Registra envio com data/hora

Aguarda confirmação de ciência

### 5 - Confirmar Ciência

Ator Principal: Aluno / Responsável

Fluxo Principal:

Aluno/Responsável acessa a notificação

Visualiza infração e penalidade

Confirma ciência (assinatura digital)

Sistema registra confirmação

Libera próxima etapa (assinaturas)

### 6 - Assinar Penalidade

Ator Principal: Direção de Ensino ou Direção Geral

Fluxo Principal:

Sistema gera termo após ciência confirmada

Coordenador assina

Direção de Ensino assina

Sistema finaliza infração

Registra documento assinado

# 7. Restrições

## 7.1 Restrições de Design
O sistema deve ser compatível com navegadores modernos e dispositivos móveis. A arquitetura deve permitir integração obrigatória com o SUAP (via API) e com o ETEP. E a interface deve ser intuitiva para usuários com diferentes níveis de conhecimento técnico. 

## 7.2 Restrições de Segurança
O sistema deve ter autenticação e controle de acesso de acordo com que vai usar(Professor, Coordenador, Controle Acadêmico, Responsável). Dados sensíveis de alunos e responsáveis devem ser protegidos, além de registro para todas as ações críticas (criação, classificação e assinatura de advertências).
A assinatura digital de responsáveis deve ser protegida, e o acesso ao histórico disciplinar deve ser restrito e rastreável. 

## 7.3 Restrições de Metodologia(Processos e Ferramentas)
O desenvolvimento deve seguir metodologia ágil (Scrum), envolvendo validações frequentes com os stakeholders. O código-fonte deve ter documentação técnica completa. A equipe é composta por alunos de APS do IFPI-Campus Angical.
As ferramentas devem incluir sistema de gestão de projetos, ambiente para testes antes da produção, e uso de APIs para integração com SUAP e ETEP. E a documentação deve seguir padrões acadêmicos estabelecidos para projetos de APS, incluindo diagramas UML e especificações de caso de uso.