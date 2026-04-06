# PS IA Academy- Atu "IA" lize-se
Newsletter semanal automatizada de IA — coleta, filtra e resume notícias de 8 fontes globais usando Google Gemini e n8n

## Sobre o Projeto
O projeto é um fluxo de automação construído no n8n feito para atuar como um curador inteligente de notícias de tecnologia e Inteligência Artificial. O desafio exigia transformar a fragmentação de notícias em uma oportunidade de disseminação de conhecimento. Dessa forma, ele coleta artigos de diferentes portais via RSS e utiliza o Google Gemini para analisar, classificar e apontar a relevância para cada notícia. Por fim, gera uma newsletter semanal. Além disso, a automação possui também uma memória que guarda tendências e contextos de semanas anteriores para gerar insights mais profundos.

## Funcionalidades Principais
* **Coleta de diversas fontes:** Extrai automaticamente as últimas notícias de 8 fontes internacionais: TechCrunch (EUA), NYT Technology (EUA), BBC Technology (Reino Unido), arXiv AI (global), SCMP (China), Heise (Alemanha), The Next Web (Europa) e Xataka (Espanha).
* **Análise com IA:** Lê o conteúdo das notícias e as classifica em categorias específicas.
* **Filtro de Relevância:** Atribui uma pontuação para cada notícia, garantindo que apenas os artigos mais importantes e principais passem para a newsletter.
* **Geração de Insights e Tendências:** Compara as notícias da semana atual com o histórico armazenado para identificar a tendência da semana.
* **Formatação de Newsletter:** Agrupa os artigos por categoria e deixa tudo pronto para ser enviado por e-mail.
* **Histórico:** Salva os destaques, tendências e contagem de categorias de cada execução no banco de dados para ser utilizado no contexto da próxima semana.

## Categorias de Classificação
As notícias são automaticamente classificadas em até 15 categorias:

* IA Generativa
* Aprendizado de Máquina
* Visão Computacional
* Desenvolvimento e Software
* Robótica e Hardware
* Aplicações em Saúde
* Aplicações em Finanças
* Aplicações em Meio Ambiente
* Criatividade e Mídia
* Empresas e Negócios
* Pesquisa e Ciência
* Ética em IA
* Governança e Regulação
* Cibersegurança e Defesa
* Educação e Carreira

## Tecnologias e Ferramentas Utilizadas
* **n8n:** Plataforma de automação de fluxos de trabalho.
* **Nós de RSS Feed:** Para leitura dos artigos.
* **Google Gemini:** Processamento de linguagem natural, análise e sumarização.
* **n8n Data Table (Banco de Dados Nativo):** Utilizado como armazenamento interno para guardar o histórico como uma memória, eliminando a necessidade de dependências ou integrações com bancos de dados externos.

## Como o Fluxo Funciona
1.  **Ingestão:** Os nós de RSS buscam as notícias.
2.  **Processamento e Avaliação:** O Agente de IA avalia o título e o resumo de cada notícia, definindo sua categoria e pontuação de relevância.
3.  **Filtragem:** Um nó filtra as notícias, removendo as que não atingem a nota mínima de corte.
4.  **Agrupamento:** As notícias aprovadas são organizadas por categoria.
5.  **Contexto Histórico:** O sistema busca no banco de dados o que foi destaque na semana anterior.
6.  **Geração de Insights:** Com as notícias novas e o contexto antigo, a IA escreve os Destaques da Semana e as Tendências.
7.  **Formatação e Armazenamento:** A newsletter final é gerada e os novos dados são salvos no banco de dados para a próxima semana.

## Pré-requisitos para rodar este fluxo
Para importar e rodar este projeto no seu n8n, você precisará de:
* Instância do n8n rodando.
* Uma chave de API do Google Gemini.
* Criar o banco de dados interno na aba "Data" (Data Table) do n8n com as seguintes colunas: data, destaques, tendencia, insights. Sem essas colunas os nós de leitura e inserção de memória irão falhar.

## Diferenciais
1. **Análise Aprofundada:** Utilizando o *Data Table* nativo do n8n, o sistema salva os destaques de cada semana. Na execução seguinte, a IA cruza as notícias novas com o histórico, gerando a seção de tendência da semana, o que faz ocorrer a identificação de padrões reais.
2. **Contagem Automática por Categoria:** O fluxo possui um script que contabiliza exatamente quantas notícias de cada categoria foram mostradas naquela semana, permitindo visualizar o que foi principal naquela semana.
3. **Notas de Corte:** A IA resume e julga as notícias, dando notas para elas. Apenas artigos que atingem uma nota mínima passam para a newsletter.
4. **Automação de Envio:** O fluxo formata a saída final em texto limpo e estruturado, se conectando a nós de envio (E-mail).
