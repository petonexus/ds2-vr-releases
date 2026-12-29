# Death Stranding 2 VR · Player

[English](README.md) · [Versões](https://github.com/petonexus/ds2-vr-releases/releases) · [Controles](#controles) · [Problemas conhecidos](#problemas-conhecidos) · [Remover ou atualizar](#remover-ou-atualizar)

Mod gratuito e não oficial de *Death Stranding 2: On the Beach* para Windows no Steam. Ande em primeira pessoa, pegue cargas com as mãos e abra o mapa em VR.

**Alpha de compatibilidade.** A primeira hora no visor incluiu uma entrega, combate, o mapa e um salvamento manual. Ainda falta validar a campanha completa e descobrir os requisitos mínimos de vídeo.

> [!IMPORTANT]
> **Faça uma cópia dos seus saves antes de jogar.** Em algumas cenas, aparece só o direcional e o texto das escolhas fica cortado, inclusive em Janela. Evite confirmar uma opção que você não consegue ler.

## Baixar o Player

1. Abra [Releases](https://github.com/petonexus/ds2-vr-releases/releases). Nas notas da **Pre-release**, confira a versão do jogo. Se não aparecer um ZIP do Player, ainda não há pacote disponível para você baixar.
2. Em **Assets**, escolha o **ZIP do Player** que contém `DS2 VR Player.exe`. O arquivo com final `-Source.zip` contém o código do mod daquela versão. Os arquivos automáticos **Source code** deste repositório contêm apenas a documentação das versões.
3. Compare o SHA-256 completo com o valor nas notas da versão. No PowerShell, substitua `PLAYER.zip` pelo nome exato do arquivo baixado.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\PLAYER.zip'
```

O executável e a DLL da alpha não têm assinatura digital. Se o valor for diferente ou o Windows bloquear um arquivo, pare e informe o aviso. Mantenha as proteções do computador ativas.

## Configuração testada

| Componente | Primeira sessão no visor · R47 `aa9eb66` |
| --- | --- |
| Jogo | Steam para Windows, `1.10.89.0`, Direct3D 12 |
| PC | Windows 11 Pro, Core i5-13400F, 64 GB de RAM |
| Placa | GeForce RTX 4080 SUPER com 16 GB de VRAM |
| Visor | Meta Quest 3, Virtual Desktop OpenXR (VDXR), 90 Hz |
| Controles | Dois controles rastreados com perfil Touch |
| Imagem | Native Framegen, quase toda a sessão em Balanced, até 1792 × 2016 por olho |

Essa é a configuração de referência. **Ainda não sabemos qual é a GPU mínima nem quanta VRAM é necessária.** Faltam relatos independentes com a RTX 5070, placas com menos memória, Radeon e outras combinações de visor e runtime. O suporte à Radeon é experimental. Placas Intel ainda não têm suporte. Confira nas notas os testes feitos em cada versão.

## Instalar e jogar

1. **Proteja seu progresso.** Feche o jogo, confira a conta no Steam e espere a sincronização. Guarde uma cópia da pasta inteira `Documentos\DEATH STRANDING 2 - ON THE BEACH` em outro local seguro. O Player usa os saves normais. Ele também faz uma cópia local ao instalar e antes de cada **Jogar agora**. Ele não confere a conta nem a sincronização na nuvem.
2. **Extraia o ZIP fora da pasta do jogo.** Leia `LEIA-ME.txt`. Guarde a pasta extraída para remover o mod depois. Em uma Radeon, abra primeiro o jogo sem o mod para criar as opções gráficas. Se outro mod já usa `version.dll`, pare antes de instalar.
3. **Abra `DS2 VR Player.exe`.** Confira a pasta de `DS2.exe`. Clique em **Instalar** e aguarde **Instalado**. Se o backup falhar ou o progresso sumir, pare e confira a conta e os arquivos. O Player funciona sem instalar Python.
4. **Conecte o visor.** Escolha o OpenXR dele. Comece sem geração externa de quadros, inclusive OFXR. Em GeForce, experimente **Native Framegen**, **Balanced**, escala de **80%** e cenas em **Janela**. Com menos VRAM, comece pelo tamanho **Leve** (até 1280 × 1440 por olho). Em Radeon, use os ajustes de AMD FSR indicados no Player.
5. **Confira a frequência.** Se disponível, escolha 90 Hz no aplicativo do visor e no Player. A 90 Hz com geração 3×, a meta é de 30 pares reais de imagens por segundo. O desempenho varia. Salve os ajustes, clique uma vez em **Jogar agora** e aguarde os shaders.
6. **Comece com um teste curto.** Use **Continuar** com um save existente em área aberta. Olhe em frente e escolha **Ajustes → Centralizar** com o gatilho direito. Aguarde a confirmação e feche com B. Caminhe, vire devagar e observe os dois olhos. Pare se sentir desconforto.

Se o idioma de exibição do Windows for português, o Player começa em português do Brasil. Nos demais idiomas ou se a detecção falhar, começa em inglês. Troque no topo do Player ou no visor em **Ajustes → Conforto → Idioma**. Se a interface estiver em inglês, procure **Settings → Comfort → Language**. Sua escolha fica salva.

## Controles

> **O menu não responde ao analógico?** Solte o analógico esquerdo para ele voltar ao centro. Mantenha a mão esquerda junto à orelha esquerda e mova o mesmo analógico. Ele vira o direcional (D-pad, ↑ ↓ ← →). Não precisa apertar o Grip. Nos menus, também funciona com o analógico direito junto à orelha direita. Solte o analógico antes de baixar a mão.

| Ação | Como fazer |
| --- | --- |
| Abrir o painel VR a pé | Toque em Menu no controle esquerdo. Segure para abrir o menu do jogo. |
| Abrir o painel VR nos menus do jogo | Segure Menu por um segundo. Durante cenas, o jogo recebe Menu. Algumas sequências não permitem pausa. |
| Navegar no terminal | Mantenha a mão esquerda baixa e use o analógico esquerdo. A prévia do mapa fica parada. |
| Mover o mapa interativo | Use o analógico esquerdo. Leve a mão à orelha para usar o direcional. |
| Procurar um gesto | No Player, abra **Como jogar** e busque pelo controle ou pela ação. |

## Problemas conhecidos

| Sintoma | O que tentar ou relatar |
| --- | --- |
| Falta o texto de uma escolha | O gesto do direcional envia o comando, mas não recupera o texto. Informe se o corte muda ao olhar para a frente. Ainda não há solução confirmada. |
| Bordas cortadas, créditos repetidos, luz acompanhando a cabeça ou câmera abaixo da cena por instantes | Anote o modo da cena e para onde estava olhando. Experimente Janela entre as cenas. |
| Uma perna parece fora do lugar | Centralize de novo. Confira **Ajustes → Conforto → Altura da câmera** e comece em 0 cm. |
| Engasgos, artefatos na chuva ou mãos tremendo | Experimente Balanced. **Performance** é um perfil experimental de imagem. O tamanho **Leve** reduz a resolução independentemente do perfil. |
| Água mais escura em um olho | Anote qual olho e se o chão ao lado também muda. Pode acontecer em Balanced. |
| Dificuldade para guardar ou pegar carga | Descreva a mão, a indicação na tela e até onde precisou esticar o braço. Pare se o movimento causar desconforto. |

## Remover ou atualizar

Saia pelo menu do jogo e espere ele fechar. Clique em **Remover** no mesmo Player que usou para instalar. Confira o jogo normal e seu progresso pelo Steam. Guarde `%LOCALAPPDATA%\ds2vr` com as cópias e os ajustes. Remover o mod não restaura um save anterior.

Para atualizar, remova a versão anterior e extraia a nova em outra pasta. Se instalou manualmente, confira o hash da DLL e siga as instruções de remoção daquela versão. Nunca substitua ou remova uma DLL desconhecida. A instalação manual e a abertura direta pelo Steam exigem cópias dos saves feitas por você.

## Como ajudar no teste

[Conte como foi o teste de compatibilidade](https://github.com/petonexus/ds2-vr/issues/new?template=compatibility.md) mesmo se tudo funcionou. Para uma falha específica, [abra um relato de problema](https://github.com/petonexus/ds2-vr/issues/new?template=bug_report.md). Escreva em inglês no GitHub. Se não tiver acesso ao repositório de código, responda na conversa do convite.

Para testar a placa em 15 minutos, compare **Leve** e **Média** no mesmo trecho, mudando apenas o limite por olho. Pule a segunda passagem se a primeira causar desconforto.

- Informe a versão do Player e do jogo, GPU de desktop ou notebook, VRAM, driver, visor, conexão, runtime e Hz reais.
- Em **Ajustes → Desempenho**, confira o modo ativo, o perfil, a escala e os pares reais/s. Conte como foi virar a cabeça com o painel fechado.
- Diga se conseguiu instalar, carregar o save, jogar, sair e remover. Se algo falhou, descreva os passos para repetir a falha.

Quando possível, use **Ajustes → Relatório → Marcar problema agora**. Salve o relatório antes de abrir o jogo novamente e revise o conteúdo localmente. A gravação detalhada é opcional e pode incluir movimentos das mãos. Evite publicar spoilers, caminhos pessoais, contas, saves, capturas, logs ou ZIPs de suporte. Consulte as [orientações de privacidade](SECURITY.md).

## Sobre

Por Marco ([petonexus](https://github.com/petonexus)). [Código do mod](https://github.com/petonexus/ds2-vr) · [Termos do jogo](https://store.steampowered.com/eula/3280350_eula_0)

É preciso ter o jogo. O pacote não distribui arquivos do jogo. Consulte `LICENSE.txt`, `THIRD_PARTY.md` e `NOTICES.txt` no ZIP do Player. O projeto é independente de Kojima Productions, Sony Interactive Entertainment e Nixxes.
