Manhunt (Original Xbox - PAL Multi-5) - Game Data Setup
========================================================

[EN]
1. Copy your own Original Xbox disc image of Manhunt (Europe / PAL Multi-5)
   into this folder:
     ports/manhunt/gamedata/<your-manhunt-image>.iso   (or .xiso)
   Both trimmed XISO and full Redump DVD-9 .iso images are supported.

2. Launch Manhunt on your handheld. On first boot, NXExtract will validate
   the image, show extraction progress on screen, install DEFAULT.xbe, audio/,
   and levels/ into ports/manhunt/game/, and then remove the source image from
   gamedata/ to save SD card space.
   (Set MANHUNT_KEEP_SOURCE=1 in manhunt.env to keep the source image.)

3. Alternatively, you can manually place already-extracted files in:
     ports/manhunt/game/DEFAULT.xbe
     ports/manhunt/game/audio/
     ports/manhunt/game/levels/

Expected DEFAULT.xbe SHA-256:
  af69e803695e29c3f99b38d6a759fac4c9300c9a540a2c244e4e7a07fb96afde

[PT-BR]
1. Copie a imagem de disco da sua copia original de Manhunt (Xbox Original -
   Europa / PAL Multi-5) para esta pasta:
     ports/manhunt/gamedata/<imagem-do-jogo>.iso   (ou .xiso)
   Suporta tanto XISO recortada quanto ISO Redump DVD-9 completa.

2. Abra o Manhunt no portatil. No primeiro boot, o NXExtract valida a imagem,
   mostra o progresso na tela, extrai DEFAULT.xbe, audio/ e levels/ para
   ports/manhunt/game/ e remove a imagem de origem de gamedata/ para economizar
   espaco no cartao SD.
   (Defina MANHUNT_KEEP_SOURCE=1 no manhunt.env se quiser manter a imagem.)

3. Se preferir, voce tambem pode copiar os arquivos ja extraidos diretamente para
   ports/manhunt/game/.
