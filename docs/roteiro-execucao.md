# Roteiro de Execução do Desafio

Este checklist orienta a execução do experimento de análise de sentimentos com Azure AI Language e a finalização da entrega na DIO.

## 1. Preparar o Repositorio

- [ ] Acessar o repositório no GitHub.
- [ ] Confirmar que os arquivos principais existem:
  - [ ] `README.md`
  - [ ] `inputs/sentencas.txt`
  - [ ] `outputs/resultados.md`
  - [ ] `images/README.md`
  - [ ] `docs/roteiro-execucao.md`
- [ ] Ler as sentenças em [../inputs/sentencas.txt](../inputs/sentencas.txt).
- [ ] Confirmar que há frases positivas, negativas, neutras, ambíguas, mistas e irônicas.

## 2. Preparar o Azure

- [ ] Acessar o portal do Azure com uma conta autorizada.
- [ ] Criar ou selecionar um recurso compativel com Azure AI Language.
- [ ] Conferir região, grupo de recursos e plano de preço antes de continuar.
- [ ] Abrir o Azure Language Studio.
- [ ] Selecionar o recurso correto do Azure AI Language.
- [ ] Verificar se a funcionalidade de análise de sentimentos está disponível.

## 3. Executar a Análise de Sentimentos

- [ ] Abrir a experiência de análise de sentimentos no Azure Language Studio.
- [ ] Copiar as sentenças de [../inputs/sentencas.txt](../inputs/sentencas.txt).
- [ ] Inserir ou carregar as sentenças na ferramenta.
- [ ] Executar a análise.
- [ ] Aguardar a exibição dos resultados.
- [ ] Conferir a classificação geral de cada sentença.
- [ ] Conferir os percentuais de sentimento positivo, neutro e negativo.
- [ ] Registrar qualquer comportamento inesperado.

## 4. Registrar os Resultados

- [ ] Abrir [../outputs/resultados.md](../outputs/resultados.md).
- [ ] Substituir os campos `PENDENTES` pelas classificações reais.
- [ ] Substituir os percentuais `PENDENTES` pelos valores reais exibidos pelo Azure.
- [ ] Manter os resultados exatamente como foram retornados pela ferramenta.
- [ ] Preencher a coluna de observações quando houver ambiguidade, ironia ou classificação inesperada.
- [ ] Escrever os insights na seção "Insights Após a Execução".

## 5. Capturar Screenshots

- [ ] Capturar a configuração do recurso ou projeto usado.
- [ ] Salvar como `images/01-configuracao.png`.
- [ ] Capturar a tela com as sentenças usadas na análise.
- [ ] Salvar como `images/02-analise-sentencas.png`.
- [ ] Capturar a visão geral dos resultados.
- [ ] Salvar como `images/03-resultados.png`.
- [ ] Capturar os detalhes de sentimentos e pontuações.
- [ ] Salvar como `images/04-detalhes-sentimentos.png`.
- [ ] Revisar todas as imagens para garantir que não há chaves, tokens, endpoints sensíveis, e-mails, dados pessoais ou informações de faturamento.

## 6. Revisar a Documentacao

- [ ] Verificar se o README descreve o objetivo do desafio.
- [ ] Confirmar que a estrutura do repositório está atualizada.
- [ ] Validar links internos:
  - [ ] [../README.md](../README.md)
  - [ ] [../inputs/sentencas.txt](../inputs/sentencas.txt)
  - [ ] [../outputs/resultados.md](../outputs/resultados.md)
  - [ ] [../images/README.md](../images/README.md)
- [ ] Confirmar que nenhuma conclusão depende de resultado não executado.
- [ ] Confirmar que resultados e percentuais não foram inventados.

## 7. Publicar no GitHub

- [ ] Executar `git status` para revisar as alterações.
- [ ] Executar `git diff` para conferir o conteúdo alterado.
- [ ] Adicionar os arquivos ao commit.
- [ ] Criar um commit com mensagem clara.
- [ ] Fazer push para a branch utilizada.
- [ ] Confirmar que o repositório remoto recebeu as alterações.
- [ ] Se estiver usando branch separada, abrir Pull Request para `main`.

## 8. Finalizar a Entrega na DIO

- [ ] Abrir o repositório publicado no GitHub.
- [ ] Confirmar que todos os arquivos aparecem corretamente.
- [ ] Conferir a renderização Markdown das tabelas e links.
- [ ] Copiar a URL do repositório ou do Pull Request.
- [ ] Enviar a URL na plataforma da DIO.
- [ ] Guardar o link no portfólio pessoal.

## Observação Final

Não publique chaves, tokens, credenciais, dados pessoais ou informações de faturamento. Caso algum screenshot exponha informação sensível, refaça a captura antes de enviar a entrega.
