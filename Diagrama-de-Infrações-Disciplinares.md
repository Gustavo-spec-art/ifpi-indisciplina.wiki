# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

# 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo.

# 3. Catálogo de Classes
A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.

|Classe|Descrição|Atributos Principais|
|------|---------|--------------------|
|Aluno|Representa o estudante que cometeu a infração.|matricula,curso,responsável|
|List|Representa o acesso ao sistema ,tanto do resposavel como o do aluno , aonde  pode ver o historico do aluno sobre a escola|Parentesco, Assinatura, Ver historico|
|Historico|Armazena o historico e faltas advertencias e outras coisas em relação ao aluno.|Evento,Registros,Datalog|
|Curso|Informa qual area o estudante esta ingressado , além de falar qual é o periodo que ele está.|Nome do Curso, Periodo|
|Servidor|Informa os cargos de cada um dos funcionarios e professores de cada materia , e o historico de aulas administradas|Tarefa,Cargo, Visualizar o historico|
|Cargo|Organiza para os funcionarios e professores suas cargas horarias.|Nome do Cargo , Departamento ,Nivel de acesso|
|Penalidade|Relatar o tipo da penalidade , e informa a quantidade de tempo da mesma , e separa se é grave ou não.|Tipo de Penalidade ,Duração da Punição, Datas da Punição|
|Infração|Relatar o tipo da infraçao, e informa a quantidade de tempo da mesma , e informa se é grave ou não.|Data de ocorrencia,infração,Gravidade|



# 4. Dicionário de Dados
Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.

|Classe|Atributo|Tipo|Descrição|Regras/Restrições|
|------|--------|----|---------|-----------------|
|Aluno|nome|String(100)|Nome completo do aluno|Obrigatório|Matrícula única do aluno|Chave primária.|
||||||
|Email|String(100)|Email para login e notificações.|Obrigatório,Único|
||||||
|Matricula|String(50)|Matrícula única do aluno.|Chave primária|
||||||
|Curso|Nome do curso|String(100)|Nome do curso que o aluno está marticulado|Obrigatório|Chave primária.|
||||||
|List|String(100)|Responável por ver o historico escolar do Aluno|Opcional|Chave estrangeira.|
||||||
|Historico|String(100)|Responável por ver o historico escolar do Aluno|Opcional|Chave estrangeira.|
||||||
|Servidor|String(100)|Informa os cargos de cada um dos funcionarios e professores de cada materia , e o historico de aulas administradasInforma os cargos de cada um dos funcionarios e professores de cada materia , e o historico de aulas administradas|Opcional|Generalização.|
||||||
|Cargo|String(100)||Organiza para os funcionários e professores suas cargas horárias.|Obrigatório|Associação.|
||||||
|Penalidade|String(100)|Relatar o tipo da penalidade , e informa a quantidade de tempo da mesma , e separa se é grave ou não.|Opcional|Associação.|
||||||
|Infração|String(100)|Relatar o tipo da infraçao, e informa a quantidade de tempo da mesma , e informa se é grave ou não.|Associação.|
||||||

#5 . Diagrama de classes 
[1ª Versão do Diagrama de Classe atualizado.drawio - draw.io.html](https://github.com/user-attachments/files/25317132/1.Versao.do.Diagrama.de.Classe.atualizado.drawio.-.draw.io.html)
