# Estuda+

**Assistente de estudos local para desktop**, feito em Python. O Estuda+ reúne tarefas, sessões de foco, histórico e um chat que pode usar Ollama localmente ou, se configurado, Gemini e OpenAI.

> Projeto escolar em evolução. Os dados do aplicativo ficam no computador em que ele é executado; ainda não há sincronização entre dispositivos nem serviço de servidor.

## Funcionalidades

- **Contas:** cadastro e login, bloqueio temporário após tentativas inválidas, recuperação de senha por e-mail e exclusão de conta com confirmação.
- **Tarefas:** criar, editar, excluir e filtrar tarefas; definir prazo, prioridade, subtarefas e lembretes.
- **Foco:** iniciar, pausar, retomar e encerrar sessões de estudo, com histórico e métricas.
- **Chat com IA:** manter conversas, reenviar mensagens que falharam e receber sugestões de etapas. As sugestões só viram subtarefas depois de serem aceitas pelo estudante.
- **Painel e histórico:** acompanhar tarefas, tempo de foco e atividade recente.
- **Notificações:** consultar avisos dentro do aplicativo e marcá-los como lidos.
- **Administração:** habilitar ou desabilitar o assistente e definir o limite diário de respostas.

Lembretes e avisos aparecem dentro do aplicativo. O processamento de lembretes depende de o Estuda+ estar aberto; e-mails de recuperação e envio de lembretes exigem configuração SMTP.

## Tecnologias e arquitetura

- Python e **PySide6 / Qt Widgets** para a interface desktop.
- **SQLite** para persistência local e migrações de esquema.
- Serviços separados por domínio e adaptadores independentes para IA e e-mail.
- `unittest` para os testes automatizados. Os testes usam banco em memória e provedores simulados; não precisam de chaves reais.

![Diagrama de componentes do Estuda+](docs/uml/diagrama_componentes.png)

O ponto de entrada é `app.py`. A interface em `estuda/ui.py` coordena os serviços de autenticação, tarefas, chat, foco e notificações. `estuda/integrations/` contém os adaptadores dos provedores de IA e do SMTP.

## Requisitos

- Windows ou outro sistema compatível com PySide6.
- Python **3.10 ou superior**. O projeto foi verificado no ambiente Python 3.14.
- Para usar o chat local: Ollama instalado, em execução, e um modelo baixado.
- Para usar Gemini, OpenAI ou e-mail: credenciais e acesso ao serviço correspondente.

## Instalação e execução

