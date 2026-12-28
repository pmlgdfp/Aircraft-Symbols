# Aircraft Symbols

Os aviões em bolinha, no radar e no radar de solo.

[English](README.md) · **Português** · [Descarregar](https://github.com/pmlgdfp/Aircraft-Symbols/releases/latest) · [Manual em PDF](manual/Aircraft-Symbols-Manual-PT.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Aircraft-Symbols/total?label=downloads)

![Aircraft Symbols](images/aircraft-symbols-ground.png)

## Instalar e usar, em resumo

1. Descarrega [`Aircraft-Symbols-Quick.exe`](https://github.com/pmlgdfp/Aircraft-Symbols/releases/latest/download/Aircraft-Symbols-Quick.exe), fecha o EuroScope e dá-lhe dois cliques. Ele instala tudo sozinho.
2. Abre o EuroScope.
3. Não há nada para ligar: os aviões já aparecem em bolinha.

Também há o instalador normal, o `.zip` e os ficheiros soltos: está tudo em [Instalar](#instalar).

## Introdução

### O que é

O **Aircraft Symbols** mostra os aviões como uma bolinha. No radar substitui os símbolos do TopSky, e no radar de solo tira a forma do avião e deixa só a bolinha com a etiqueta.

### Para que serve

- Ver o mapa por baixo dos aviões.
- Saber ao certo onde está cada avião: é o centro da bolinha.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, nos [Releases](https://github.com/pmlgdfp/Aircraft-Symbols/releases/latest). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`Aircraft-Symbols-Quick.exe`](https://github.com/pmlgdfp/Aircraft-Symbols/releases/latest/download/Aircraft-Symbols-Quick.exe) | Rápido. Dois cliques e fica pronto: encontra o EuroScope, instala e liga. Com mais dois cliques, tira. |
| [`Aircraft-Symbols-Setup.exe`](https://github.com/pmlgdfp/Aircraft-Symbols/releases/latest/download/Aircraft-Symbols-Setup.exe) | Normal. Instalador em que escolhes a pasta. |
| [`Aircraft-Symbols.zip`](https://github.com/pmlgdfp/Aircraft-Symbols/releases/latest/download/Aircraft-Symbols.zip) | Tudo numa pasta, com este manual e as licenças. |
| [`TopSkySymbols.txt`](https://github.com/pmlgdfp/Aircraft-Symbols/releases/latest/download/TopSkySymbols.txt) | Os símbolos do radar. |
| [`GRpluginSymbols.txt`](https://github.com/pmlgdfp/Aircraft-Symbols/releases/latest/download/GRpluginSymbols.txt) | Os símbolos do radar de solo. |
| [`GRpluginSettingsLocal-lines.txt`](https://github.com/pmlgdfp/Aircraft-Symbols/releases/latest/download/GRpluginSettingsLocal-lines.txt) | As linhas que tiram a forma do avião no radar de solo. |

### Rápido

1. Fecha o EuroScope.
2. Dá dois cliques em **Aircraft-Symbols-Quick.exe** e aceita o pedido de permissão do Windows. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Quando disser **Feito**, abre o EuroScope.

> [!TIP]
> Para tirar, abre outra vez o **Aircraft-Symbols-Quick.exe** e responde **Sim**. Se a vACC mandar um pacote novo e a ferramenta deixar de aparecer, abre-o também: volta a ligá-la.

### Normal e à mão

1. Fecha o EuroScope.
2. Abre **Aircraft-Symbols-Setup.exe** e escolhe a pasta do pacote da tua vACC. Ele guarda uma cópia dos ficheiros que lá estão, com `.before` no fim do nome.
3. À mão: guarda tu uma cópia e põe **TopSkySymbols.txt** na pasta do TopSky e **GRpluginSymbols.txt** na pasta do Ground Radar. Cola as linhas do terceiro ficheiro em `GRpluginSettingsLocal.txt`, no princípio e no fim, como lá diz.
4. Abre o EuroScope.

### Tirar

Abre outra vez o **Aircraft-Symbols-Quick.exe** e responde **Sim**: os ficheiros voltam a ser os de antes.

## No radar

### No radar

![No radar](images/aircraft-symbols-numbered.png)

| N.º | O que é |
|---|---|
| **1** | O avião: uma bolinha. O traço liga-a à etiqueta. |
| **2** | Os pontos por onde passou. |
| **3** | Para onde vai. |

### No radar de solo

![No radar de solo](images/aircraft-symbols-ground-numbered.png)

| N.º | O que é |
|---|---|
| **1** | Avião identificado: a bolinha, com o indicativo e o tipo. As partidas são azuis. |
| **2** | As chegadas têm a cor das chegadas. |

### Todos os símbolos

![Todos os símbolos](images/aircraft-symbols-set-numbered.png)

### O que quer dizer cada símbolo

| O que se vê | Significado |
|---|---|
| **NODAPS, DAPS** | Avião no radar. |
| **NODAPS_DIV, DAPS_DIV** | O círculo à volta: o avião não está a seguir a rota. |
| **NODAPS_SPI, DAPS_SPI** | O piloto carregou em IDENT. |
| **UNCONTROLLED** | Voo que ninguém controla. |
| **COASTED** | O radar deixou de o ver: é a última posição. |
| **GND_SSR** | No solo, avião com o transponder ligado. |
| **GND_PRIMARY** | No solo, avião com o transponder desligado. |
| **GND_HISTORY** | No solo, um ponto do rasto. |

## Passo a passo

### Usar

1. Não há nada para ligar: os aviões já aparecem em bolinha.
2. No radar de solo, clica na etiqueta como antes. O avião é a bolinha.

### Mudar um símbolo

1. Abre **TopSkySymbols.txt** no Bloco de notas.
2. Em `ARC:0:0:5:0:360`, o `5` é o raio, em pontos do ecrã. Um número maior faz a bolinha maior.
3. Guarda e abre o EuroScope.

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| No radar de solo ainda se vê a forma do avião. | No menu do Ground Radar, desliga **RAW VIDEO**. |
| O Windows não deixa abrir o ficheiro. | Botão direito no ficheiro > **Propriedades** > visto em **Desbloquear** > **OK**. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/Aircraft-Symbols/issues).

## Código

Os símbolos estão em [`src`](src). O `Aircraft-Symbols.recipe` diz ao instalador que ficheiros troca e que linhas junta.

Os instaladores estão em [`installer`](installer) (NSIS). O [`plugon.cpp`](installer/plugon.cpp) é o que liga os plugins nos perfis do EuroScope.

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
