# Assistente de Turismo — Picuí

## Como funciona

O chatbot é atendido pelo endpoint Django `/chatbot/`. Ele mantém respostas básicas quando a variável `GEMINI_API_KEY` não está configurada. Quando a chave está disponível, o backend envia a pergunta ao Google Gemini e devolve a resposta ao navegador.

O modelo padrão é `gemini-3.6-flash`; é possível selecionar outro modelo disponível definindo `GEMINI_MODEL` no ambiente do servidor. A chave nunca deve ser colocada no JavaScript, em arquivos versionados ou no GitHub.

## Escopo atual

O assistente responde perguntas públicas sobre:

- uso do aplicativo e do guia turístico;
- cadastro público de empreendimentos;
- mapa e atrativos turísticos de Picuí;
- informações presentes no contexto público configurado para o assistente.

Ele não acessa o banco de dados, cadastros individuais, status privados nem o Dashboard do gerente. Não aprova ou reprova empreendimentos. Não deve inventar coordenadas, horários, preços, contatos ou regras de CADASTUR; informações ausentes devem ser confirmadas com a equipe de Turismo.

## Privacidade e confiabilidade

Quando o Gemini está ativo, o texto digitado no chat é enviado ao Google para gerar uma resposta. O assistente não inclui automaticamente informações do formulário, dados pessoais ou registros do painel. O sistema rejeita mensagens que aparentem conter CPF, CNPJ, e-mail ou telefone, mas os usuários também devem evitar senhas e outros dados pessoais. O aviso aparece na página do chatbot e no aviso de privacidade.

As respostas são automáticas e podem conter erros. Informações importantes devem ser verificadas com a equipe de Turismo ou nos canais oficiais da Prefeitura.

## Configuração da hospedagem

Configure `GEMINI_API_KEY` como segredo no ambiente da hospedagem. Opcionalmente, configure `GEMINI_MODEL`. Sem a chave, o chatbot permanece no modo básico; com uma chave inválida ou falha da API, o sistema informa indisponibilidade em vez de apresentar uma resposta como se fosse gerada pela IA.

Não envie a chave por chat, e-mail ou commit. Configure-a diretamente no gerenciador de segredos do provedor de hospedagem.
Antes de habilitar a integração publicamente, configure cotas e monitoramento de consumo na conta Google usada para a API.

## Evolução futura

LangChain ou RAG podem ser considerados se o assistente precisar pesquisar um conjunto maior de documentos oficiais, com fontes e atualização controlada. Para o escopo atual, a chamada direta do Django à API Gemini evita manter outro servidor e outra camada de ORM.
