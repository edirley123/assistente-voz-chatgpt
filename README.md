# assistente-voz-chatgpt
Projeto da DIO
# 🎙️ Assistente de Voz Inteligente (Whisper + ChatGPT + gTTS)

Este projeto foi desenvolvido como parte de um desafio técnico para integrar tecnologias de Reconhecimento de Fala (ASR), Processamento de Linguagem Natural (NLP) e Síntese de Voz (TTS). O sistema permite uma interação fluida por voz com o ChatGPT, simulando um assistente pessoal moderno.

## 🚀 Tecnologias Utilizadas

O projeto utiliza uma arquitetura baseada em Python e integra as seguintes tecnologias:

* **Python 3.x**: Linguagem base do projeto.
* **OpenAI Whisper**: Para transcrição de áudio em texto com alta precisão e suporte multilíngue.
* **OpenAI GPT-3.5/4**: O "cérebro" do assistente que processa perguntas e gera respostas inteligentes.
* **gTTS (Google Text-to-Speech)**: Para a síntese de voz da resposta final.
* **Google Colab**: Ambiente utilizado para prototipagem e captura de áudio via navegador.

## 🛠️ Arquitetura do Sistema

O fluxo de dados segue quatro etapas principais:

1.  **Captura**: O áudio é gravado via microfone (interface JavaScript no navegador).
2.  **Transcrição (STT)**: O Whisper converte o arquivo `.wav` em texto.
3.  **Processamento (LLM)**: O texto é enviado à API da OpenAI para gerar uma resposta contextualizada.
4.  **Síntese (TTS)**: A resposta textual é convertida em um arquivo `.mp3` e reproduzida automaticamente.



## 📋 Pré-requisitos

Para rodar este projeto, você precisará de:
* Uma chave de API da OpenAI ([obtenha aqui](https://platform.openai.com/)).
* Saldo disponível na conta da OpenAI (o erro `429 Insufficient Quota` ocorre se não houver créditos ativos).

## 🔧 Como Executar

1. Clone o repositório:
   ```bash
   git clone [https://github.com/SEU_USUARIO/assistente-voz-chatgpt.git](https://github.com/SEU_USUARIO/assistente-voz-chatgpt.git)
