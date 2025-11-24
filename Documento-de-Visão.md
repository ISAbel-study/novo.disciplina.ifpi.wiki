# 1. Escopo do Projeto
O projeto abordado tem por objetivo desenvolver uma solução para o controle acadêmico e a coordenação pedagógica do IFPI, que automatize e otimize o controle de infrações disciplinares. Atualmente, o processo é burocrático e demorado, envolvendo desde o registro da infração até a comunicação com os responsáveis pelos alunos. 

# 2. Problema 
## 2.1 Instrução do Problema
|      |        |
|------|--------|
|**O Problema é** | Dificuldade de gerenciamento e acompanhamento das sanções disciplinares, presentes nas 4 etapas. A primeira se inicia no registro no SUAP, na segunda acontece a advertência no aluno, já na terceira etapa ocorre o registro no ETEP e  a quarta finaliza o processo na comunicação com os responsáveis.|
|**O que afeta**  | Afeta o dia a dia do trabalho do professor, pois ele repassa o registro em uma planilha, esta que será entregue a coordenação, afeta a coordenação de curso, que precisa registrar as advertência e contatar os responsáveis, afeta o controle acadêmico que emite a documentação e afeta os responsáveis que pelo descaso do aluno ficam sem assinar a advertência escrita.|
|**O impacto do problema é** | Demora para realização de uma simples advertência, interrupções e atrasos desnecessários no trabalho dos professores, da coordenação pedagógica e de curso. Descaso do aluno com a advertência escrita, pois o responsável precisa assinar.  |
|**Uma solução seria** | Sistema web como uma 'extensão' do ETEP para gerenciar de medidas disciplinares, que organize e automatize o fluxo completo de registro e acompanhamento de infrações disciplinares, desde o registro inicial até a comunicação efetiva com os responsáveis. Ele deve garantir que o processo seja acompanhado de forma clara, transparente e dentro das regras. |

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
Esta inovação é uma substituição e aprimoramento do processo demorado atual, que não tem acompanhamento das infrações e uma comunicação estruturada.

## 4.2 Resumo dos Recursos

Módulo de Gestão de Advertências: painel centralizado para Coordenadores analisarem, classificarem (oral/escrita/suspensão) e gerarem automaticamente documentos padronizados.

Módulo de Histórico de Infrações: consulta do histórico de infrações dos alunos de forma organizada.

Módulo de Classificação e Escalonamento Automático: classificação da penalidade com escalonamento.

Módulo de Comunicação Digital com Responsáveis: gerencia o processo de notificação e ciência (assinatura digital ou presencial) da infração disciplinar. 

Módulo de Agendamento de Reuniões: agendamento de reunião presencial obrigatória para casos graves.

Módulo de Integração com Sistemas Institucionais: API para sincronização com SUAP (dados de aluno e histórico) e ETEP (registro documental).

# 5. Recursos do Produto(Funcionalidades)

|Requisitos | Descrição|
|-----------|----------|
| Listar alunos por tipo de infração | Gerar lista de todos os alunos que receberam determinado tipo de penalidade (advertência oral, escrita, suspensão ou cancelamento). |		
|Validar limites de infrações e escalonar automaticamente |Ao registrar nova ocorrência, o sistema deve consultar o histórico do aluno e verificar se já atingiu o limite de advertências daquele tipo. Se atingido, o sistema deve automaticamente bloquear a opção de aplicar nova advertência do mesmo tipo e disponibilizar apenas as penalidades superiores. |	
|Gerar documento de advertência com assinatura digital| Geração automaticamente de advertências escritas ou superiores em PDF, seguindo o padrão institucional (com QR Code).|
|Enviar notificação ao responsável com link de assinatura | Enviar automaticamente notificação ao responsável cadastrado via email e/ou WhatsApp contendo link para visualizar o documento da advertência e registrar ciência digitalmente. |
|Rastrear status de entrega e visualização | Exibir ao coordenador o status da comunicação com responsável: Enviado (data/hora), Visualizado pelo responsável (data/hora), Assinado (data/hora) ou Não visualizado (com contador de dias). |
|Enviar convocação de reunião junto com notificação de infração grave | Quando a penalidade for suspensão ou cancelamento, o link enviado ao responsável deve incluir também a convocação para reunião presencial com opções de confirmação de presença|
|Notificar coordenador sobre confirmações/ausências | Enviar notificação automática ao coordenador quando responsável confirmar presença ou justificar ausência na reunião. |
|Integrar com SUAP para buscar dados de aluno | Consulta e validação de dados de aluno e matrícula no SUAP. |
|Registrar Medidas no Histórico (SUAP) | Envio automático do registro da infração disciplinar para o histórico oficial do aluno no SUAP.|

# 6. Casos de Uso
## 6.1 Diagrama de Casos de Uso
<img width="460" height="714" alt="diagrama_caso_de_uso" src="https://github.com/user-attachments/assets/1718f1c8-983e-4e98-95b5-63750d22c186" />

## 6.2 Fluxo de Casos de Uso

1 - Registrar Ocorrência

Ator Principal: Coordenador ou Direção de Ensino

Pré-condição: Coordenador ou Direção de Ensino está autenticado no ETEP

Fluxo Normal:

1.1-Coordenador/Direção de Ensino acessa o módulo no ETEP

1.2-Coordenador/Direção de Ensino clica em "Registrar Nova Ocorrência"

1.3-Sistema exibe formulário de registro

1.4-Professor seleciona tipo de infração da lista baseada na Organização Didática

1.5-Coordenador seleciona uma ocorrência

1.6-Sistema exibe detalhes completos da ocorrência

1.7-Sistema consulta o histórico automaticamente

