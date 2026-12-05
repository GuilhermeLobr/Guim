# Guim

## Português (Brasil)

Launcher e client para a campanha, Operações Especiais e Survival de Call of Duty: Modern Warfare 3, com suporte experimental ao Modern Warfare 2 (2009). **Requer a cópia legítima do jogo na Steam.**

**Download:** [Guim.exe](https://github.com/GuilhermeLobr/Guim/releases/latest)

### O que o Guim faz
- **Mods .ff:** carrega `mod.ff` e mods da pasta `<jogo>\mods\`; a aba "Instalados" mostra os .ff modificados e os scripts
- **Scripts GSC (MW3):** `<jogo>\userraw\<caminho>.gsc` substitui o script do jogo; `userraw\scripts\*.gsc` e `scripts\sp\*.gsc` rodam sozinhos em todos os mapas
- **Spec Ops online com mods:** dá para jogar co-op online no modo Spec Ops/Survival com os mods ativados (testado pelo autor com um amigo). Não é para multiplayer competitivo
- **Limites maiores para mods:** memória das zonas (MW3 600 MB, MW2 512 MB) e 65535 entradas de asset. Mods que dependem disso precisam do Guim
- Console dentro do jogo (tecla ' ou `), aba de armas com acessórios e camuflagens, FPS na tela e tela cheia/janela (F11)
- Textos, legendas e cutscenes em português do Brasil (áudio em inglês)

### Criando mods: OpenAssetTools x64
Com o [OpenAssetTools x64](https://github.com/GuilhermeLobr/OpenAssetTools-X64-IW5-IW4x/releases/tag/mw3-x64-v0.34.1) dá para extrair (dump) as zonas .ff do MW3 de 64 bits, inclusive os scripts GSC, e compilar .ff com o Linker:
```
Unlinker.exe "<MW3>\zone\english\common_survival.ff"
```

**Como usar:** baixe o `Guim.exe`, abra, escolha o jogo, confira a pasta e clique em Jogar. Leia o `LEIA-ME.txt`.

**Antivírus:** o Guim carrega uma DLL no processo do jogo e o executável não tem assinatura digital. Por isso alguns antivírus (já aconteceu com o McAfee) podem acusar o arquivo. Acreditamos que seja um falso positivo. Baixe somente desta página e confira o SHA256. Não desative o antivírus; se decidir confiar no arquivo, crie uma exceção apenas para o Guim.

**Licença:** o Guim é de uso pessoal, com todos os direitos reservados. É permitido jogar e criar mods. Não é permitido copiar, redistribuir, vender, nem usar o código, os binários ou o design do Guim para criar outro client ou ferramenta derivada. Componentes de terceiros mantêm as próprias licenças (GPL-3.0 e zlib); o código-fonte da parte GPL está em `Guim-fontes-GPL.zip`.

## English

Launcher and client for the Call of Duty: Modern Warfare 3 campaign, Special Ops and Survival, with experimental Modern Warfare 2 (2009) support. **Requires a legitimate Steam copy of the game.**

**Download:** [Guim.exe](https://github.com/GuilhermeLobr/Guim/releases/latest)

### What Guim does
- **.ff mods:** loads `mod.ff` and mods from `<game>\mods\`; the "Installed" tab lists modified .ff files and scripts
- **GSC scripts (MW3):** `<game>\userraw\<path>.gsc` replaces the game script; `userraw\scripts\*.gsc` and `scripts\sp\*.gsc` run on every map
- **Online Spec Ops with mods:** you can play Spec Ops/Survival co-op online with mods enabled (tested by the author with a friend). Not for competitive multiplayer
- **Higher limits for mods:** zone memory (MW3 600 MB, MW2 512 MB) and 65535 asset entries. Mods relying on them need Guim
- In-game console (' or `), weapons tab with attachments and camos, FPS counter and fullscreen/windowed (F11)
- Brazilian Portuguese text, subtitles and cutscenes (audio stays English)

### Making mods: OpenAssetTools x64
[OpenAssetTools x64](https://github.com/GuilhermeLobr/OpenAssetTools-X64-IW5-IW4x/releases/tag/mw3-x64-v0.34.1) dumps 64-bit MW3 .ff zones, GSC scripts included, and its Linker builds .ff files:
```
Unlinker.exe "<MW3>\zone\english\common_survival.ff"
```

**How to use:** download `Guim.exe`, open it, pick the game, check the folder and press Play. Read `LEIA-ME.txt`.

**Antivirus:** Guim loads a DLL into the game process and the executable is not digitally signed, so some antivirus products (McAfee has) may flag it. We believe this is a false positive. Download only from this page and check the SHA256. Do not disable your antivirus; if you choose to trust the file, add an exception for Guim only.

**License:** Guim is all rights reserved. You may play and make mods. You may not copy, redistribute or sell Guim, or use its code, binaries or design to create another client or derived tool. Third-party components keep their own licenses (GPL-3.0 and zlib); source for the GPL parts is in `Guim-fontes-GPL.zip`.

---

**SHA256 (Guim.exe):** `15ddc0597cdf33278d9f0e181d61248aa90895c041f3e11a832e0dbfc2821abb`

Call of Duty and Modern Warfare are trademarks of Activision. Guim is not affiliated with Activision.
