# 1. Escopo do Projeto
O projeto abordado tem por objetivo desenvolver uma solução para o controle acadêmico e a coordenação pedagógica do IFPI, que automatize e otimize o controle de infrações disciplinares. Atualmente, o processo é burocrático e demorado, envolvendo desde o registro da infração até a comunicação com os responsáveis pelos alunos. 

As principais dificuldades é o longo e burocrático processo da realização total dessas medidas disciplinares, que começam desde a emissão do registro, percorrendo a permissão dos responsáveis do aluno até a comunicação efetiva com os responsáveis. O objetivo é aumentar a eficiência e otimizar essas etapas afim de melhorar esse procedimento indispensável para a ordem no ambiente escolar.

# 2. Problema 
## 2.1 Instrução do Problema
|      |        |
|------|--------|
|**O Problema é** | Dificuldade de gerenciamento e acompanhamento das medida disciplinares, presentes nas 4 etapas. A primeira se inicia no registro no SUAP, na segunda acontece a advertência no aluno, já na terceira etapa ocorre o registro no ETEP e  a quarta finaliza o processo na comunicação com os responsáveis|
|**O que afeta**  | Afeta o dia a dia do trabalho do professor, pois ele repassa o registro em uma planilha, esta que será entregue a coordenação e afeta a coordenação de curso, que precisa registrar as advertência e contatar os responsáveis, e afeta o controle acadêmico que emite a documentação, afeta os responsáveis que pelo descaso do aluno ficam sem assinar a advertência escrita|
|**O impacto do problema é** | Que "prejuízos" causa. Demora para realização de uma simples advertência, interrupções e atrasos desnecessários no trabalho dos professores, da coordenação pedagógica e de curso. Descaso do aluno com a advertência escrita, pois o responsável precisa assinar.  |
|**Uma solução seria** | Sistema web integrado com o SUAP para gerenciar de medidas disciplinares, que organize e automatize o fluxo completo de registro e acompanhamento de infrações disciplinares, desde o registro inicial até a comunicação efetiva com os responsáveis. Ele deve garantir que o processo seja acompanhado de forma clara, transparente e dentro das regras. |

## 2.2 Problemas a serem resolvidos

|Problema|Descrição|
|--------|---------|
|Dificuldade de registro pelo professor| Segundo o regulamento oficial, o professor não pode registrar a infração. Apesar de ter uma planilha compartilhada para os professores, ela ainda precisa ser repassada para o coordenador, sendo mais uma etapa que demanda tempo|
|Descaso por parte do aluno infringido| Se a advertência for escrita, ela precisa ser assinada pelo responsável, e para chegar até o aluno faz isso. Com o grande risco de ele comprometer ativamente uma etapa importante|
|Dificuldade de acesso pelo responsável| Como o responsável depende da ação do aluno, ele não tem a liberdade ou a possibilidade de acompanhar e participar de perto as infrações do aluno|
|Dificuldade de classificação de advertência| Dependendo da gravidade uma advertência escrita pode se tornar mais branda ou mais prejudicial, e vice-versa|

# 3. Descrição da Parte Interessada e do Usuário

|Parte Interessada| Descrição|
|-----------------|---------|
|Requerente ou Cliente | Quem solicitou o sistema e/ou pagará por ele: professor e Coordenador de curso|
|Gerente de Projeto ou Líder Técnico | Pessoas responsáveis pela execução e sucesso do projeto: a equipe do IFPI|
|Analistas de Requisitos/Desenvolvedores | A equipe que criará o sistema |
|Usuários | O grupo que utilizará diretamente o sistema(detalhado na próxima tabela) |


|Usuário| Descrição|
|-----------------|----------|
|Professor(a)     |Realiza o primeiro registro, porém ainda de forma não oficial|  
|Coordenador de Curso| Fazer o primeiro contato quando há ocorrência e receber e registrar as ocorrências|
|Controle Acadêmico| Emite a documentação|
|Pais/Responsáveis| Precisam autorizar/assinar termos|

