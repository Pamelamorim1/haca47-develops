# 🐍 Tutor de Python com IA (TinyLlama + RAG)

> Um assistente inteligente focado em ensinar Python para iniciantes, utilizando Engenharia de Prompt avançada e RAG (Retrieval-Augmented Generation).

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![IA](https://img.shields.io/badge/AI-TinyLlama-orange)
![Status](https://img.shields.io/badge/Status-Concluído-green)

---

## 🚀 Como Utilizar (Recomendado)

Para garantir a melhor performance e evitar conflitos de dependências ou hardware, **recomendamos fortemente** que você execute este projeto através do Google Colab. O ambiente já está configurado com a GPU necessária.

Clique no botão abaixo para abrir e rodar o projeto instantaneamente:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1XJ5K5-sTpr0jy9qNC6FiU-77Vk7DsLdV?usp=sharing)

---

### Usando o Arquivo do Repositório
Caso prefira baixar o arquivo deste repositório para rodar manualmente:

1. **Baixe o Notebook:** Faça o download do arquivo `.ipynb` disponível aqui na lista de arquivos deste repositório.
2. **Acesse o Colab:** Entre em [colab.research.google.com](https://colab.research.google.com/).
3. **Faça o Upload:**
   - No menu superior, vá em `Arquivo` (File) > `Fazer upload de notebook` (Upload notebook).
   - Arraste ou selecione o arquivo `.ipynb` que você baixou.
4. **Ative a GPU (Importante):**
   - Antes de rodar, vá em `Ambiente de execução` (Runtime) > `Alterar tipo de ambiente de execução` (Change runtime type).
   - Em "Acelerador de hardware", selecione **T4 GPU**.
5. **Execute:** Clique em `Executar tudo` ou vá rodando as células sequencialmente.
---

## 📖 Sobre o Projeto

Este projeto foi desenvolvido como parte da disciplina de HACA47. O objetivo é criar um tutor virtual que não apenas responde perguntas de programação, mas o faz de forma didática, empática e focada em quem está aprendendo do zero.

### Principais Funcionalidades:
* **Modelo de Linguagem:** Utiliza o `TinyLlama-1.1B-Chat` para gerar respostas leves e rápidas.
* **Base de Conhecimento (RAG):** O sistema consulta um material de estudo interno antes de responder, garantindo precisão técnica.
* **Persona de Professor:** Engenharia de prompt calibrada para explicar conceitos usando analogias do dia a dia e exemplos práticos.
* **Auto-Avaliação:** Um módulo interno avalia a qualidade das respostas da IA com base em critérios como clareza, presença de código e correção técnica.
* **Curadoria de Conteúdo:** 100 perguntas essenciais de Python organizadas por níveis de dificuldade.

---

## 🎥 Apresentação do Projeto

Preparamos um vídeo explicando detalhadamente a arquitetura do projeto, os desafios encontrados e uma demonstração prática.

[**Assista ao vídeo no Drive**]([COLOQUE_O_LINK_DO_YOUTUBE_AQUI](https://drive.google.com/file/d/1aBtDec0Jf5Eme-6qhM7rzz5fxbyT1fG2/view?usp=drive_link))
---

## 👥 Autores

* **Nome do Integrante 1** - Pâmela Taiane
* **Nome do Integrante 2** - Lizandra Reis
* **Nome do Integrante 3** - Vanessa Muniz

---

**Nota:** Este é um projeto acadêmico. O modelo pode apresentar alucinações comuns a LLMs, sempre verifique o código gerado.
