# P.E.T.E.R. — Personal Electronic Technology and Executive Resource

Um assistente virtual pessoal desenvolvido em Python, com inteligência artificial local, comandos por voz e interface futurista.

Inspirado nos assistentes virtuais de ficção científica, o P.E.T.E.R. foi criado para tornar a interação com o computador mais inteligente, natural e produtiva.

## ✨ Funcionalidades

### 🤖 Inteligência Artificial
- Conversação utilizando modelos locais através do Ollama.
- Dois modelos: um rápido para tarefas cotidianas e outro mais avançado para programação e tarefas complexas.
- Respostas em tempo real, com geração de texto e voz simultâneas.
- Auxílio com programação, documentação, escrita e resolução de problemas.

### 🎙️ Assistente por Voz
- Ativação por palavra-chave: "Píter".
- Reconhecimento de comandos e frases longas.
- Respostas com voz masculina.
- Conversação contínua por voz.

### 📅 Organização e Produtividade
- Gerenciamento de tarefas e compromissos.
- Lembretes com notificações e avisos por voz.
- Briefing diário com informações relevantes.
- Resumos do dia e da semana.

### 🎯 Hábitos e Rotina
- Acompanhamento de hidratação.
- Registro de exercícios e atividades físicas.
- Monitoramento de corrida, musculação e suplementação.
- Sequência de dias e lembretes personalizados.

### 💻 Desenvolvimento
- Execução de projetos por comandos de voz.
- Integração com Git e GitHub.
- Explicação de erros e auxílio na programação.
- Geração de README, testes e documentação.
- Backup e gerenciamento de projetos.

### 🖥️ Controle do Computador
- Abertura de programas e sites.
- Integração com Spotify.
- Gerenciamento de arquivos.
- Ditado e área de transferência.
- Diagnóstico básico do computador.

### 🔐 Segurança
- Confirmação antes de executar ações sensíveis.
- Proteção de senha utilizando PBKDF2.
- Criptografia de tokens com Windows DPAPI.
- Servidor local protegido por autenticação.

## 🛠️ Tecnologias

- **Python 3.10+** — Linguagem principal.
- **Ollama** — Execução de modelos de IA localmente.
- **Qwen** — Modelos de inteligência artificial.
- **Microsoft Edge** — Reprodução de voz.
- **Windows 10/11** — Ambiente de execução.

## ⚙️ Requisitos

- Windows 10 ou 11.
- Python 3.10 ou superior.
- Ollama instalado.
- Microsoft Edge.
- Google Chrome.
- 16 GB de RAM recomendados.

Modelos utilizados:

```bash
ollama pull qwen3.5:2b
ollama pull qwen3.5:4b
```

## 🚀 Instalação

1. Instale o [Python](https://www.python.org/downloads/).
2. Instale o [Ollama](https://ollama.com/download).
3. Baixe os modelos indicados acima.
4. Clone o repositório:

```bash
git clone https://github.com/Anna-hub19/P.E.T.E.R.git
```

5. Entre na pasta do projeto:

```bash
cd P.E.T.E.R
```

6. Inicie o assistente:

```bash
python peter_v2.py
```

## 🔒 Privacidade

O P.E.T.E.R. prioriza o processamento local. Suas tarefas, hábitos, notas, configurações e memória ficam armazenados no próprio computador, em `~/.peter`.

Algumas funcionalidades opcionais utilizam serviços externos, como notícias, previsão do tempo, Spotify e GitHub.

## 👨‍💻 Autor

**Anna Beatriz**

Desenvolvido como projeto pessoal de exploração de inteligência artificial, automação e interação entre humanos e computadores.

---

*P.E.T.E.R. — Your Personal Electronic Technology and Executive Resource.*
