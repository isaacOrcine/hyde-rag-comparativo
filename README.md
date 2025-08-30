# Demonstração de RAG vs. HyDE com a API Gemini

Este projeto apresenta uma demonstração prática e comparativa entre duas abordagens de busca semântica utilizando inteligência artificial: o RAG (Retrieval-Augmented Generation) padrão e o HyDE (Hypothetical Document Embeddings), ambos integrados à API Gemini do Google, LangChain e FAISS. O objetivo é mostrar, de forma clara e didática, como o HyDE pode aprimorar a precisão da recuperação de informações em relação ao RAG tradicional.

## Estrutura do Repositório

```
/
|-- HyDE_example.ipynb      # O notebook principal
|-- README.md               # Este arquivo
|-- /documentos_rag/        # Pasta com os documentos de exemplo
    |-- RAG_Explicado.txt
    |-- HyDE_Explicado.txt
    |-- Artigo_HyDE.txt
```

## Como Executar este Notebook no Google Colab

### 1. Pré-requisitos
- Conta Google ativa.
- Chave de API do Gemini (Google Generative AI). [Saiba mais sobre como obter uma chave aqui.](https://aistudio.google.com/apikey)

### 2. Configuração do Ambiente
- Faça upload do arquivo `HyDE_example.ipynb` para o Google Colab.
- No Colab, clique no ícone de chave 🔑 ("Gerenciador de Segredos") na barra lateral esquerda.
- Adicione um segredo chamado `GEMINI_API_KEY` e cole sua chave de API Gemini.

### 3. Execução Passo a Passo
Siga a ordem das células do notebook para garantir o funcionamento correto:

1. **Instalação das Bibliotecas**
   - Executa a instalação das dependências necessárias: `google-generativeai`, `langchain`, `faiss-cpu`, etc.

2. **Criação da Pasta de Documentos**
   - Garante que a pasta `documentos_rag` existe e orienta o usuário a fazer upload dos arquivos `.txt` (base de conhecimento).

3. **Carregamento e Processamento dos Documentos**
   - Carrega os arquivos `.txt` da pasta, divide em pedaços (chunks), gera embeddings e cria a base de dados vetorial FAISS.

4. **Definição das Funções de Resposta**
   - Define funções para responder perguntas usando RAG simples e HyDE, incluindo templates de prompt e lógica de busca.

5. **Teste e Comparação**
   - Executa uma pergunta de exemplo para comparar as respostas geradas pelo RAG tradicional e pelo HyDE.

### 4. Entendendo os Resultados

Ao executar o notebook, observe as respostas geradas para a mesma pergunta usando as duas abordagens. O RAG tradicional utiliza diretamente a pergunta do usuário para buscar trechos relevantes, enquanto o HyDE primeiro gera um "documento hipotético" detalhado, que serve como uma isca mais eficaz para encontrar documentos reais semanticamente similares. Normalmente, o HyDE apresenta maior precisão, especialmente para perguntas curtas ou complexas, pois reduz a lacuna semântica entre pergunta e contexto.

---

**Referências:**
- [Artigo original do HyDE (arXiv:2212.10496)](https://arxiv.org/abs/2212.10496)
- [Documentação Gemini API](https://aistudio.google.com/apikey)
- [LangChain](https://python.langchain.com/)
- [FAISS](https://github.com/facebookresearch/faiss)
