# Tradução Automática - Seção 9.5 Dive into Deep Learning

## Descrição do Projeto

Este repositório contém a implementação da seção 9.5 do livro "Dive into Deep Learning", focando em **tradução automática neural**. O projeto demonstra como preparar dados bilíngues, construir vocabulários e processar sequências para treinamento de modelos de tradução automática.

## Implementação Realizada

### 1. Download e Pré-processamento
- Download do dataset English-French do Projeto Tatoeba
- Pré-processamento dos dados (normalização, conversão para minúsculas, inserção de espaços)

### 2. Tokenização e Vocabulário
- Tokenização em nível de palavras
- Construção de vocabulários para inglês e francês
- Tratamento de tokens especiais (`<pad>`, `<bos>`, `<eos>`)

### 3. Preparação dos Dados
- Truncamento e preenchimento de sequências
- Criação de minibatches para treinamento
- Análise da distribuição de comprimentos das sequências

## Respostas aos Exercícios (Seção 9.5.7)

### Exercício 1: Análise do argumento num_examples

**Pergunta:** Tente valores diferentes do argumento num_examples na função load_data_nmt. Como isso afeta os tamanhos do vocabulário do idioma de origem e do idioma de destino?

**Resposta:**

Com base nos resultados experimentais que obtive executando o código, observo uma relação direta e positiva entre o número de exemplos utilizados e o tamanho dos vocabulários gerados:

**Resultados obtidos:**
- `num_examples=100`: Vocabulário origem=40, destino=40
- `num_examples=600`: Vocabulário origem=184, destino=201  
- `num_examples=1000`: Vocabulário origem=266, destino=321
- `num_examples=None` (dataset completo): Vocabulário origem=10012, destino=17851

**Análise dos resultados:**

1. **Crescimento proporcional**: Quanto maior o número de exemplos processados, maior o tamanho dos vocabulários. Isso ocorre porque mais exemplos significam exposição a mais palavras únicas.

2. **Vocabulário francês ligeiramente maior**: Em todos os casos, observo que o vocabulário do francês (idioma de destino) é ligeiramente maior que o do inglês (idioma de origem). Isso pode indicar que o francês possui maior variação morfológica ou que as traduções utilizam sinônimos variados.

3. **Crescimento não-linear**: O crescimento não é perfeitamente linear - de 600 para 1000 exemplos o aumento é menor que de 100 para 600, sugerindo que palavras mais frequentes aparecem primeiro e palavras raras são encontradas conforme aumentamos o dataset.

4. **Impacto prático**: Usar o dataset completo (None) resulta em vocabulários muito grandes (>10k tokens), o que pode ser computacionalmente custoso. Um compromisso como 600-1000 exemplos pode ser mais eficiente para experimentação inicial.

### Exercício 2: Tokenização em idiomas sem separadores de palavras

**Pergunta:** O texto em alguns idiomas, como chinês e japonês, não tem indicadores de limite de palavras (por exemplo, espaço). A tokenização em nível de palavra ainda é uma boa ideia para esses casos? Por que ou por que não?

**Resposta:**

A tokenização em nível de palavra **não é uma boa ideia** para idiomas como chinês e japonês que não possuem separadores naturais entre palavras. Apresento os seguintes argumentos baseados na literatura e nas características desses idiomas:

**Problemas da tokenização em nível de palavra:**

1. **Ambiguidade de segmentação**: Sem espaços, é impossível determinar automaticamente onde uma palavra termina e outra começa. Por exemplo, uma sequência de caracteres chineses pode ser segmentada de múltiplas formas válidas, cada uma com significados diferentes.

2. **Necessidade de algoritmos complexos**: Seria necessário implementar algoritmos sofisticados de segmentação de palavras (como Hidden Markov Models ou redes neurais especializadas), que são computacionalmente custosos e propensos a erros.

3. **Dependência de recursos externos**: A segmentação correta frequentemente requer conhecimento linguístico específico e dicionários extensos, tornando o processo dependente de recursos que podem não estar disponíveis ou atualizados.

4. **Erros de propagação**: Erros na segmentação inicial se propagam para todo o pipeline de processamento, afetando negativamente a qualidade da tradução final.

**Alternativas mais adequadas:**

1. **Tokenização em nível de caractere**: Como mencionado na seção 8.3 do livro, cada caractere individual (hanzi no chinês, kanji/hiragana/katakana no japonês) pode ser tratado como um token. Isso elimina completamente a ambiguidade de segmentação.

2. **Tokenização em subpalavras**: Técnicas como Byte Pair Encoding (BPE) ou SentencePiece podem identificar automaticamente unidades sub-lexicais frequentes, criando um meio-termo eficiente entre caracteres e palavras completas.

3. **Tokenização híbrida**: Sistemas modernos combinam diferentes níveis de granularidade, usando caracteres para palavras raras e subpalavras para unidades mais frequentes.

**Evidências da literatura:**

Conforme Wu et al. (2016) no artigo sobre o Google Neural Machine Translation, sistemas modernos de tradução para chinês-inglês utilizam principalmente tokenização em subpalavras (WordPiece) em vez de segmentação tradicional em palavras, obtendo resultados superiores.

**Conclusão:**

Para idiomas sem separadores de palavras, recomendo priorizar tokenização em nível de caractere ou subpalavras em vez de palavras completas, pois essas abordagens são mais robustas, não requerem segmentação prévia e têm demonstrado maior eficácia em sistemas de tradução automática neural modernos para esses idiomas.

## Resultados Obtidos

### Distribuição de Comprimentos
- A maioria das sequências possui entre 2-4 tokens
- Sequências em francês tendem a ser ligeiramente mais longas que em inglês
- Comprimento máximo observado: ~7 tokens por sequência

### Vocabulários Finais (600 exemplos)
- Vocabulário inglês: 184 tokens
- Vocabulário francês: 201 tokens
- Tokens especiais incluídos: `<pad>`, `<bos>`, `<eos>`, `<unk>`


## Como Executar

1. Clone este repositório
2. Abra o notebook no Google Colab ou Jupyter
3. Execute as células sequencialmente
4. Os dados serão baixados automaticamente do Projeto Tatoeba

## Referências

- Zhang, A., Lipton, Z. C., Li, M., & Smola, A. J. (2023). *Dive into Deep Learning*. Seção 9.5.
- Projeto Tatoeba: https://tatoeba.org/
- Wu, Y., et al. (2016). Google's Neural Machine Translation System. *arXiv preprint arXiv:1609.08144*.