1.8-Sistema exibe alerta se aluno já possui infrações prévias

Se aluno tem 3 ou mais advertências orais: bloqueia opção "Advertência Oral"

Se aluno tem 3 ou mais advertências escritas: sugere suspensão

Se aluno tem 2 ou mais suspensões: sugere cancelamento

Sistema executa - Gerar Documento

2 - Gerar Documento de Infração

Ator Principal: Sistema (automático)

Pré-condição: Penalidade foi classificada

Fluxo Normal:

2.1-Sistema recupera dados da ocorrência e penalidade aplicada

2.2-Sistema recupera template institucional do IFPI

2.3-Sistema preenche automaticamente:

2.4-Sistema gera código único de verificação (UUID)

2.5-Sistema gera QR Code contendo link para validação do documento

2.6-Sistema gera PDF e armazena no banco de dados

2.7-Sistema vincula PDF ao registro da infração

Extensões:

1. Se geração falhar, sistema registra log de erro e notifica administrador do sistema

3 -Enviar Notificação ao Responsável

Ator Principal: Sistema (automático)

1-Sistema recupera contatos do responsável (email, telefone) do cadastro no SUAP

2-Sistema gera link único e seguro para acesso ao documento (token válido por 15 dias)

3-Sistema monta conteúdo da notificação

4-Sistema envia email ao responsável ou mensagem pelo WhatsApp

Extensões:

1. Se responsável não tem email/telefone cadastrado, sistema alerta coordenador para contato manual

2. Se envio de email falhar, sistema registra tentativa e reprocessa após 1 hora (máximo 3 tentativas)

3. Se envio de WhatsApp falhar, sistema registra tentativa e reprocessa após 1 hora (máximo 4 tentativas)

4 - Assinar Ciência da Advertência

Ator Principal: Responsável Legal

Pré-condição: Responsável recebeu notificação

Fluxo Normal:

1-Responsável clica no link

2-Sistema valida token de acesso

3-Sistema valida credenciais

4-Sistema exibe documento completo da advertência em PDF

5-Responsável lê documento

6-Responsável clica em "Confirmar Ciência e Assinar"

7-Sistema notifica coordenador

Extensões:

1-Se token expirado (após 15 dias), sistema exibe mensagem e solicita novo envio ao coordenador

2. Se credenciais inválidas, sistema permite 3 tentativas; após isso, bloqueia por 30 minutos

Pós-condição: Ciência registrada digitalmente

5 - Agendar Reunião Presencial

Ator Principal: Direção de Ensino

Pré-condição: Penalidade aplicada foi suspensão ou cancelamento de matrícula

Fluxo Normal:

1- Direção de Ensino acessa a infração classificada

2-Sistema detecta que penalidade exige reunião

3-Sistema exibe formulário de agendamento

4- Direção de Ensino informa objetivo da reunião, seleciona local (sala), propõe datas/horários alternativos, adiciona outros participantes (opcional): direção, pedagogo, etc.

5-  Direção de Ensino clica em "Agendar"

6- Sistema registra agendamento

7- Sistema executa Enviar Notificação incluindo dados da reunião

Extensões:

1. Notificação incluirá botões para confirmar presença ou justificar ausência

6 - Confirmar Presença em Reunião

Ator Principal: Responsável Legal

Pré-condição: Reunião foi agendada e responsável foi notificado

Fluxo Normal:

1-Responsável acessa link recebido por email/WhatsApp 

2-Sistema autentica responsável (CPF + data de nascimento)

3-Sistema exibe dados da reunião: datas/horários propostos, local, objetivo

4-Sistema exibe três opções:

Confirmar presença na data 1

Confirmar presença na data 2

Não posso comparecer (justificar)

5-Responsável seleciona uma opção

Se confirmar presença:

6-Responsável clica em uma das datas

7-Sistema registra confirmação

8-Sistema notifica coordenador

Se justificar ausência:

9-Sistema exibe campo de texto obrigatório

10-Responsável descreve justificativa (mínimo 30 caracteres)

11-Responsável pode anexar documento comprobatório (PDF/imagem)

12-Sistema registra justificativa

13-Sistema notifica coordenador com texto da justificativa

Extensões:

1. Responsável pode alterar confirmação até 24h antes da reunião
2. Se justificativa insuficiente, sistema exige complementação
3. Se anexo for maior que 5MB, sistema solicita arquivo menor

# 7. Restrições

## 7.1 Restrições de Design
O sistema deve ser compatível com navegadores modernos e dispositivos móveis. A arquitetura deve permitir integração obrigatória com o SUAP (via API) e com o ETEP. E a interface deve ser intuitiva para usuários com diferentes níveis de conhecimento técnico. 

## 7.2 Restrições de Segurança
O sistema deve ter autenticação e controle de acesso de acordo com que vai usar(Professor, Coordenador, Controle Acadêmico, Responsável). Dados sensíveis de alunos e responsáveis devem ser protegidos, além de registro para todas as ações críticas (criação, classificação e assinatura de advertências).
A assinatura digital de responsáveis deve ser protegida, e o acesso ao histórico disciplinar deve ser restrito e rastreável. 

## 7.3 Restrições de Metodologia(Processos e Ferramentas)
O desenvolvimento deve seguir metodologia ágil (Scrum), envolvendo validações frequentes com os stakeholders. O código-fonte deve ter documentação técnica completa. A equipe é composta por alunos de APS do IFPI-Campus Angical.
As ferramentas devem incluir sistema de gestão de projetos, ambiente para testes antes da produção, e uso de APIs para integração com SUAP e ETEP. E a documentação deve seguir padrões acadêmicos estabelecidos para projetos de APS, incluindo diagramas UML e especificações de caso de uso.