# 4. Visão Geral do Produto
## 4.1 Perspectiva do Produto
O Sistema de Gestão Disciplinar será uma aplicação web centralizada, desenvolvida para atuar como um subsistema de gestão de ocorrências e medidas disciplinares no ambiente institucional.
Este novo produto é uma substituição e aprimoramento do processo manual atual, que depende de planilhas e comunicação não estruturada.

Interfaces com outros Sistemas (Integração):
SUAP (Sistema Unificado de Administração Pública): Integração via API para consultar dados cadastrais de alunos (matrícula ativa, informações básicas) e para registrar medidas disciplinares no histórico oficial do estudante.
ETEP (Sistema de Gestão Documental): Para o registro automático de documentos gerados (Advertências Escritas, Atas de Reunião) e para a sincronização de dados disciplinares e relatórios institucionais.
Sistema de Calendário Institucional: Para o agendamento automatizado de reuniões presenciais com responsáveis.
Serviços de Comunicação: Integração via API ou provedores de serviços para envio de E-mail, SMS e WhatsApp (para notificações e convocação de responsáveis).

## 4.2 Resumo dos Recursos
Módulo de Registro de Ocorrência: permite que o professor registre uma ocorrência de forma estruturada (aluno, tipo, data, descrição) no sistema.
Módulo de Gestão de Advertências: painel centralizado para Coordenadores analisarem, classificarem (oral/escrita/suspensão) e gerarem automaticamente documentos padronizados.
Módulo de Comunicação com Responsáveis: gerencia o processo de notificação e ciência (assinatura digital ou presencial) da medida disciplinar. Inclui um Portal do Responsável.
Integração com Sistemas Institucionais: API para sincronização com SUAP (dados de aluno e histórico) e ETEP (registro documental).

# 5. Recursos do Produto(Funcionalidades)

|Requisitos | Descrição|
|-----------|----------|
|Registro de Ocorrência Padrão | Registro com dados do aluno, data/hora, tipo de infração (Art. 139) e descrição detalhada.|
|Notificação Automática ao Coordenador	
- Envio de e-mail/SMS ao coordenador sobre novas ocorrências registradas.	
Dashboard de Ocorrências Pendentes	
- Visualização centralizada das ocorrências com status "Aguardando Análise".	
Visualização Consolidada do Histórico Disciplinar	
- Permite ao Coordenador visualizar o histórico completo do aluno antes de classificar a medida.	
Classificação de Medida Disciplinar	
- Opções para classificar a medida (Advertência Oral/Escrita, Suspensão, Cancelamento) conforme Art. 138.	
Geração Automática de Documentos Formais	
- Geração de Advertências Escritas ou superiores em PDF, seguindo o padrão institucional (com QR Code).
Notificação e Assinatura Digital do Responsável	Comunicação com Responsáveis
- Envio de link da advertência ao responsável (SMS/WhatsApp/e-mail) para ciência e assinatura digital (senha/biometria).	
Portal do Responsável (App/Web)	Comunicação com Responsáveis
- Acesso dedicado para visualização de ocorrências, histórico e canal de comunicação.	
Gestão de Agendamento e Ata de Reunião	Comunicação com Responsáveis
- Agendamento, convocação formal, confirmação de presença e geração de ata automática para reuniões presenciais (casos graves).	
Sincronização de Dados Cadastrais (SUAP)	Integração Institucional
- Consulta e validação de dados de aluno e matrícula no SUAP via API.	
Registro de Medidas no Histórico (SUAP)	Integração Institucional
- Envio automático do registro da medida disciplinar para o histórico oficial do aluno no SUAP.


# 6. Restrições

## 6.1 Restrições de Design

## 6.2 Restrições de Segurança

## 6.3 Restrições de Metodologia(Processos e Ferramentas)