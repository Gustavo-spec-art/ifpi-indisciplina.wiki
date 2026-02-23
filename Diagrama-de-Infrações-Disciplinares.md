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


## 4. Dicionário de Dados

Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio para garantir a integridade do sistema.

| Classe | Atributo | Tipo | Descrição | Regras/Restrições |
| :--- | :--- | :--- | :--- | :--- |
| **Aluno** | nome | String(100) | Nome completo do discente. | Obrigatório. |
| | email | String(100) | Email para login e notificações. | Obrigatório, Único. |
| | matricula | String(50) | Identificador único do aluno. | **Chave Primária (PK)**. |
| **Curso** | nome_curso | String(100) | Nome do curso onde o aluno está matriculado. | Obrigatório. |
| | id_curso | String(20) | Código identificador do curso. | **Chave Primária (PK)**. |
| **Historico** | id_historico | String(50) | Identificador do registro acadêmico. | **Chave Primária (PK)**. |
| | id_aluno | String(50) | Vinculação com a matrícula do aluno. | **Chave Estrangeira (FK)**. |
| | lista_notas | Text | Registro de menções e disciplinas cursadas. | Opcional. |
| **Servidor** | nome_servidor | String(100) | Nome do funcionário ou professor. | Obrigatório. |
| | id_servidor | String(50) | Registro funcional do servidor. | **Chave Primária (PK)**. |
| | cargo_atual | String(100) | Informa o cargo e funções do servidor. | Generalização. |
| | historico_aulas| Text | Registro de aulas e matérias administradas. | Opcional. |
| **Cargo** | id_cargo | String(50) | Identificador da função. | **Chave Primária (PK)**. |
| | carga_horaria | String(100) | Organização das horas semanais de trabalho. | Obrigatório. |
| **Penalidade** | id_penalidade | String(50) | Identificador da punição. | **Chave Primária (PK)**. |
| | tipo_penalidade| String(100) | Relata se a falta é grave ou não. | Opcional. |
| | tempo_duracao | String(100) | Quantidade de tempo da penalidade aplicada. | Opcional. |
| **Infração** | id_infracao | String(50) | Identificador do incidente. | **Chave Primária (PK)**. |
| | descricao | String(100) | Relato do tipo de infração cometida. | Obrigatório. |
| | gravidade | String(50) | Informa se a infração é grave ou leve. | Obrigatório. |

---

## 5. Diagrama de Classes

Abaixo está a representação visual das classes e seus relacionamentos (Renderizado via Mermaid).

```mermaid
classDiagram
    class Aluno {
        +String nome
        +String matricula
        +String email
    }
    class Curso {
        +String nome_curso
        +String id_curso
    }
    class Servidor {
        +String nome_servidor
        +String cargo_atual
        +String historico_aulas
    }
    class Historico {
        +String id_historico
        +Text lista_notas
    }
    class Penalidade {
        +String tipo_penalidade
        +String tempo_duracao
    }
    class Infracao {
        +String descricao
        +String gravidade
    }

    Aluno "1" -- "1" Historico : possui
    Aluno "*" -- "1" Curso : matriculado
    Servidor "1" -- "*" Cargo : exerce
    Aluno "1" -- "*" Infracao : comete
    Infracao "1" -- "1" Penalidade : gera
#

#5 . Diagrama de classes 
<img width="864" height="897" alt="Captura de tela 2026-02-14 143648" src="https://github.com/user-attachments/assets/0c5037ee-717c-4056-8e68-b93313149d3f" />
