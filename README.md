# Agente de Tarefas no Trello com Google ADK

Agente de IA desenvolvido em Python com o **Google Agent Development Kit (ADK)** e **Gemini** (`gemini-3.5-flash-lite`) que organiza tarefas do dia diretamente em um quadro do **Trello** por meio de conversa.

Projeto desenvolvido para o desafio da DIO (*Criando um agente para automatizar um fluxo de trabalho*).

---

## O que o agente faz e quais ferramentas ele tem

Ao iniciar a conversa, o agente consulta a data e hora atuais, pergunta quais são as tarefas do dia e executa ações reais no Trello usando funções Python registradas como ferramentas:

| Ferramenta | Função |
| --- | --- |
| `get_temporal_context` | Retorna a data e hora atual para contextualizar as tarefas do dia. |
| `adicionar_tarefa` | Cria um novo card na lista **A fazer** com nome, descrição e data de vencimento. |
| `listar_tarefas` | Lista todos os cards do quadro ou filtra por status (`a fazer`, `em andamento`, `concluído`). |
| `mudar_status_tarefa` | Move um card entre as listas **A fazer**, **Em andamento** e **Concluído**. |
| `remover_tarefa` | Exclui um card pelo nome no quadro informado. |

---

## Como configurar o Trello e as credenciais

1. **Crie o quadro no Trello** chamado `DIO` (ou informe outro nome durante a conversa) com as listas:
   - `A fazer`
   - `Em andamento`
   - `Concluído`
2. **Gere suas credenciais do Trello** no portal de Power-Ups/Desenvolvedor:
   - Crie um novo aplicativo selecionando **"Meu aplicativo não usa recursos de Power-up"**.
   - Copie a **API Key** e o **API Secret**.
   - Gere e autorize um **Token** de acesso.
   - 
3. **Gere sua chave do Gemini** gratuita no Google AI Studio.

4. **Configure o ambiente local:**
   ```bash
   python -m venv .lab-dio
   # Windows (PowerShell):
   .lab-dio\Scripts\Activate.ps1
   # Linux/Mac:
   source .lab-dio/bin/activate

   pip install -r requirements.txt