No PowerShell, na pasta do repositório:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python app.py
```

Na primeira execução, crie uma conta pela tela inicial. O aplicativo cria e atualiza o banco local `assistente_estudos.db` automaticamente.

No PyCharm, abra este repositório como projeto, selecione o interpretador em `.venv` e execute `app.py`. Para configurar uma integração, adicione as variáveis de ambiente à configuração de execução e reinicie o aplicativo.

## Configuração do chat com IA

O ADR 0001 registra o **Ollama local** como opção escolhida para evitar depender de um provedor pago. Para usá-lo, instale o Ollama e baixe o modelo padrão:

```powershell
ollama pull llama3.2
$env:ESTUDA_AI_PROVIDER = "ollama"
$env:OLLAMA_HOST = "http://localhost:11434"
python app.py
```

`OLLAMA_HOST` é opcional quando o serviço está no endereço padrão. `ESTUDA_AI_MODEL` também é opcional; o padrão do cliente Ollama é `llama3.2`. O modelo precisa estar baixado no Ollama.

Gemini e OpenAI também podem ser selecionados explicitamente. Essas opções exigem uma chave própria e podem estar sujeitas a cotas ou cobrança do fornecedor.

### Gemini

```powershell
$env:ESTUDA_AI_PROVIDER = "gemini"
$env:GEMINI_API_KEY = "sua-chave"
# Opcional: o padrão configurado no projeto é gemini-3.8-flash
$env:ESTUDA_AI_MODEL = "gemini-3.8-flash"
python app.py
```

### OpenAI

```powershell
$env:ESTUDA_AI_PROVIDER = "openai"
$env:OPENAI_API_KEY = "sua-chave"
# Opcional: o padrão configurado no projeto é gpt-4o-mini
$env:ESTUDA_AI_MODEL = "gpt-4o-mini"
python app.py
```

`ESTUDA_AI_MODEL` é compartilhada pelos adaptadores: use o nome de modelo correspondente ao provedor selecionado. Se `ESTUDA_AI_PROVIDER` não for definida, o aplicativo tenta selecionar Gemini quando encontra `GEMINI_API_KEY`, depois OpenAI quando encontra `OPENAI_API_KEY`, depois Ollama quando encontra `OLLAMA_HOST` ou um serviço local ativo; sem essas opções, prepara o cliente Gemini, que precisará de uma chave para responder.

Sem um provedor configurado ou disponível, o restante do aplicativo continua utilizável; o chat informa a indisponibilidade e mantém a mensagem para reenvio. Não salve chaves no código, no banco ou em commits.

## Configuração opcional de e-mail

SMTP é usado para recuperação de senha e para os lembretes de tarefa que forem configurados para enviar e-mail.

| Variável | Uso |
|---|---|
| `ESTUDA_SMTP_HOST` | Servidor SMTP |
| `ESTUDA_SMTP_PORT` | Porta; padrão `587` |
| `ESTUDA_SMTP_USER` | Usuário SMTP, se necessário |
| `ESTUDA_SMTP_PASSWORD` | Senha SMTP, se necessário |
| `ESTUDA_SMTP_FROM` | Endereço remetente; por padrão usa o usuário SMTP |
| `ESTUDA_SMTP_SSL` | Defina `true` para TLS implícito; caso contrário, o cliente usa STARTTLS |

O link de recuperação abre o fluxo de redefinição no Estuda+ em execução neste computador. Mantenha o aplicativo aberto ao usar o link.

Para criar a primeira conta como administradora, defina `ESTUDA_ADMIN_EMAIL` com o e-mail desejado **antes de cadastrar essa conta**. Remova a variável depois do cadastro, especialmente em computadores compartilhados.

## Testes

Execute a suíte completa no terminal do repositório:

```powershell
python -m unittest discover -s tests -v
```

Os testes abrangem serviços, migrações, adaptadores e fluxos da interface. A suíte não chama provedores reais nem SMTP.

## Dados e privacidade

- O banco `assistente_estudos.db` e o log `estuda.log` são arquivos locais e estão excluídos do Git. Faça cópias de segurança dos dados com o aplicativo fechado.
- Novas senhas são armazenadas usando hashes scrypt com salt; não ficam em texto puro.
- O chat limita o contexto enviado às 20 mensagens mais recentes e tenta remover o nome, e-mails e credenciais reconhecíveis. Evite inserir dados pessoais desnecessários.
- Com Ollama, as chamadas de IA são feitas ao serviço local configurado. Gemini e OpenAI recebem o contexto sanitizado pela rede, sujeito às políticas de cada provedor.
- O log não deve conter senhas, chaves ou conteúdo de conversa. Evite compartilhá-lo junto com outros arquivos locais.

## Estrutura do repositório

```text
.
├── app.py                         # Inicialização da aplicação desktop
├── requirements.txt               # Dependências Python
├── estuda/
│   ├── ui.py                       # Interface PySide6
│   ├── database.py                 # SQLite e migrações
│   ├── authentication.py           # Contas e autenticação
│   ├── tasks.py                    # Tarefas, subtarefas e lembretes
│   ├── ai_chat.py                  # Conversas e propostas de etapas
│   ├── focus_sessions.py            # Sessões de foco e métricas
│   ├── notifications.py             # Avisos do aplicativo
│   └── integrations/
│       ├── ai.py                    # Contrato comum e seleção do provedor
│       ├── openai.py                # Adaptador OpenAI
│       ├── gemini.py                # Adaptador Gemini
│       ├── ollama.py                # Adaptador Ollama local
│       └── email.py                 # Adaptador SMTP
├── tests/                           # Testes unittest de serviços e interface
└── docs/
    ├── adr/                         # Registros de decisões arquiteturais
    ├── specs/requisitos/            # Requisitos funcionais e não funcionais
    ├── implementation/              # Plano SDD e relatório de verificação
    └── uml/                         # Diagramas do sistema
```

## Documentação do projeto

- [Registros de decisões arquiteturais (ADRs)](docs/adr/)
- [Requisitos](docs/specs/requisitos/)
- [Plano SDD](docs/implementation/plano-sdd.md)
- [Relatório de verificação](docs/implementation/relatorio-verificacao.md)
- [Diagramas UML](docs/uml/)
