# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

# 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo.

# 3. Catálogo de Classes
A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.

|Classe|Descrição|Atributos Principais|
|------|---------|--------------------|
|Aluno|Representa o estudante que cometeu a infração.|matricula,curso,responsável|
|List|.|Parentesco,Assinatura,Vizualizar historico|
|Historico|.|Evento,Registros,Datalog|
|Curso|.|Nome do Curso, Periodo|
|Servidor||Tarefa,Cargo, Visualizar o historico|
|Cargo|.|Nome do Cargo , Departamento ,Nivel de acesso|
|Penalidade|.|Tipo de Penalidade ,Duração da Punição, Datas da Punição|
|Infração|.|Data de ocorrencia,infração,Gravidade|



# 4. Dicionário de Dados
Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.

|Classe|Atributo|Tipo|Descrição|Regras/Restrições|
|------|--------|----|---------|-----------------|
|Pessoa|nome|String(100)|Nome completo da pessoa.|Obrigatório|
||email|String(100)|Email para login e notificações.|Obrigatório,Único|
||||||
|Aluno|matricula|String(50)|Matrícula única do aluno.|Chave primária|
||||||