# 1. Escopo do Projeto
O projeto abordado tem por objetivo desenvolver uma solução para o controle acadêmico e a coordenação pedagógica do IFPI, que automatize e otimize o controle de infrações disciplinares. Atualmente, o processo é burocrático e demorado, envolvendo desde o registro da infração até a comunicação com os responsáveis pelos alunos. 

# 2. Problema 
## 2.1 Instrução do Problema
|      |        |
|------|--------|
|**O Problema é** | Dificuldade de gerenciamento e acompanhamento das sanções disciplinares, presentes nas 4 etapas. A primeira se inicia no registro no SUAP, na segunda acontece a advertência no aluno, já na terceira etapa ocorre o registro no ETEP e  a quarta finaliza o processo na comunicação com os responsáveis.|
|**O que afeta**  | Afeta o dia a dia do trabalho do professor, pois ele repassa o registro em uma planilha, esta que será entregue a coordenação, afeta a coordenação de curso, que precisa registrar as advertência e contatar os responsáveis, afeta o controle acadêmico que emite a documentação e afeta os responsáveis que pelo descaso do aluno ficam sem assinar a advertência escrita.|
|**O impacto do problema é** | Demora para realização de uma simples advertência, interrupções e atrasos desnecessários no trabalho dos professores, da coordenação pedagógica e de curso. Descaso do aluno com a advertência escrita, pois o responsável precisa assinar.  |
|**Uma solução seria** | Sistema web com uma extensão do ETEP para gerenciar de medidas disciplinares, que organize e automatize o fluxo completo de registro e acompanhamento de infrações disciplinares, desde o registro inicial até a comunicação efetiva com os responsáveis. Ele deve garantir que o processo seja acompanhado de forma clara, transparente e dentro das regras. |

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
|Requerente ou Cliente |O professor e Coordenador de curso |Definir os requisitos e os problemas que devem ser solucionados pelo software.|
|Time de Gerenciamento | Grupo de alunos de APS do IFPI-Campus Angical | Gerenciamento de projeto e dos membros do time de desenvolvimento, assim como contato com o cliente para definição de requisitos.|
|Analistas de Requisitos/Desenvolvedores | Equipe de TI do IFPI | A equipe que vai desenvolver e implementar o software.|

## 3.2 Resumo dos Usuários

|Nome| Descrição|
|-----------------|----------|
|Professor(a) |Realiza o primeiro registro, porém ainda de forma não oficial.|  
|Coordenador de Curso| Fazer o primeiro contato quando há ocorrência e receber e registrar as ocorrências.|
|Controle Acadêmico| Emite a documentação.|
|Pais/Responsáveis| Precisam autorizar/assinar termos.|

# 4. Visão Geral do Produto
## 4.1 Perspectiva do Produto
O Sistema de Gestão Disciplinar será uma aplicação web centralizada, desenvolvida para atuar como um subsistema de gestão de ocorrências e infrações disciplinares no ambiente institucional.
Esta inovação é uma substituição e aprimoramento do processo demorado atual, que não tem um acompanhamento das infrações e uma comunicação não estruturada.

## 4.2 Resumo dos Recursos

Módulo de Gestão de Advertências: painel centralizado para Coordenadores analisarem, classificarem (oral/escrita/suspensão) e gerarem automaticamente documentos padronizados.

Módulo de Histórico de Infrações: consultar o histórico de infrações dos alunos de forma organizada.

Módulo de Classificação e Escalonamento Automático: classificar penalidade com escalonamento.

Módulo de Comunicação Digital com Responsáveis: gerencia o processo de notificação e ciência (assinatura digital ou presencial) da infração disciplinar. 

Módulo de Agendamento de Reuniões(Para casos graves): 

Módulo de Integração com Sistemas Institucionais: API para sincronização com SUAP (dados de aluno e histórico) e ETEP (registro documental).

# 5. Recursos do Produto(Funcionalidades)

|Requisitos | Descrição|
|-----------|----------|
| Listar alunos por tipo de infração | Gerar lista de todos os alunos que receberam determinado tipo de penalidade (advertência oral, escrita, suspensão ou cancelamento). |		
|Validar limites de infrações e escalonar automaticamente |Ao registrar nova ocorrência, o sistema deve consultar o histórico do aluno e verificar se já atingiu o limite de advertências daquele tipo. Se atingido, o sistema deve automaticamente bloquear a opção de aplicar nova advertência do mesmo tipo e disponibilizar apenas as penalidades superiores. |	
|Gerar documento de advertência com assinatura digital| Geração automaticamente de advertências escritas ou superiores em PDF, seguindo o padrão institucional (com QR Code).|
|Enviar notificação ao responsável com link de assinatura | Enviar automaticamente notificação ao responsável cadastrado via email e/ou SMS contendo link para visualizar o documento da advertência e registrar ciência digitalmente. |
|Rastrear status de entrega e visualização | Exibir ao coordenador o status da comunicação com responsável: Enviado (data/hora), Visualizado pelo responsável (data/hora), Assinado (data/hora) ou Não visualizado (com contador de dias). |
|Enviar convocação de reunião junto com notificação de infração grave | Quando a penalidade for suspensão ou cancelamento, o link enviado ao responsável deve incluir também a convocação para reunião presencial com opções de confirmação de presença|
|Notificar coordenador sobre confirmações/ausências | Enviar notificação automática ao coordenador quando responsável confirmar presença ou justificar ausência na reunião. |
|Integrar com SUAP para buscar dados de aluno | Consulta e validação de dados de aluno e matrícula no SUAP. |
|Registrar Medidas no Histórico (SUAP) | Envio automático do registro da infração disciplinar para o histórico oficial do aluno no SUAP.|

# 6. Casos de Uso
## 6.1 Diagrama de Casos de Uso

## 6.2 Fluxo de Casos de Uso

# 7. Restrições

## 7.1 Restrições de Design
O sistema deve ser compatível com navegadores modernos e dispositivos móveis. A arquitetura deve permitir integração obrigatória com o SUAP (via API) e com o ETEP. E a interface deve ser intuitiva para usuários com diferentes níveis de conhecimento técnico. 

## 7.2 Restrições de Segurança
O sistema deve ter autenticação e controle de acesso de acordo com que vai usar(Professor, Coordenador, Controle Acadêmico, Responsável). Dados sensíveis de alunos e responsáveis devem ser protegidos, além de registro para todas as ações críticas (criação, classificação e assinatura de advertências).
A assinatura digital de responsáveis deve ser protegida, e o acesso ao histórico disciplinar deve ser restrito e rastreável. 

## 7.3 Restrições de Metodologia(Processos e Ferramentas)
O desenvolvimento deve seguir metodologia ágil (Scrum), envolvendo validações frequentes com os stakeholders. O código-fonte deve ter documentação técnica completa. A equipe é composta por alunos de APS do IFPI-Campus Angical.
As ferramentas devem incluir sistema de gestão de projetos, ambiente para testes antes da produção, e uso de APIs para integração com SUAP e ETEP. E a documentação deve seguir padrões acadêmicos estabelecidos para projetos de APS, incluindo diagramas UML e especificações de caso de uso.