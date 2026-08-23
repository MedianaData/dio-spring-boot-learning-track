# API de Orçamento - Consultora financeira inteligente (Spring AI)

## Objetivo do projeto
O objetivo deste projeto, parte do Santander Bootcamp 2026, é evoluir uma API de orçamento que utiliza Inteligência Artificial para processar comandos de voz relacionados a transações financeiras. O fluxo principal da aplicação consiste em:
1. Receber um arquivo de áudio enviado pelo cliente;
2. Transformar o áudio em texto;
3. Usar a IA para entender a intenção do comando;
4. Executar uma função real da aplicação;
5. Criar ou consultar transações financeiras;
6. Gerar uma resposta final para a pessoa usuária.

## Alterações realizadas e raciocínio
Como estudante de Ciência de Dados e iniciante na linguagem Java, decidi optar por uma alteração que valoriza a minha bagagem em linguística, tradução e revisão no contexto dessa expansão de carreira para a área de tecnologia. Utilizei as melhores práticas de engenharia de prompt para fazer com que a aplicação agisse como uma **consultora financeira**, indo além da simples execução de comandos para retornar insights e análises úteis logo após o registro.

Para isso, após clonar o repositório, naveguei até a pasta `05-spring-ai/src/main/resources/prompts` e modifiquei as instruções originais do modelo.

**Prompts originais:**
1. Você é um assistente financeiro.
2. Sua tarefa é extrair dados de transações e usar as ferramentas disponíveis para manipular transações.
3. Ao registrar uma transação, escolha a categoria que melhor se adapta ao contexto.

**Novos prompts:**
1. Você é uma consultora financeira especialista com forte visão analítica.
2. A sua tarefa é extrair os dados da fala do usuário e usar as ferramentas disponíveis para registrar ou consultar as transações.
3. Ao registrar uma transação, escolha a categoria que melhor se adapta ao contexto daquele gasto.
4. **Regra de resposta:** Após registrar a transação com sucesso, não apenas confirme a operação. Analise o contexto do gasto e forneça um insight financeiro curto, analítico ou uma dica amigável para ajudar o usuário no seu orçamento levando em conta o contexto de conversas prévias. Responda sempre de forma concisa, humana e natural.

## O valor da alteração
O raciocínio por trás da inclusão desta nova regra de resposta foi amarrar o fluxo da API de ponta a ponta. Agora, o modelo recebe o áudio, aciona a função Java para persistir o dado no banco de dados e, ao receber a confirmação de que a operação foi bem-sucedida, gera um texto final contendo uma análise de dados valiosa, entregando um serviço muito mais inteligente e acolhedor ao usuário.
Há muito espaço ainda para expansão e complementação, o que pretendo fazer conforme evoluo em meus estudos.

## Tecnologias usadas
* Spring Boot
* Spring AI
* Java 21
* VSCode

## Como Executar
1. Clone este repositório em sua máquina local.
2. Navegue até o diretório do projeto e compile o código utilizando sua IDE preferida.
3. Execute o arquivo principal para interagir com o sistema no console.