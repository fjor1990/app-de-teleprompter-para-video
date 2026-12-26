# App de teleprompter para vídeo

Teleprompter em uma única página (`index.html`, sem instalação): o texto rola na tela enquanto a câmera grava o vídeo, e o texto **não** aparece na gravação.

## Como usar
Abra o `index.html` direto no navegador (Chrome ou Edge recentes) e permita câmera e microfone.

## Recursos
- Vários roteiros salvos no navegador, com colar texto e **print → texto** (OCR em português)
- Fonte, tamanho, cores, alinhamento e velocidade de rolagem ajustáveis
- Pausas no texto com `[pausa 3]`
- Gravação em MP4 (ou WebM com duração corrigida), formato vertical 9:16 ou horizontal
- Contagem regressiva, espelhar texto e seguir a voz (reconhecimento de fala)
- Atalhos: Espaço, ↑/↓, ←/→, R, Home

O OCR e a correção do WebM baixam bibliotecas da internet na primeira vez.
