Manhunt (Xbox Recomp) - R36S / PortMaster
=========================================
(Suporte multi-CFW: ArkOS, dArkOS, ROCKNIX, JELOS, muOS, Knulli, AmberELEC)

1. Dados necessarios (BYO-DATA / NXExtract)
   Opcao A (Automatico - Recomendado):
     Copie sua imagem .iso ou .xiso de Manhunt (Xbox Original - PAL Multi-5)
     para:
       ports/manhunt/gamedata/
     No primeiro boot, o NXExtract valida a imagem, extrai os dados na tela
     para ports/manhunt/game/ e apaga a imagem de gamedata/ para economizar
     espaco no cartao SD.

   Opcao B (Manual):
     Copie os arquivos ja extraidos para:
       ports/manhunt/game/DEFAULT.xbe
       ports/manhunt/game/audio/
       ports/manhunt/game/levels/

   DEFAULT.xbe esperado:
     Title ID: 0x54540019 (PAL Multi-5)
     SHA-256:  af69e803695e29c3f99b38d6a759fac4c9300c9a540a2c244e4e7a07fb96afde

2. Controles no R36S
   - Direcional / Analogico Esquerdo : Movimento
   - Analogico Direito               : Camera / Mira
   - A / B / X / Y                   : Acoes Xbox equivalentes
   - L1 / R1                         : White / Black
   - L2 / R2                         : LT / RT
   - L3 / R3                         : Clique dos analogicos
   - SELECT (2x rapido)              : Abrir / fechar Quick Menu
   - SELECT + START                  : Sair imediatamente para o EmulationStation

3. Logs e diagnostico
   - manhunt_log.txt     : Log principal do launcher, NXExtract, SDL2, GLES 3.0 e audio
   - manhunt_profile.log : Telemetria a cada 2s (CPU MHz, temp, RSS, FPS, draws/f, audio)
