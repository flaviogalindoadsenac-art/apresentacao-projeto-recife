# Apresentação — Projeto Integrador Recife

Apresentação pública e interativa do Projeto Integrador **Chuvas e registros da Defesa Civil no Recife**, desenvolvido por Flavio Galindo.

## Acessar
- Site: https://flaviogalindoadsenac-art.github.io/apresentacao-projeto-recife/
- Repositório desta apresentação: https://github.com/flaviogalindoadsenac-art/apresentacao-projeto-recife

## Escopo acadêmico
A entrega utiliza a **Opção C: notebook com storytelling no Google Colab, Python e Matplotlib**. A página HTML é complementar e não substitui o notebook técnico.

O recorte final considera exclusivamente:
- medições pluviométricas do CEMADEN;
- registros administrativos da Defesa Civil do município do Recife.

Mobilidade/GTFS e Power BI Desktop não integram o escopo desta entrega.

## Conteúdo da apresentação
A página apresenta cinco análises com indicadores e gráficos:
1. evolução mensal dos registros da Defesa Civil;
2. categorias de ocorrência após auditoria e consolidação de variantes de grafia;
3. distribuição territorial por bairro em 2022 e 2024;
4. cobertura das medições CEMADEN e coincidência temporal entre fontes;
5. correlação exploratória nos dias coincidentes.

Os números e interpretações foram transcritos dos outputs do Notebook 07. A visualização do coeficiente de correlação é uma escala ilustrativa, não substitui o gráfico de dispersão do notebook.

## Como apresentar
1. Abra o site publicado.
2. Use **Iniciar apresentação** para ouvir a introdução.
3. Navegue pelas cinco análises.
4. Na seção de perguntas, escolha um tópico ou digite uma pergunta.
5. A narração usa a síntese de voz disponível no navegador. O reconhecimento de fala depende do dispositivo e do navegador.

## Tecnologia e limites
HTML, CSS e JavaScript estáticos; sem API paga, sem backend e sem IA generativa livre. As respostas são guiadas por tópicos documentados. A voz é sintetizada localmente pelo navegador quando disponível.

O avatar é uma ilustração derivada de fotografia de referência mantida em repositório privado. Somente a ilustração foi incorporada à página; a fotografia original não foi publicada.

## Privacidade
Este repositório é público. Não adicionar fotografias pessoais, banco SQLite, arquivos brutos, endereços, credenciais ou informações privadas. A documentação técnica completa e os dados permanecem no repositório privado do projeto.

## Resultados apresentados
- 170.598 registros da Defesa Civil;
- 114.260 medições CEMADEN;
- 28 estações e 126 combinações estação-mês;
- 153 dias coincidentes entre as fontes;
- correlação de Pearson exploratória de 0,210 em 153 dias.

Os registros administrativos não medem diretamente vulnerabilidade ou gravidade. Ausência de leitura não significa chuva zero. A soma das medidas de diferentes estações não representa a precipitação média espacial municipal. Correlação não demonstra causalidade. O estudo não deve ser generalizado para toda a Região Metropolitana.

## Documentação técnica
O Notebook 07 está no repositório privado do projeto:
https://github.com/flaviogalindoadsenac-art/projeto-integrador-analise-dados-recife/blob/main/notebooks/07_storytelling_chuvas_defesa_civil.ipynb

O acesso depende de autorização ao repositório privado. A página pública é um resumo de comunicação e não contém a fotografia original, o banco, dados brutos ou documentação privada.

## Hospedagem
O workflow `.github/workflows/pages.yml` publica o conteúdo estático no GitHub Pages após commits na branch `main`.

## Mensagem de encerramento

Página complementar de agradecimento à instrutora Wanessa Nicolly e aos colegas da turma, com identidade visual alinhada à apresentação principal e narração opcional pelo navegador:

https://flaviogalindoadsenac-art.github.io/apresentacao-projeto-recife/encerramento.html
