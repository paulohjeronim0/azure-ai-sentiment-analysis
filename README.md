# Análise de Sentimentos com Azure AI Language

Projeto desenvolvido para o desafio da DIO sobre análise de sentimentos e mineração de opiniões com Azure AI Language. O objetivo é documentar um experimento prático de NLP, organizar sentenças de teste, registrar resultados reais obtidos no Azure e extrair aprendizados para portfólio.

> Autor: Paulo Henrique Jeronimo da Silva

## Descrição do Projeto

Este repositório apresenta uma estrutura completa para executar e documentar um experimento de análise de sentimentos usando o recurso Azure AI Language. A proposta é enviar sentenças em português para o serviço, observar a classificação de sentimento retornada e registrar os percentuais de confiança associados a sentimentos positivos, neutros e negativos.

O projeto foi preparado para servir como entrega do desafio da DIO e também como material de portfólio, com documentação clara, roteiro de execução, espaço para screenshots reais e um template de resultados.

## Objetivos

- Aplicar conceitos de Processamento de Linguagem Natural em um caso prático.
- Testar sentenças positivas, negativas, neutras, ambíguas, mistas e irônicas.
- Registrar os resultados reais retornados pelo Azure AI Language sem inventar percentuais.
- Documentar insights sobre comportamento do modelo após a execução.
- Criar um repositório profissional, organizado e reutilizável para estudos futuros.

## Análise de Sentimentos e NLP

Análise de sentimentos é uma tarefa de NLP, ou Processamento de Linguagem Natural, usada para identificar a polaridade emocional de um texto. Em geral, o texto pode ser classificado como positivo, negativo, neutro ou misto, dependendo das palavras, do contexto e da intenção percebida.

Em cenários reais, essa técnica ajuda a transformar opiniões escritas em dados analisáveis. Comentários de clientes, avaliações de produtos, mensagens de suporte, pesquisas de satisfação e publicações em redes sociais podem ser processados para indicar tendências de satisfação, frustração ou neutralidade.

O Azure AI Language oferece recursos prontos para esse tipo de análise, retornando classificações e pontuações de confiança para cada sentimento. Neste projeto, os resultados devem ser preenchidos somente depois da execução real no Azure.

## Tecnologias Utilizadas

- Azure AI Language
- Azure Language Studio
- Git e GitHub
- Markdown
- DIO como plataforma do desafio

## Estrutura do Repositório

```text
.
|-- README.md
|-- docs/
|   `-- roteiro-execucao.md
|-- images/
|   `-- README.md
|-- inputs/
|   `-- sentencas.txt
`-- outputs/
    `-- resultados.md
```

- [inputs/sentencas.txt](inputs/sentencas.txt): sentenças que serão usadas no experimento.
- [outputs/resultados.md](outputs/resultados.md): tabela para registrar classificações e percentuais após a execução.
- [images/README.md](images/README.md): orientações para adicionar screenshots reais sem expor credenciais.
- [docs/roteiro-execucao.md](docs/roteiro-execucao.md): checklist completo para executar o experimento no Azure e finalizar a entrega na DIO.

## Processo Realizado

1. Definição do objetivo do experimento: analisar sentimentos em frases variadas usando Azure AI Language.
2. Organização do arquivo de entrada com sentenças em português.
3. Criação de um template para registro dos resultados, mantendo classificações e percentuais como pendentes.
4. Documentação dos screenshots que devem ser adicionados após a execução real.
5. Criação de um roteiro de execução para apoiar a reprodução do experimento no Azure.
6. Preparação do repositório para publicação no GitHub e uso como material de portfólio.

## Sentenças Utilizadas

As categorias abaixo indicam a intenção de diversidade do conjunto de teste. Elas não representam o resultado real do Azure.

| ID | Sentença | Papel no teste |
| --- | --- | --- |
| 1 | O atendimento foi rápido, gentil e resolveu meu problema na primeira tentativa. | Positiva |
| 2 | A interface do sistema é intuitiva e deixou a experiência muito agradável. | Positiva |
| 3 | O aplicativo travou várias vezes e perdi parte do meu trabalho. | Negativa |
| 4 | Fiquei frustrado com a demora na resposta do suporte. | Negativa |
| 5 | O pedido foi entregue ontem às 14h, conforme registrado no sistema. | Neutra |
| 6 | A reunião foi remarcada para sexta-feira, sem outras alterações. | Neutra |
| 7 | O produto é bonito, mas não sei se vale o preço cobrado. | Ambígua |
| 8 | A entrega chegou antes do prazo, porém a embalagem veio danificada. | Elogio e crítica |
| 9 | O restaurante tem um ambiente agradável, mas a comida deixou a desejar. | Elogio e crítica |
| 10 | Excelente, mais uma atualização que quebrou o que estava funcionando perfeitamente. | Ironia |
| 11 | Talvez o novo processo ajude, mas ainda tenho dúvidas sobre a sua eficiência. | Ambígua |
| 12 | Não tenho opinião formada sobre o serviço até testar por mais tempo. | Neutra |

## Insights

Antes da execução, espera-se que frases objetivamente positivas ou negativas sejam classificadas com maior confiança. Já frases ambíguas, irônicas ou com elogio e crítica na mesma sentença podem exigir uma leitura mais cuidadosa dos percentuais.

Os insights finais devem ser registrados em [outputs/resultados.md](outputs/resultados.md) somente após a análise real no Azure, considerando as classificações e pontuações retornadas pela ferramenta.

## Possibilidades de Aplicação

- Monitoramento de satisfação de clientes.
- Análise de avaliações de produtos e serviços.
- Triagem de comentários em canais de suporte.
- Acompanhamento de percepção de marca em redes sociais.
- Priorização de feedbacks negativos em operações de atendimento.
- Estudos acadêmicos e treinamentos sobre NLP.

## Possíveis Evoluções

- Automatizar o envio das sentenças para a API do Azure AI Language.
- Exportar os resultados para CSV ou JSON.
- Criar gráficos com a distribuição dos sentimentos.
- Comparar resultados entre diferentes ferramentas de NLP.
- Adicionar um notebook explicando cada etapa do experimento.
- Construir uma interface simples para testar novas sentenças.

## Arquitetura Conceitual

```mermaid
flowchart LR
    A["Sentenças em inputs/sentencas.txt"] --> B["Azure Language Studio"]
    B --> C["Azure AI Language"]
    C --> D["Classificação e percentuais de sentimento"]
    D --> E["outputs/resultados.md"]
    E --> F["Insights e entrega do desafio DIO"]
```

## Checklist da Entrega

- [x] README completo em português.
- [x] Arquivo de sentenças criado em [inputs/sentencas.txt](inputs/sentencas.txt).
- [x] Template de resultados criado em [outputs/resultados.md](outputs/resultados.md).
- [x] Orientações para screenshots criadas em [images/README.md](images/README.md).
- [x] Roteiro de execução criado em [docs/roteiro-execucao.md](docs/roteiro-execucao.md).
- [ ] Executar a análise real no Azure AI Language.
- [ ] Preencher classificações e percentuais reais em [outputs/resultados.md](outputs/resultados.md).
- [ ] Adicionar screenshots reais na pasta `images/`.
- [ ] Revisar os insights finais após a execução.
- [ ] Enviar o link do repositório na plataforma da DIO.

## Conclusão

Este repositório foi estruturado para documentar o desafio da DIO de análise de sentimentos com Azure AI Language de forma clara e profissional. A etapa de preparação está pronta; os resultados, percentuais, screenshots e conclusões finais dependem da execução real no Azure e devem ser preenchidos posteriormente para preservar a fidelidade da entrega.
