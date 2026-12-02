# MultiGen Tempestade

Simulação em Python de uma decisão de navegação durante uma tempestade. No terminal, você escolhe um navio e acompanha um fluxo com dois agentes: o **Navegador** propõe uma ação e o **Revisor** avalia a proposta. Se o modelo não chegar a uma proposta aprovada em duas rodadas, a decisão vai para o operador.

O exercício explora como usar **LangGraph** para controlar tentativas, passar o feedback entre agentes e pausar o fluxo para revisão humana. Os dois agentes usam o mesmo modelo configurado, com prompts e saídas estruturadas distintas.

## Como funciona

1. A aplicação carrega o navio selecionado de um [cenário local em JSON](src/dados/situacao_tempestade.json).
2. O Navegador sugere alterar a velocidade (`SET_SPEED`) ou não fazer nada (`NO_ACTION`).
3. O Revisor avalia a proposta. No cenário fictício, os limites em tempestade são de 12 nós na rota direta e 15 nós na protegida. A primeira rejeição volta ao Navegador com o motivo da revisão.
4. Na segunda rejeição, o grafo pausa com `interrupt()`. O operador pode recusar ou aprovar a proposta como exceção, informando o motivo. O estado fica em memória enquanto a execução está pausada.

Por exemplo, o **S1-FAROL** começa com velocidade-alvo de 14 nós e está em tempestade numa rota direta. O comportamento esperado é que o Navegador proponha 13 nós, receba o feedback sobre o limite de 12 nós e corrija a proposta. Os valores exemplificam o cenário; a resposta dos agentes pode variar conforme o modelo.

## Rodar localmente

Use Python 3.11 ou mais recente e uma chave de um provedor cujo modelo aceite saída estruturada. Exemplo com Gemini, no PowerShell:

```powershell
git clone https://github.com/isjoaovictor/MultiGen_tempestade.git
cd MultiGen_tempestade
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install langgraph langchain-core pydantic python-dotenv langchain-google-genai
```

Crie um arquivo `.env` na raiz do repositório:

```dotenv
LLM_PROVIDER=google
LLM_MODEL=identificador_do_modelo
GOOGLE_API_KEY=sua_chave
```

Depois, execute:

```powershell
cd src
python -m app.main
```

O adaptador também aceita OpenAI, Groq e Anthropic. As variáveis e os pacotes de cada provedor estão no [guia detalhado](src/README.MD#como-executar).

## Onde olhar no código

- [`src/app/main.py`](src/app/main.py): escolha do navio no terminal e retomada da execução após a decisão do operador.
- [`src/graph/builder.py`](src/graph/builder.py) e [`routing.py`](src/graph/routing.py): montagem do grafo, aprovação, nova tentativa e escalonamento.
- [`src/graph/Node/`](src/graph/Node): proposta e revisão com schemas Pydantic, além da pausa para o operador.

Este é um exercício de simulação. As regras são avaliadas pelo agente revisor; o projeto não executa decisões em embarcações reais. O [Tempest MCP](https://github.com/isjoaovictor/Tempest_MCP) mantém o mesmo cenário e acrescenta um servidor separado para estudar a aplicação de mudanças no estado da frota. O grafo ainda não chama esse servidor.
