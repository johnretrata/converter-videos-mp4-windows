# Conversor de Vídeos para .mp4 (funciona para a maioria dos editores de video)

Um script portátil para Windows feito para eliminar travamentos na timeline, incompatibilidade de codec (`.mkv`, `.webm`, `.mov` ProRes/HEVC) e **áudio dessincronizado** (causado por taxa de quadros variável — VFR — de gravações de celular, iPhone ou OBS) no **Adobe Premiere Pro, DaVinci Resolve e outros editores**.

Basta dar dois cliques no script ou arrastar seus vídeos (ou uma pasta inteira) para cima dele.

## O que ele faz

* **Portátil e automático:** Na primeira execução, se o `ffmpeg.exe` não estiver no computador, o próprio script baixa e configura a versão portátil na mesma pasta.
* **Fim do áudio fora de sincronia (CFR):** Força taxa de quadros constante (`-fps_mode cfr`) e perfil de cor padrão (`yuv420p`), resolvendo o principal problema de vídeos gravados em smartphones e OBS Studio.
* **Áudio padrão de edição:** Converte o áudio para AAC 320 kbps em 48 kHz (`48000 Hz`).
* **Aceleração por GPU NVIDIA ou AMD (com fallback automático):** Permite escolher entre codificação via **CPU (`libx264`)**, **GPU NVIDIA (`h264_nvenc`)** ou **GPU AMD (`h264_amf`)**. Se a placa de vídeo selecionada não estiver disponível, o script alterna automaticamente para a CPU sem interromper o lote.
* **Funciona de duas formas:**
  * **Arrastar e soltar:** Arraste um ou vários vídeos (ou uma pasta inteira) para cima do arquivo `.bat`.
  * **Dois cliques:** Coloque o `.bat` na pasta dos seus vídeos e dê dois cliques para converter todos (`.mov`, `.mkv`, `.mp4`, `.webm`, `.avi`, `.mts`, `.m4v`) de uma vez.
* **Não sobrescreve os originais:** Salva tudo organizado dentro de uma subpasta chamada **`CONVERTIDOS`**.

## Como usar

1. Baixe o arquivo **`Converter_Para_Edicao.bat`** deste repositório (ou o pacote `.rar` na aba **Releases**).
2. Arraste seus vídeos para cima do arquivo `.bat` (ou coloque-o na mesma pasta dos vídeos e dê dois cliques).
   * *No primeiro uso, aguarde alguns segundos enquanto ele baixa o `ffmpeg.exe` automaticamente.*
3. Escolha a extensão de saída (`1` para `.mp4` ou `2` para manter a extensão original).
4. Escolha o processador (`1` para CPU, `2` para GPU NVIDIA ou `3` para GPU AMD).
5. Aguarde concluir — os arquivos prontos estarão na pasta **`CONVERTIDOS`**.

## Requisitos

* Windows 10 ou Windows 11 com acesso à internet (apenas no primeiro uso para baixar o FFmpeg).
