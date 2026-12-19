# David Alexander

Construo produtos e automações com IA para problemas de negócio. Venho do mercado financeiro, onde passei 3 anos no Itaú Personnalité, e hoje uso IA para tirar ideias do papel e transformá-las em algo que funciona.

## Em destaque

- **[Prumo](https://github.com/DavidChange/prumo)**: copiloto de atendimento para uma fintech fictícia, com API no ar ([documentação](https://prumo-283v.onrender.com/docs); o primeiro acesso pode levar cerca de um minuto). Classifica chamados, responde perguntas da gestão com um agente SQL em LangGraph e sugere respostas citando a política da empresa (RAG). O agente acertou 30 de 30 perguntas, e a defesa contra prompt injection reduziu de 4 para 0, em 15, os ataques que funcionavam. Cada versão traz também estimativa de valor, plano de implantação e treinamento.
- **[Extrato com IA](https://github.com/DavidChange/projeto-02-analisador-extrato)**: app em Streamlit ([online](https://extrato-com-ia-david.streamlit.app/)) que categoriza um extrato bancário com Gemini e faz todas as contas com pandas. A IA não escreve valores: o código calcula e confere cada número. Na base sintética, 305 de 307 transações bateram com o gabarito.
- **[Triagem de e-mails com IA](https://github.com/DavidChange/projeto-01-triagem-emails)**: fluxo em n8n + Gemini que lê uma caixa do Gmail, mascara CPF e telefone, classifica cada e-mail e manda para a fila certa. Resposta fora do formato vai para revisão humana. Testado com gabarito e com tentativa de prompt injection.

Também construí o [BLINK](https://github.com/DavidChange/blink-dst-mod), um mod publicado na Steam Workshop com cerca de 40 versões e testes automatizados, e o [OfereceAí](https://github.com/DavidChange/OfereceAi), um MVP de marketplace inverso.

**Ferramentas nos projetos:** Python, pandas, SQL, PostgreSQL (pgvector), LangGraph, FastAPI, Docker, LangFuse, MCP, n8n, API do Gemini, Streamlit, pytest.

Cada repositório tem um DEVLOG com as decisões, os erros e o que ficou de fora.

📫 [LinkedIn](https://www.linkedin.com/in/david-alexander-vicoso-ascencao/) · davalexdata@gmail.com
