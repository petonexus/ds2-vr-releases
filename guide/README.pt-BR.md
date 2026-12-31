# Death Stranding 2 VR · Player

[English](README.md) · **Português** · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

[← Guia rápido](../README.pt-BR.md)

[Versões](https://github.com/petonexus/ds2-vr-releases/releases) · [Instalar](#instalar-e-jogar) · [Ultra Performance](#ultra-performance) · [PICO](#pico) · [Controles](#controles) · [FPS](#fps-em-vr) · [Problemas conhecidos](#problemas-conhecidos) · [Remover ou atualizar](#remover-ou-atualizar)

Mod gratuito e não oficial de *Death Stranding 2: On the Beach* para Windows no Steam. Ande em primeira pessoa, pegue cargas com as mãos e abra o mapa em VR.

**[▶ Assista ao trailer do mod em VR no YouTube](https://youtu.be/k7Zs30qusLo)**

**Nosso foco é uma experiência imersiva em VR.** A [meta para a versão 1.0](https://github.com/petonexus/ds2-vr/blob/main/docs/ROADMAP.pt-BR.md) é que você consiga terminar a campanha com conforto usando apenas os dois controles de VR, combinando gestos, botões e analógicos.

O suporte dedicado a **gamepad** depende de uma contribuição da comunidade. Quem quiser implementá-lo pode [propor um esquema de controles](https://github.com/petonexus/ds2-vr/issues/new?template=proposal.md) e [enviar um pull request para avaliação](https://github.com/petonexus/ds2-vr/blob/main/CONTRIBUTING.md#gamepad-support).

**[Alpha 5](https://github.com/petonexus/ds2-vr-releases/releases/tag/r48-alpha.5)** · [Recarga](#physical-reload) · [PICO](#pico) · [Ajustes → Conforto → Braços e equilíbrio](#balance) · [Visor completo no veículo](#vehicle-visor)

A Alpha 5 adiciona etapas ilustradas em **Como jogar**. Em **Conforto**, visualize um perfil e aplique apenas as alterações desejadas. Os testes em um visor físico ainda estão pendentes.

Na Alpha 5, **Problemas** mostra a última etapa de inicialização registrada. O relato sobre o Quest 3 com uma RTX 5070 Ti permanece em aberto. [#2](https://github.com/petonexus/ds2-vr/issues/2)

A Alpha 3.1 reúne o remapeamento completo de 13 funções da Alpha 2.6 com PICO, a calibração de braços para o equilíbrio e o visor completo nos veículos. Os layouts personalizados ainda precisam de testes em um headset real.

Na **Alpha 2.5**, você pode [trocar o botão Menu pelo clique de um dos analógicos](#como-trocar-o-botão-menu). O Menu do controle esquerdo continua como padrão.

A **Alpha 2.4** reaproveita texturas e libera aos poucos os recursos de imagem que saíram de uso, mantendo a resolução e os efeitos escolhidos. O contador de FPS ficou menor e mais perto do centro. A repetição de um quadro, por si só, já não ativa nem prolonga o reenquadramento automático das opções de diálogo. As travadas perto dos enxames de EPs e nas estradas suspensas continuam em investigação. Experimente os dois novos modos de [posicionar a escada](#como-posicionar-a-escada) em VR. **Imersivo** continua como padrão.

O mod agora cuida automaticamente da compatibilidade com controles de VR. Para mudar apenas o Botão Menu, abra **Controles → Botão Menu**.

A **Alpha 2.2** introduziu um [tutorial interativo da roda de equipamentos](#roda-de-equipamentos-e-troca-de-armas). Olhe para o pulso esquerdo para aprender a selecionar itens e trocar de arma.

A **Alpha 2** trouxe um [contador de FPS no visor](#fps-em-vr) e uma forma de [ver as escolhas em tela inteira](#como-ler-uma-escolha). O Player permite [remover versões reconhecidas](#remover-ou-atualizar), inclusive a Alpha 1. A primeira hora em outra versão da R47 incluiu uma entrega, combate, o mapa e um salvamento manual. Fizemos dois [testes curtos da Alpha 2 no visor](#configuração-testada). Ainda falta testar a campanha completa.

> [!IMPORTANT]
> **Faça uma cópia dos seus saves antes de jogar.** Algumas cenas cortam o texto das escolhas até em Janela. Se aparecer só o direcional, [tente ver a imagem inteira](#como-ler-uma-escolha). Espere conseguir ler as opções antes de escolher.

> [!WARNING]
> **VRAM na Alpha 2** · Recomendamos **16 GB ou mais** para a melhor experiência. Mesmo com 16 GB, o jogo pode engasgar e a imagem pode piscar ou apresentar outras falhas.
>
> - **De 12 a menos de 16 GB** — Comece com [Ultra Performance](#ultra-performance) e gráficos no **Baixo**.
> - **De 10 a menos de 12 GB** — Uso experimental. Se quiser testar, use os mesmos ajustes.
> - **Abaixo de 10 GB** — Ainda não testamos e não recomendamos por enquanto.
>
> Com **tudo no Baixo** a 72 Hz, a RTX 4080 SUPER de 16 GB usou **8,07 GiB de VRAM em média**, com **pico de 8,31 GiB** na placa inteira. Isso não garante que o jogo rode em uma placa de 8 GB. Se estiver fluido, [aumente um ajuste por vez](#como-ajustar-a-imagem).
>
> [Conte como foi o teste](#como-ajudar-no-teste), mesmo que tudo funcione. Relatos de quem usa 10 ou 12 GB ajudam muito.

## Baixar o Player

1. Abra [Releases](https://github.com/petonexus/ds2-vr-releases/releases/tag/r48-alpha.5). Nas notas da **Pre-release**, confira a versão do jogo. Este guia cobre a **Alpha 5**. Para a Alpha 1, siga o `LEIA-ME.txt` daquele pacote. Só baixe a versão quando o ZIP do Player estiver listado.
2. Para a Alpha 5, em **Assets**, escolha **`DS2-VR-R48-e0a9a9e.zip`**, o ZIP do Player que contém `DS2 VR Player.exe`. O arquivo com final `-Source.zip` contém o código do mod daquela versão. Os arquivos automáticos **Source code** deste repositório contêm apenas a documentação das versões.
3. Baixe `SHA256SUMS.txt` em **Assets** e compare o SHA-256 completo na linha do ZIP do Player. No PowerShell, substitua `PLAYER.zip` pelo nome exato do arquivo baixado.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\PLAYER.zip'
```

O executável e a DLL da alpha não têm assinatura digital. Se o valor for diferente ou o Windows bloquear um arquivo, pare e informe o aviso. Mantenha as proteções do computador ativas.

## Configuração testada

**Testes da Alpha 3 (antes da Alpha 3.1)** · Os testes a 80% usaram uma RTX 4080 SUPER e um headset simulado. Os testes de FSR simularam a seleção de Radeon nessa GeForce. Hardware físico de Radeon e os novos gestos em um headset real ainda precisam de testes. Uma pausa antes do estéreo ainda pode ocorrer.

| Componente | Primeira sessão no visor · R47 `aa9eb66` |
| --- | --- |
| Jogo | Steam para Windows, `1.10.89.0`, Direct3D 12 |
| PC | Windows 11 Pro, Core i5-13400F, 64 GB de RAM |
| Placa | GeForce RTX 4080 SUPER com 16 GB de VRAM |
| Visor | Meta Quest 3, Virtual Desktop OpenXR (VDXR), 90 Hz |
| Controles | Dois controles rastreados com perfil Touch |
| Imagem | Native Framegen, quase toda a sessão em Balanced, até 1792 × 2016 por olho |

**Alpha 2 a 72 Hz.** Nos dois testes curtos com a RTX 4080 SUPER de 16 GB, usamos **Ultra Performance**, resolução **Leve** e escala de **80%**. Também selecionamos manualmente o modo de imagem experimental **Performance**. O padrão na GeForce é **Balanced**.

As medições incluem o uso de VRAM da **placa inteira** em todas as amostras coletadas durante o jogo em VR.

| Gráficos em VR | VRAM média | Pico de VRAM |
| --- | ---: | ---: |
| Oito grupos no Baixo | 8,07 GiB | 8,31 GiB |
| Quatro no Médio e quatro no Baixo | 8,71 GiB | 8,93 GiB |

No segundo teste, subimos para **Médio** apenas texturas e filtragem, nuvens e luz volumétrica, terreno e nível de detalhe. Trechos mais exigentes podem consumir mais VRAM.

**Ainda não confirmamos os requisitos mínimos de GPU e VRAM.** Precisamos testar em placas com menos memória, inclusive a RTX 5070, e em outros visores. O suporte à Radeon é experimental. Placas Intel ainda não têm suporte.

## Instalar e jogar

> **Vai atualizar da Alpha 2 até a Alpha 4?** No Player da Alpha 5, [remova a versão anterior](#remover-ou-atualizar) antes de instalar a nova.

> Após uma instalação ou inicialização bem-sucedida, o Player mantém os três backups completos mais recentes. Ele também mantém uma cópia mais antiga se ela for a última com os dados salvos de um perfil. Os outros backups completos antigos são excluídos permanentemente pelo Player. Mova uma cópia para outro local se quiser guardá-la permanentemente. (`%LOCALAPPDATA%\ds2vr\backups`)

1. **Proteja seu progresso.** Feche o jogo, confira a conta no Steam e espere a sincronização. Guarde uma cópia da pasta inteira `Documentos\DEATH STRANDING 2 - ON THE BEACH` em outro local seguro. O Player usa os saves normais. Ele também faz uma cópia local ao instalar e antes de cada **Jogar agora**. Ele não confere a conta nem a sincronização do Steam Cloud.
2. **Extraia o ZIP fora da pasta do jogo.** Leia `LEIA-ME.txt`. Use uma pasta nova para cada versão. Em uma Radeon, abra primeiro o jogo sem o mod para criar as opções gráficas. Se outro mod já usa `version.dll`, pare antes de instalar.
3. **Abra `DS2 VR Player.exe`.** Confira a pasta de `DS2.exe`. Se aparecer **Versão anterior**, [remova essa versão](#remover-ou-atualizar) primeiro. Clique em **Instalar** e aguarde **Instalado**. Se o backup falhar ou o progresso sumir, pare e confira a conta e os arquivos. O Player funciona sem instalar Python.
4. **Conecte o visor.** Selecione o runtime OpenXR do visor e desligue a geração externa de quadros, inclusive o OFXR. Para economizar VRAM, experimente o [Ultra Performance](#ultra-performance). Na configuração padrão, comece com **Native Framegen**, **Balanced** na GeForce ou AMD FSR na Radeon, escala de **80%** e cenas em **Janela**.
5. **Escolha a frequência no aplicativo do visor.** Se o visor permitir, experimente 72 Hz com Ultra Performance ou 90 Hz na configuração padrão. Selecione a mesma frequência no Player. Clique em **Salvar ajustes** se o botão aparecer, depois em **Jogar agora** uma única vez e aguarde os shaders.
6. **Comece com um teste curto.** Use **Continuar** com um save existente em área aberta. Olhe em frente e escolha **Ajustes → Centralizar** com o gatilho direito. Aguarde a confirmação e feche com B. Caminhe, vire devagar e observe os dois olhos. Pare se sentir desconforto.

Se o idioma de exibição do Windows for português, o Player começa em português do Brasil. Nos demais idiomas ou se a detecção falhar, começa em inglês. Escolha **English** ou **Português (BR)** no topo do Player ou no visor em **Ajustes → Conforto → Idioma**. Se a interface estiver em inglês, procure **Settings → Comfort → Language**. A escolha salva tem prioridade.

Em **Conforto**, compare **Imersivo** e **Conforto** com suas alterações atuais. Escolha o que aplicar e selecione **Aplicar seleção** e **Salvar ajustes**. Você pode visualizar um perfil enquanto o jogo está em execução.

## Ultra Performance

Com o jogo fechado, abra **Imagem → Ultra Performance**. O perfil está disponível em qualquer placa compatível. Se você ainda não tem um perfil salvo e o Player detecta até 12 GB de VRAM dedicada, ele seleciona o Ultra Performance automaticamente. Isso inclui o suporte experimental à Radeon. Ainda falta confirmar a jogabilidade em placas de 12 GB.

O perfil começa em **Leve** (até 1280 × 1440 por olho), escala de **80%**, **Native Framegen** e **Balanced** na GeForce ou AMD FSR na Radeon. Os gráficos começam em **Baixo** no VR. O mod preserva os ajustes gráficos salvos para o jogo no monitor.

### PICO

Se o PICO já fornece estéreo, mantenha-o no Menu do jogo. Escolha a escala de VR no Player. Com PICO Quality ativo, resolução dinâmica desligada e a geração de quadros do jogo desligada, o mod pede ao jogo para desativar o upscaling PICO ao definir a resolução de VR. O Menu ainda pode listar PICO para antialiasing.

Verifique a escala ativa em **Ajustes → Desempenho** no VR. Se o jogo mantiver texturas menores, a GeForce com DLSS pode limitar temporariamente a escala a 60%. Sua escolha salva permanece a mesma. Na Radeon, o FSR experimental precisa de entrada em tamanho total. Se o jogo mantiver a resolução reduzida, a imagem fica plana.

Com o jogo fechado, escolha **Imagem → Intermediário** para testar uma combinação de configurações de qualidade. Esse preset usa 100% de escala na GeForce e 80% na Radeon. Defina seu headset para 90 Hz para uma meta de 30 pares estéreo por segundo.

### Como ajustar a imagem

1. Abra **Avançado · gráficos do jogo em VR** e selecione **Nível geral → Baixo** para os oito grupos. Clique em **Salvar ajustes** e jogue um trecho conhecido. Observe a imagem ao caminhar e virar a cabeça.
2. Se estiver fluido, feche o jogo e suba **só Texturas e filtragem** para **Médio**. O nível geral passa a **Personalizado**. Salve, reabra o jogo e repita o mesmo trecho.
3. Se a imagem melhorar e continuar confortável, experimente subir **mais um grupo por vez**. Repita o teste após cada mudança. Se aparecerem engasgos ou falhas visuais, desfaça a última mudança, salve e teste de novo.

Você também pode ajustar nuvens e luz volumétrica, terreno, sombras, nível de detalhe, reflexos, oclusão de ambiente e translucência. **Nível geral** muda todos os grupos para **Baixo**, **Médio** ou **Alto** de uma vez. O ray tracing fica desligado em todos os níveis. Para voltar ao início, clique em **Restaurar Ultra Performance** e depois em **Salvar ajustes**.

**Sombras** também controla a resolução das sombras e as sombras em espaço de tela. **Translucência** usa meia resolução em Baixo e Médio e resolução inteira em Alto. Ao desligar o Ultra Performance, você mantém os oito ajustes salvos para a próxima vez.

### Frequência e geração de quadros

Em **Imagem → Avançado · frequência e multiplicador**, a **Frequência desejada** é uma preferência. A mudança de frequência é feita no aplicativo do visor. **OpenXR agora** mostra a frequência informada durante o jogo. **Última leitura do Player** vem de uma sessão anterior. A escala de **80%** é independente dos Hz.

| Frequência do OpenXR | Meta padrão | Meta do Ultra Performance |
| --- | --- | --- |
| 72 Hz | 36 pares/s × 2 | 24 pares/s × 3 |
| 80 Hz | ≈26,7 pares/s × 3 | 20 pares/s × 4 |
| 90 Hz | 30 pares/s × 3 | 30 pares/s × 3 |
| 120 Hz | 30 pares/s × 4 | 30 pares/s × 4 |

O Ultra Performance começa com preferência por 72 Hz e ativa **Economia** para 72 e 80 Hz. Só vale a opção para a frequência que o OpenXR informar. As metas do Native Framegen são estimativas. Economia é experimental e pode aumentar o atraso. Se notar demora ao virar a cabeça, desative a Economia para essa frequência, salve e reabra o jogo.

## Controles

> **Menu principal** · Se o Guia do VR estiver aberto, feche com **B**. Com a mão esquerda abaixada, mova o analógico esquerdo para cima ou para baixo e confirme com **A** no controle direito.

> Se o menu não responder após fechar o Guia, confira seu perfil em **Controles** e reinicie o jogo. Você ainda pode usar um controle Xbox. Não existe um modo exclusivo para gamepad.

> **Se o menu pedir o direcional**, solte o analógico esquerdo para ele voltar ao centro. Mantenha a mão esquerda junto à orelha esquerda, sem apertar o Grip. Mova o mesmo analógico como direcional (D-pad, ↑ ↓ ← →). Nos menus, o analógico direito também funciona junto à orelha direita. Solte o analógico antes de baixar a mão.

O painel de VR cancela um clique se o controle desconectar. Solte o gatilho antes de tentar novamente.

| Ação | Como fazer |
| --- | --- |
| Abrir o painel VR a pé | Toque no botão Menu escolhido. Segure para abrir o menu do jogo. |
| Abrir o painel VR nos menus do jogo | Segure Menu por um segundo. Durante cenas, o jogo recebe Menu. Algumas sequências não permitem pausa. |
| Navegar no terminal | Mantenha a mão esquerda baixa e use o analógico esquerdo. A prévia do mapa fica parada. |
| Mover o mapa interativo | Use o analógico esquerdo. Leve a mão à orelha para usar o direcional. |
| Subir em cordas e escadas com o analógico | Em **Ajustes → Conforto**, desative **Cordas e escadas com as mãos**. **Duas mãos nas bordas** só afeta a subida pela borda de um obstáculo. |
| Procurar um gesto | No Player, abra **Como jogar** e busque pelo controle ou pela ação. |

### Personalizar controles

1. Feche o jogo. No Player, abra **Controles**. Escolha **Meta Quest** (padrão) se o sistema usa ou emula controles Touch. Com controles Index, mesmo em um visor Pimax, experimente **Valve Index** (experimental). Pressione o trackpad esquerdo com firmeza para abrir o painel.
2. Encontre a função e escolha uma entrada do mesmo tipo. O perfil passa a **Personalizado**. Se outra função já usa essa entrada, as duas trocam de lugar. No padrão do Quest, escolher **B direito** para **Confirmar / pegar** move **Voltar / cancelar** para **A direito**. O clique de cada analógico é independente do movimento. Confira as trocas, clique em **Salvar ajustes** e reabra o jogo. Cada perfil guarda suas próprias escolhas.

Antes de salvar, você pode usar **Desfazer** para reverter a última troca. Para recuperar o padrão no PC, clique em **Restaurar perfil** e **Salvar ajustes**. Com **Exportar JSON** e **Importar JSON**, você pode compartilhar um perfil do DS2 VR por vez.

Se um botão falhar, feche o jogo e abra **Controles**. O Player indica as entradas indisponíveis na última sessão do OpenXR com os dois controles e pode sugerir uma alternativa para Menu, Confirmar ou Voltar. O sistema ainda pode reservar um botão. Não há perfil específico para o PS VR2 Sense.

### Como trocar o botão Menu

Este atalho vale para o perfil padrão do Quest. Se você personalizou o perfil, altere o Menu em [Controles](#personalizar-controles). O mapeamento personalizado tem prioridade sobre `menu_button`.

No Player, abra **Controles → Botão Menu**. Mantenha **Menu esquerdo** ou escolha o clique no analógico esquerdo (**L3**) ou direito (**R3**). Clique em **Salvar ajustes** e reabra o jogo. O Guia e os ícones dos botões acompanham a escolha.

Se escolher L3, use o Menu original para correr. Se escolher R3, use-o para pular. Para desmontar um veículo, mantenha o Menu original e o outro analógico pressionados ao mesmo tempo. Se o visor reservar o Menu original, esse atalho fica indisponível. Você ainda pode balançar os dois braços para correr e levantá-los para pular.

O Player salva `menu_button` em `%LOCALAPPDATA%\ds2vr\fit.json` (`0` para Menu, `1` para L3, `2` para R3). Se o OpenXR não reconhecer o clique, volte a **Menu esquerdo** no Player.

<a name="balance"></a>

### Braços e equilíbrio

Para adaptar o gesto, abra **Ajustes → Conforto → Braços e equilíbrio** no visor e escolha **Medir**. Olhe à frente, solte os gatilhos e os Grips e abra os braços para os lados até onde for confortável. Mantenha a posição por 1 segundo. Uma vibração confirma a medida. O painel mostra a distância para ativar o apoio de cada lado.

Para se equilibrar, abra os dois braços com as mãos abertas enquanto se move ou quando o aviso de equilíbrio aparecer. Cada braço precisa atingir 60% da sua medida (pelo menos 36 cm). Depois você pode dobrar os cotovelos e segurar a 50% (pelo menos 31 cm). Sem calibração, os limites são 45 cm e 38 cm por braço.

<a name="vehicle-visor"></a>

### Visor completo no veículo

Em um veículo, segure o Grip esquerdo junto à sua orelha esquerda. Olhe para um alvo e toque em X quando puder posicionar um marcador. Para descer, solte o Grip ou abaixe a mão, depois solte X e pressione-o novamente. Desligue **Visor completo no veículo** para a bússola compacta.

Para conduzir com o corpo, ative **Conforto → Avançado → Prancha e veículos → Inclinação na prancha**. Essa opção vem desativada. Incline a cabeça e o tronco juntos para fazer uma curva suave. O analógico esquerdo tem prioridade. Centralize o analógico e o corpo antes de se inclinar novamente.

### Como posicionar a escada

**Ajustes → Experimental → Posicionar escada**

**Imersivo** mantém os gestos e os gatilhos de sempre. Escolha **Estabilizado** para mirar com o controle direito sem inclinar a escada ao girar o pulso, ou **Com a cabeça** para mirar com o ponto no centro da visão.

Nos dois modos alternativos, segure o gatilho esquerdo para ver a prévia e aperte o direito para colocar. Solte o esquerdo para cancelar. Aperte **X** na prévia para mudar o tamanho quando disponível. Dá para trocar de modo em VR. A escolha fica salva e não muda a escalada nem a colocação de âncoras.

### Roda de equipamentos e troca de armas

A pé, feche o Guia do VR com **B** se ainda estiver aberto. O tutorial começa em um momento tranquilo. Levar a mão à orelha ativa o direcional. Para abrir a roda, use o **pulso esquerdo**.

1. Solte os dois Grips e os gatilhos. Olhe para o pulso esquerdo como se fosse ver as horas.
2. Centralize o **analógico direito**. Mova para cima (**Armas**), para baixo (**Ferramentas**) ou para a direita (**Ações**). Se a seta da direita indicar **Página**, abra **Armas**, centralize o analógico e toque em **A** para alternar entre as abas.
3. Deixe o analógico voltar ao centro. Continue olhando para o pulso. Aponte com a mão direita ou mova o analógico direito até um item. Quando ele ficar destacado, aperte o **Grip direito** ou toque em **Y** para confirmar. Abaixe o pulso para cancelar.
4. Com a roda fechada, segure o **Grip esquerdo** e toque em **Y** para trocar de arma. Toque só em **Y** para sacar ou guardar.

Para pular ou repetir o tutorial, toque no botão **Menu** escolhido e abra **Guia → Tutorial da roda**. Escolha **Pular** ou **Repetir**. Se estiver desligado, selecione **Ajustes → Conforto → Tutorial → Até aprender**. No Player, busque `roda` em **Como jogar**.

<a name="physical-reload"></a>
**Recarga**

Em **Conforto → Avançado → Combate e recarga → Recarga**, escolha **Automática**, **Manual assistida** ou **Manual física**.

Em qualquer um dos modos manuais, pressione **B** para ejetar antecipadamente um carregador removível. Mantenha o Grip esquerdo pressionado junto ao quadril para pegar um carregador novo. Na inserção assistida, aproxime o carregador da arma. Na inserção física, empurre-o para cima até sentir o clique e solte o Grip. Na escopeta, alinhe o carregador atrás da mão que aciona o gatilho. Acione o ferrolho nas armas longas.

Se o carregador não encaixar com um clique, abaixe-o e tente novamente ou mude para **Manual assistida**.

### Como ler uma escolha

Na Alpha 2, o mod pode mostrar a imagem plana inteira ao detectar opções cortadas em cenas em tempo real. Se aparecer só o direcional, olhe para a frente e mantenha o analógico centralizado. Leve uma das mãos à orelha do mesmo lado, sem apertar o Grip. Aguarde um instante pela imagem inteira. Levantar a mão por si só não envia uma direção.

Quando conseguir ler o texto, mova o analógico dessa mão. Solte o analógico e abaixe a mão. O modo de cena anterior deve voltar alguns segundos depois que as opções sumirem. Se o texto continuar oculto, evite confirmar. Informe o modo da cena, o olho afetado e se virar a cabeça ajudou. Evite spoilers.

## FPS em VR

Na Alpha 5, ative **Imagem → Mostrar FPS em VR** no Player ou **Ajustes → Desempenho → Mostrar FPS em VR** no visor. O contador começa desligado. Feche o painel e aguarde cerca de um segundo. Em primeira pessoa, o contador acompanha a cabeça e fica acima e à direita da mira. Ele fica oculto nos menus e começa uma nova medição quando você volta.

| Leitura | O que conta a cada segundo |
| --- | --- |
| Originais | Pares de imagens que vêm do jogo. Os dois olhos juntos contam como um par. |
| Gerados | Quadros novos do Native Framegen enviados com sucesso. Repetir um quadro não aumenta esse valor. |
| Enviados | Quadros estéreo enviados ao OpenXR, inclusive repetições. |

O valor em **Hz** indica a frequência informada pelo OpenXR. Leia as colunas separadamente. Um quadro gerado já pode usar o original mais recente, por isso a soma das duas primeiras colunas pode superestimar a taxa. Com OFXR, **Gerados** mostra `--`. Pressione **F6** para conferir a camada externa. Anote `--` quando faltar a leitura e `0` quando o contador medir zero.

**Pico** mostra o maior intervalo previsto pelo OpenXR entre pares novos nas últimas cinco leituras. Um pico de 125 ms pode indicar uma travada curta mesmo se os FPS já voltaram ao normal.

## Problemas conhecidos

| Sintoma | O que tentar ou relatar |
| --- | --- |
| Falta o texto de uma escolha | Tente ver a [imagem inteira](#como-ler-uma-escolha) na Alpha 2. Na Alpha 1, o gesto só envia direções. Alguns textos ainda podem ficar ocultos. |
| Bordas cortadas, créditos repetidos, luz acompanhando a cabeça ou câmera abaixo da cena por instantes | Anote o modo da cena e para onde estava olhando. Experimente Janela entre as cenas. |
| Uma perna parece fora do lugar | Centralize de novo. Confira **Ajustes → Conforto → Altura da câmera** e comece em 0 cm. |
| Engasgos, artefatos na chuva ou mãos tremendo | Experimente Balanced. **Performance** é um perfil experimental de imagem. O tamanho **Leve** reduz a resolução independentemente do perfil. |
| Água mais escura em um olho | Anote qual olho e se o chão ao lado também muda. Pode acontecer em Balanced. |
| Dificuldade para guardar ou pegar carga | Descreva a mão, a indicação na tela e até onde precisou esticar o braço. Pare se o movimento causar desconforto. |
| O jogo ou o VR continua aberto ao sair | Anote qual ficou aberto e por quanto tempo. Espere os dois fecharem antes de remover ou atualizar o mod. Houve demora na saída em dois testes extras no simulador. Ainda falta conferir no jogo real. |

## Remover ou atualizar

Saia pelo menu e espere o jogo e o VR fecharem. Extraia o novo ZIP fora da pasta do jogo e abra `DS2 VR Player.exe`. Confira a pasta e a versão exibidas em **Início**.

> [!IMPORTANT]
> O Player da Alpha 5 reconhece a DLL pública da Alpha 4 (`013277d`). Em **Versão anterior**, escolha **Remover**, aguarde **Não instalado** e depois escolha **Instalar**. Nunca sobrescreva uma DLL desconhecida.

Antes de atualizar, feche o jogo, o VR e todos os Players. Faça backup dos saves e, se `%LOCALAPPDATA%\ds2vr\fit.json` existir, copie-o para uma pasta separada. O Player da Alpha 5 preserva e aplica os mapas de controles válidos da Alpha 2.6. Um mapa personalizado completo e válido tem prioridade sobre a escolha simples do botão Menu. Ele não consegue recuperar um layout perdido antes desta atualização.

| O que aparece no Player | O que fazer |
| --- | --- |
| **Versão anterior** | Clique em **Remover** e confirme a pasta e a versão. Para atualizar, clique em **Instalar** depois da remoção. Você pode fazer tudo pelo Player novo, sem precisar do antigo. |
| **Instalado** | A versão deste pacote já está instalada. Para desinstalar, clique em **Remover** e confirme. |
| **Outra DLL** | Pare. Mantenha o arquivo na pasta e confira qual mod o instalou. Uma versão fora da lista pode exigir o Player original. |
| **Não instalado** | Clique em **Instalar** para fazer uma nova instalação. Se só queria remover o mod, pode parar por aqui. |

O Player remove apenas a `version.dll` verificada. Ele confere de novo o tamanho e o SHA-256 das versões anteriores na confirmação, mesmo em instalações manuais. Se o arquivo mudar ou a remoção ficar pendente, clique em **Conferir de novo**. Nunca substitua uma DLL desconhecida.

Depois de desinstalar, confira o jogo normal e seu progresso pelo Steam. Guarde `%LOCALAPPDATA%\ds2vr` com os backups e os ajustes. Remover o mod não restaura um save anterior. Faça suas próprias cópias dos saves antes de instalar manualmente ou abrir o jogo direto pelo Steam.

## Como ajudar no teste

[Conte como foi o teste de compatibilidade](https://github.com/petonexus/ds2-vr/issues/new?template=compatibility.md) mesmo se tudo funcionou. Para uma falha específica, [abra um relato de problema](https://github.com/petonexus/ds2-vr/issues/new?template=bug_report.md). Escreva em inglês no GitHub. Se não tiver acesso ao repositório de código, responda na conversa do convite.

Para testar a placa em 15 minutos, compare **Leve** e **Média** no mesmo trecho, mudando apenas o limite por olho. Pule a segunda passagem se a primeira causar desconforto.

- Informe a versão do Player e do jogo, GPU de desktop ou notebook, VRAM, driver, visor, conexão, runtime e Hz reais.
- Confira o modo ativo, o perfil e a escala em **Ajustes → Desempenho**. Feche o painel e anote [Originais, Gerados e Enviados](#fps-em-vr) em cada passagem. Conte como foi virar a cabeça. Com OFXR, anote à parte a entrada e a saída exibidas por **F6**.
- Diga se conseguiu instalar, carregar o save, jogar, sair e remover. Se algo falhou, descreva os passos para repetir a falha.

Em **Problemas → Detalhes da inicialização**, revise o texto antes de selecionar **Copiar diagnóstico**. A última etapa registrada não confirma a profundidade no visor.

Quando possível, use **Ajustes → Relatório → Marcar problema agora**. Salve o relatório antes de abrir o jogo novamente e revise o conteúdo localmente. A gravação detalhada é opcional e pode incluir movimentos das mãos. Evite publicar spoilers, caminhos pessoais, contas, saves, capturas, logs ou ZIPs de suporte. Consulte as [orientações de privacidade](../SECURITY.md#em-português).

## Sobre

[**Petonexus**](https://github.com/petonexus) · [Visão geral do projeto](https://github.com/petonexus/ds2-vr/blob/main/README.pt-BR.md) · [Código do mod da Alpha 5](https://github.com/petonexus/ds2-vr-releases/releases/download/r48-alpha.5/DS2-VR-R48-e0a9a9e-Source.zip) (`e0a9a9eb999abd03856b8e8d72f4e0e53c32e72d`) · [Termos do jogo](https://store.steampowered.com/eula/3280350_eula_0)

É preciso ter o jogo. O pacote não distribui arquivos do jogo. Consulte `LICENSE.txt`, `THIRD_PARTY.md` e `NOTICES.txt` no ZIP do Player. O projeto é independente de Kojima Productions, Sony Interactive Entertainment e Nixxes.
