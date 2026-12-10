# Painel de Controle (KDE Plasma)

> **Esse projeto é mantido pela Catther development.** O projeto foi escrito para o [projeto Doortable](https://github.com/Catther-team/Doortable) e portanto, ele se utiliza da base do Debian stable. (o projeto pode estar atrasado em relação ao KDE).

> **Este projeto foi feito por IA.** O código, a documentação e este README foram
> escritos pelo Claude (IA da Anthropic), a partir de pedidos e revisões de uma pessoa.
> O projeto pode ter erros: leia e teste
> antes de usar em produção ou de distribuir.

> **Esse projeto está em revisão por mãos humanas.** A partir do dono, de desenvolvedores voluntários do projeto, claude (IA da Anthropic) e chatgpt (IA da OpenAI). Portanto, o projeto está em alpha e sendo revisado cada vez mais.
> Saiba mais indo em "release"

Alternativa ao *Configurações do Sistema* do KDE com a organização do Painel de
Controle do Windows 7: tela inicial por **categorias**, páginas de categoria com
os itens e suas tarefas, **Todos os Itens** (ícones grandes/pequenos), barra de
endereço com voltar/avançar e **busca** (ignora acentos).

É inspirado no Windows 7, não é cópia: não usa imagens nem ícones dele.

## Como ele acompanha o KDE

- Qt puro, sem estilo próprio: usa o estilo, a paleta (claro/escuro) e o **tema de ícones**
  que o Plasma estiver usando. Títulos, links e fundos saem das cores do tema.
- Cada item abre o **módulo real** do KDE (`kcmshell6 <módulo>`), então nada é
  reimplementado: o que muda no painel é só a porta de entrada.
- Na abertura ele pergunta ao sistema quais módulos existem. Item sem módulo/programa
  instalado **some** (nada de link morto); categoria vazia some também.
- A página **Sistema** lê dados reais (distro, Plasma, kernel, CPU, RAM, nome do PC).

## Dependências (Debian 13 / Trixie, Plasma 6)

    sudo apt install python3-pyqt6 kde-cli-tools plasma-desktop

Opcionais que habilitam mais itens: `plasma-discover`, `plasma-nm`, `bluedevil`,
`print-manager`, `plasma-firewall` (ou `gufw`), `sddm-kcm`, `kinfocenter`,
`plasma-systemmonitor`, `timeshift`, `flatpak-kcm`, `kwalletmanager`.

## Rodar / instalar

    ./painel-de-controle                 # direto da pasta
    sudo ./install.sh                    # instala em /usr/local
    PREFIX=$HOME/.local ./install.sh     # instala só para o seu usuário
    sudo ./uninstall.sh

## Quando um item não aparece

    ./painel-de-controle --debug-kcm

Mostra quantos módulos foram detectados e lista cada item escondido com os ids
candidatos. Se um módulo existe no seu KDE com **outro id**, é só adicioná-lo na
lista `kcm=(...)` do item em `painel_controle/catalog.py`.

## Opções de desenvolvimento

    --view category|large|small   visão inicial
    --go home|cat:<id>|system|search:<texto>
    --shot arquivo.png            salva uma captura e sai
    --assume-available            mostra tudo, mesmo sem KDE (só para ver o visual)

## Estrutura

    painel_controle/catalog.py   categorias, itens e módulos do KDE que cada tarefa abre
    painel_controle/backend.py   detecção de módulos e abertura (kcmshell6 / programas)
    painel_controle/app.py       janela, navegação e páginas
    painel_controle/widgets.py   links, blocos, barra lateral, barra de endereço
    painel_controle/theme.py     cores e ícones derivados do tema ativo
    painel_controle/sysinfo.py   dados da página Sistema

## Estado

Primeira versão. Testada com Qt offscreen (estilo Fusion + ícones Breeze, claro e
escuro) e com um `kcmshell6` de mentira para validar a detecção e a abertura dos
módulos. **Ainda não foi testada num Plasma 6 real**: os ids dos módulos vêm de
conhecimento do Plasma 6 e podem precisar de ajuste (use `--debug-kcm`).

## Autoria

Escrito por IA (Claude, Anthropic) sob direção e revisão humana. Quem publicar ou
redistribuir este projeto deve manter este aviso.
