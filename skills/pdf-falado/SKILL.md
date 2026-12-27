---
name: pdf-falado
description: Transformar um documento (PDF, Word ou texto) em áudio com voz natural, lido palavra por palavra e conferido por transcrição. Use quando alguém precisa ouvir um texto inteiro, sem resumo, no fone ou no WhatsApp. Tem três motores, Gemini (melhor voz, chave da API), VoxCPM2 (local, natural, clona ou cria voz) e Kokoro (local, rápido); exige Python, ffmpeg e whisper.cpp.
license: MIT
---

# PDF Falado

Leitura integral, não resumo. O texto é reescrito para ser falado, a voz (Gemini pela API, ou VoxCPM2 e Kokoro locais) lê parágrafo por parágrafo, o Whisper transcreve cada trecho e o script compara com o roteiro. Parágrafo com frase faltando é gerado de novo.

## Antes de começar

- **Requisitos:** `python3`, `ffmpeg`, `whisper-cli` (whisper.cpp) e o modelo `ggml-large-v3-turbo.bin`, com o caminho em `WHISPER_MODEL`. A chave da API Gemini fica em `GEMINI_API_KEY`. O link do modelo está no topo de `scripts/pdf-falado.py`. Testado no macOS.
- **Três motores:** `--motor gemini` (padrão) usa a API e tem a voz mais natural. Os locais rodam no Mac com Apple Silicon, sem custo e sem o texto sair do computador: `--motor voxcpm2` (licença Apache) chega perto do Gemini em naturalidade, clonando uma gravação de 3 a 10 s (`--ref voz.wav`, com o texto dela em `voz.txt`) ou criando a voz por descrição (`--instruct "voz feminina jovem, calma e clara"`), e leva cerca de 1 a 3 vezes a duração do áudio; `--motor kokoro` é o mais rápido, com voz menos natural. Para os locais: `brew install espeak-ng` e rodar o script com `uv run --python 3.11 --with mlx-audio --with "misaki[en]" --with phonemizer-fork --with espeakng-loader python ...`.
- **Clonagem:** clone só a sua voz ou uma voz com autorização de quem gravou. Não clone voz de pessoa real sem consentimento, inclusive de famosos.
- **Chave (só Gemini):** se `GEMINI_API_KEY` não estiver no ambiente, peça ao usuário que configure ou que cole a chave para você gravar no ambiente. Nunca grave a chave em arquivo do projeto nem a repita na resposta.
- **Privacidade:** com o Kokoro nada sai do computador. No Gemini, no nível gratuito, o Google pode usar o texto enviado para melhorar os produtos, e revisores humanos podem ler trechos. Para documento sigiloso, confirme com o usuário antes de enviar ou use uma chave com faturamento.

## 1. Extrair o texto

Use a ferramenta disponível: `pdftotext -layout` para PDF, `pandoc` para Word, leitura direta para texto. Confira se veio tudo. PDF escaneado sem camada de texto precisa de OCR antes; avise o usuário em vez de seguir com texto incompleto.

## 2. Escrever o roteiro falado

Grave `roteiro.txt` com o texto inteiro, palavra por palavra, pronto para ser falado. Parágrafos separados por linha em branco; `===` numa linha separa seções e gera uma pausa maior.

- Números, valores, datas e unidades por extenso: "um milhão e duzentos mil reais", "vinte e três graus".
- Códigos, documentos, CEP e placas dígito por dígito, por extenso, **cada um em parágrafo próprio**. Dentro de parágrafo longo, a voz costuma pular sequências de dígitos.
- Siglas como as pessoas falam: a que se fala como palavra vira palavra em caixa normal ("Cac", "Pix", "Fifa"); a que se soletra fica em maiúsculas ("CPF", "CNPJ"). Fórmulas por extenso ("cê ó dois").
- Termos em outra língua ficam na grafia original ("Customer Success", "check-in"): a voz pronuncia na língua deles. Não traduza.
- Palavra comum em CAIXA ALTA vira caixa normal, senão a voz soletra. Marcadores de lista somem.
- Tabela vira frases: diga as colunas e depois cada linha. Campo vazio vira "campo em branco"; linha de assinatura vira "Linha de assinatura:".
- Parágrafos de até umas 120 palavras. Termine com "Fim do documento."

Não resuma, não comente e não corrija o conteúdo. Se algo for ilegível, marque e avise.

## 3. Gerar e conferir

```sh
python3 <pasta desta skill>/scripts/pdf-falado.py roteiro.txt leitura --paralelo 1
```

Use `--paralelo 1` com chave gratuita; com faturamento, até 4. Documento em outro idioma: `--idioma en` (ou `es`, `fr`, `it`, `de`, `pt-PT`); nesse caso mantenha números em algarismos, porque o comparador só converte números por extenso em português. Rode **uma cópia do script por vez**: cada Whisper ocupa cerca de 1,5 GB de memória, e várias cópias juntas podem travar o computador. `python3 <pasta>/scripts/pdf-falado.py --check` roda o autoteste do comparador.

O script gera cada parágrafo, confere, gera de novo até 3 vezes quando falta frase, monta o arquivo e confere o arquivo final recortado nos limites de cada parágrafo. A última linha traz parágrafos conferidos, duração e custo.

- `REVER` com trecho em "não ouvido": ajuste aquele parágrafo do roteiro e rode de novo.
- `REVER` sem trecho listado costuma ser número ou sigla escritos de outro jeito pelo Whisper. Confira a frase antes de considerar falha.
- Nunca confira com o Whisper transcrevendo o arquivo inteiro de uma vez: em áudio longo ele perde frases que existem no arquivo.

## 4. Entregar

- `leitura.mp3`: arquivo para guardar.
- `leitura.ogg`: no WhatsApp, chega como mensagem de voz, que permite acelerar.
- `leitura.json`: início e fim de cada parágrafo, útil para capítulos ou legenda.

Informe duração, quantos parágrafos passaram na conferência e o custo. Não envie o áudio a ninguém sem pedido do usuário.

## Custo e voz

VoxCPM2: sem custo, a voz é a da referência ou da descrição; em teste cego no português do Brasil empatou com o melhor modelo local não comercial. Kokoro: sem custo, voz `pm_alex` em português (`--voz pf_dora` para voz feminina); fala também inglês, espanhol, francês e italiano. Gemini, padrão: `gemini-3.8-flash-tts`, voz Charon, 8% mais rápido. Com faturamento, custa cerca de US$ 0,014 por minuto de áudio até 31/12/2026 e US$ 0,027 a partir de 01/01/2027; `--modelo gemini-3.8-flash-lite-tts` sai um terço mais barato. Os preços mudam: confira a [página oficial](https://ai.google.dev/gemini-api/docs/pricing). Outras vozes: `--voz` com um nome da [documentação de TTS](https://ai.google.dev/gemini-api/docs/speech-generation).
