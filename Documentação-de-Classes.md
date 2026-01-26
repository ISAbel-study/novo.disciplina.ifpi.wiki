# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

# 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo.

<img width="538" height="396" alt="diagrama_de_classes4 drawio (1)" src="https://github.com/user-attachments/assets/e79a1857-dd3d-4e70-aa9d-13fd87230df7" />


# 3. Catálogo de Classes
A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.

|Classe|Descrição|Atributos Principais|
|------|---------|--------------------|
|Pessoa|Superclasse abstrata que representa qualquer pessoa que interage com o sistema.|Nome, email, telefone,cpf|
|Aluno|Subclasse de Pessoa. Representa o estudante que cometeu a infração.|matricula, turma|
|Login|Classe responsável por gerenciar autenticação e acesso ao sistema. |usuario, senha, data_hora_login, status_ativo, ultima_senha, tentativas_login, sessao_ativa|
|Cargo|Representa as funções/cargos dos servidores no sistema. |tipo_cargo, permissoes,curso|
|Servidor|Subclasse de Pessoa. Representa funcionários que registram e gerenciam infrações. |siape, cargo|
|Penalidade|Define os tipos de punições aplicáveis às infrações. |id_pen,tipo_penalidade,data,descri_penalid| 
|Infração|Registra uma ocorrência disciplinar envolvendo um aluno. |data_aplicacao, quant_ocorrencias, matricula_aluno,lista_infracoes,duracao|
|Curso|Representa os cursos oferecidos pela instituição.|nome_curso,coord_curso|
|Responsável|Subclasse de Pessoa, e representa o responsável legal pelo aluno. |parentesco|

# 4. Dicionário de Dados
Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.

|Classe|Atributo|Tipo|Descrição|Regras/Restrições|
|------|--------|----|---------|-----------------|
|Pessoa|nome| string(100) |Nome completo da pessoa |Obrigatório|
||email| string(100) |Email para login e notificações |Obrigatório,Único|
||telefone| string |Telefone de contato |Obrigatório|
||cpf| string(11) |CPF da pessoa |Obrigatório, Único|
|Aluno|matricula| string(50) |Matrícula única do aluno |Chave primária|
||turma| enum |Turma em que o aluno está matriculado |Obrigatório|
||curso| Curso |Curso técnico ou superior em que o aluno está matriculado |Obrigatório|
||idade| integer | Idade do aluno | Obrigatório|
|Login|usuario_logado | Pessoa | Nome de usuário para login | Obrigatório, Único|
||senha_login | string(15) | Senha criptografada | Obrigatório, Mínimo 8 caracteres|
||data_hora_login | date | Data e hora do último acesso | Automático|
||tentativas_login | integer | Contador de tentativas de login | Máximo: 3|
||sessao_ativa | boolean | Indica se há sessão ativa | Padrão: false|
|Cargo|tipo_cargo | string | Tipo/nome do cargo | Obrigatório|
||permissoes | enum | Conjunto de permissões do cargo | Obrigatório|
||curso| Curso| Curso que a pessoa daquele cargo trabalha | Opcional|
|Servidor |siape | string | Código único do servidor | Chave primária, Obrigatório, Único|
||cargo | Cargo | Cargo do servidor | Obrigatório|
|Penalidade| ID_pen | integer | Identificador único da penalidade | Chave primária, Auto incremento|
|| tipo_penalidade| string(100) | É o tipo de penalidade| |
||descri_penalidad| text | Descrição da penalidade/infração| Obrigatório|
||data | date | Data em que a penalidade foi aplicada | Obrigatório |
|Infração|data_aplicacao |date|Data em que a infração ocorreu | Obrigatório, readOnly|
||quant_ocorrencia | integer | Quantidade de vezes que a infração ocorreu | Obrigatório |
||matricula_aluno| Aluno | Matricula do aluno na infração | Obrigatório|
||lista_infracoes| List | Lista de infrações realizadas | Obrigatório|
||duracao| date | Duração do tempo da infração | readOnly |
|Curso|nome_curso | String | Nome completo do curso | Obrigatório |
|| coord_curso | Servidor/Cargo | Coordenador do curso técnico/superior | Obrigatório |
|Responsável | parentesco | String | Tipo de parentesco com o aluno | Obrigatório |
