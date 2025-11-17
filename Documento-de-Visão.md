# 1. Escopo do Projeto
O projeto abordado tem por objetivo desenvolver uma solução para o controle acadêmico e a coordenação pedagógica do IFPI, que automatize e otimize o controle de infrações disciplinares. Atualmente, o processo é burocrático e demorado, envolvendo desde o registro da infração até a comunicação com os responsáveis pelos alunos. 

# 2. Problema 
## 2.1 Instrução do Problema
|      |        |
|------|--------|
|**O Problema é** | Dificuldade de gerenciamento e acompanhamento das medida disciplinares, presentes nas 4 etapas. A primeira se inicia no registro no SUAP, na segunda acontece a advertência no aluno, já na terceira etapa ocorre o registro no ETEP e  a quarta finaliza o processo na comunicação com os responsáveis.|
|**O que afeta**  | Afeta o dia a dia do trabalho do professor, pois ele repassa o registro em uma planilha, esta que será entregue a coordenação, afeta a coordenação de curso, que precisa registrar as advertência e contatar os responsáveis, afeta o controle acadêmico que emite a documentação e afeta os responsáveis que pelo descaso do aluno ficam sem assinar a advertência escrita.|
|**O impacto do problema é** | Demora para realização de uma simples advertência, interrupções e atrasos desnecessários no trabalho dos professores, da coordenação pedagógica e de curso. Descaso do aluno com a advertência escrita, pois o responsável precisa assinar.  |
|**Uma solução seria** | Sistema web integrado com o SUAP para gerenciar de medidas disciplinares, que organize e automatize o fluxo completo de registro e acompanhamento de infrações disciplinares, desde o registro inicial até a comunicação efetiva com os responsáveis. Ele deve garantir que o processo seja acompanhado de forma clara, transparente e dentro das regras. |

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
|Supervisor/Orientador | Mike Araújo | Supervisionamento do projeto e avaliação das entregas. |

## 3.2 Resumo dos Usuários

|Nome| Descrição|
|-----------------|----------|
|Professor(a) |Realiza o primeiro registro, porém ainda de forma não oficial.|  
|Coordenador de Curso| Fazer o primeiro contato quando há ocorrência e receber e registrar as ocorrências.|
|Controle Acadêmico| Emite a documentação.|
|Pais/Responsáveis| Precisam autorizar/assinar termos.|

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
|Registrar Ocorrência Padrão | Registro com dados do aluno, data/hora, tipo de infração e descrição detalhada.|
|Notificar o Coordenador | Envio de e-mail/SMS automático ao coordenador sobre novas ocorrências registradas.|		
|Visualizar o Histórico Disciplinar | Permite ao coordenador visualizar o histórico completo do aluno antes de classificar a medida.|
|Classificar a Infração Disciplinar | Opções para classificar a medida (Advertência Oral/Escrita, Suspensão, Cancelamento)|	
|Gerar Documentos Formais | Geração automaticamente de advertências escritas ou superiores em PDF, seguindo o padrão institucional (com QR Code).|
|Notificar o Responsável | Envio de link da advertência ao responsável (SMS/WhatsApp/e-mail) para a assinatura digital (senha).|	
**|Portal do Responsável (App/Web) | Acesso dedicado para visualização de ocorrências, histórico e canal de comunicação.|**
isso seria uma funcionalidade?
|Agendar reuniões com os responsáveis | Agendamento, convocação formal, confirmação de presença e geração de ata automática para reuniões presenciais (casos graves).|
|Sincronizar os Dados Cadastrais (SUAP) | Consulta e validação de dados de aluno e matrícula no SUAP via API.|
|Registrar Medidas no Histórico (SUAP) | Envio automático do registro da medida disciplinar para o histórico oficial do aluno no SUAP.|

# 6. Casos de Uso
## 6.1 Diagrama de Casos de Uso

## 6.2 Fluxo de Casos de Uso

# 7. Restrições

## 7.1 Restrições de Design
Deve ser intuitivo e de fácil uso para os profissionais da área, tendo uma interface amigável.

## 7.2 Restrições de Segurança
Os dados armazenados pelo sistema devem se manter confidenciais, para manter sempre o direito sigilo profissional do paciente.

## 7.3 Restrições de Metodologia(Processos e Ferramentas)
A metodologia de desenvolvimento da plataforma será baseada em práticas ágeis, DevOps, entrega contínua e comunidades de software livre, tendo seu código fonte disponibilizado gratuitamente para uso por toda a comunidade. 