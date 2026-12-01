# Peter — assistente virtual pessoal

Assistente de voz e texto que roda no seu computador (Python + [Ollama](https://ollama.com)), com interface em painel futurista.
Sem dependências obrigatórias: usa só a biblioteca padrão do Python.

## O que ele faz
- **Conversa e código** com dois modelos locais: um rápido (comandos, conversa leve) e um grande (código, cartas, README, revisões, entrevista).
- **Voz:** chame por "Píter", fale frases longas sem cortar, ele responde em voz masculina e começa a falar enquanto o modelo escreve.
- **Rotina:** tarefas com data e hora, briefing da manhã (tempo, notícias com link e resumo, tarefas), lembretes falados, fechamento do dia e da semana.
- **Hábitos:** água, pausa, alongamento, musculação, corrida (com km), creatina e ômega 3, com sequência de dias, lembretes por horário e cartão clicável.
- **Estudo e carreira:** revisões automáticas (1, 3 e 7 dias), simulador de entrevista, radar e fila de vagas, cartas para vagas. Ele nunca se candidata sozinho.
- **Desenvolvimento:** Git por voz, rodar o projeto, explicar erros, gerar README e testes, backup, GitHub (PRs, issues, notificações).
- **Computador:** diagnóstico, protocolos por voz, arquivos, área de transferência, ditado, Spotify, abrir sites no Chrome.
- **Segurança:** confirmação antes de ações sensíveis, senha falada (PBKDF2), tokens criptografados (DPAPI), servidor local protegido por token e verificação de Host.

## Requisitos
- Windows 10/11, Python 3.10+, [Ollama](https://ollama.com/download).
- Microsoft Edge (a voz masculina "Antônio" só existe nele) e Chrome (para abrir os links).
- Modelos (para 16 GB de RAM e placa de 4 GB):
  ```
  ollama pull qwen3.5:2b
  ollama pull qwen3.5:4b
  ```
- Opcional: `pip install ddgs` (pesquisa na web e radar de vagas) e `pip install pypdf` (ler currículo em PDF).

## Como usar
```
python peter_v2.py              # abre o Peter
python peter_v2.py --hora 8     # simula 8h da manhã para testar o briefing
```
Ou dê dois cliques em `iniciar_peter.bat`. Fechar a janela do Peter encerra também o Edge do Peter, o Ollama e o programa.

Dentro do Peter: botão **?** mostra os comandos mais usados, **⚙** abre as configurações, e `ajuda` no chat lista tudo.

## Onde ficam os dados
Em `~/.peter` (tarefas, hábitos, memória, notas, configurações, log). Nada é enviado para fora do seu computador, exceto as
consultas de tempo (Open-Meteo), notícias (RSS), Spotify e GitHub quando você usa esses recursos.

## Testes
```
python -m unittest -v test_peter
```
Usam uma pasta temporária e redes simuladas.

## Aviso
O Peter usa modelos pequenos que podem errar. Revise cartas, código e textos gerados antes de usar.
Antes de publicar este repositório, confira se não há tokens, caminhos pessoais ou dados seus nos arquivos.