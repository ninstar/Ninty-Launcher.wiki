<img alt="Banner" src="https://i.imgur.com/xByluuP.png" width="100%">

**Ninty Launcher • Manual**

1. [Guia do Usuário](#user-do-usuário)  
1.1 [Básico](#básico)  
1.2 [Solução de Problemas](#solução-de-problemas)  
2. [Guia de Customização](#guia-de-customização)  
2.1 [Primeiros Passos](#primeiros-passos)  
2.2 [Referência](#referência)  
3. [Guia do Desenvolvedor](#guia-do-desenvolvedor)  
3.1 [Compilando](#compilando)  
3.2 [Overrides](#overrides)  

# Guia do Usuário

*Esta seção foi feita para ser consultada por qualquer usuário.*

## Básico

### Navegação

|Ação										|Tecla (Teclado)	|Botão (Gamepad)
|-|-|-
|**Navegar pela biblioteca**				|◁, ▷ *ou* A, D	|◁, ▷ *ou* L, R
|**Pular para começo / fim da biblioteca**	|△, ▽ *ou* W, S	|△, ▽
|**Mover aplicativo / jogo**				|Shift 				|X, Y *ou* Select
|**Confirmar**								|Enter				|A *ou* Start
|**Cancelar**								|Backspace 			|B
|**Abrir barra de pesquisa**				|Spacebar 			|*n/d*

### 🌐 Importando ícones/miniaturas da internet

Ao instalar um aplicativo/jogo, se uma miniatura não for encontrada automaticamente a segunda janela vai solicitar por uma, você pode importa-la diretamente da internet:
When installing an application/game, if an thumbnail is not found automatically the second window will ask for one, you can import it directly from the internet:

1. Procure pelo ícone que você quer (deve estar em ``.png``, ``.jpg`` ou ``.gif``)
2. Copie seu URL.
3. Cole-o na barra de **nome**, selecione **abrir**.

### Alterando um título

Coloque o seletor sobre o aplicativo ou jogo que deseja modificar e clique no título acima da miniatura.

> **Obs.:** Os títulos só podem ter até 32 caracteres.

### Removendo plano de fundo

Selecione a opção de adicionar um novo plano de fundo e, na janela que aparecer, selecione **cancelar**, o plano de fundo anterior será removido do launcher.

### Alternando entre relógio 12h ~ 24h

Você pode alternar entre o relógio de 12 horas (AM/PM) e de 24 horas ao **clicar no texto que exibe sua hora atual** no canto superior esquerdo da interface.

### Bloqueando a interface


Se você passar o cursor sobre o ícone do **relógio** 🕓 no canto superior esquerdo da interface, um ícone de **cadeado** 🔓 aparecerá, **clicando nele 3 vezes** o ícone ficará rosa e a interface será bloqueada.
Com a interface bloqueada, as seguintes opções serão restritas a quaisquer modificações:
- Aplicativos / jogos na biblioteca.
- Plano de fundo atual.
- Configurações do launcher.
- Tipo de relógio.

> **Obs.:** Você pode desbloquear a interface a qualquer momento, seguindo o mesmo procedimento inicial.

### Fazendo backup dos seus dados

Cada usuário em seu computador tem seu próprio perfil no Ninty; se você planeja mudar de conta, você pode facilmente fazer backup de todos os seus dados para serem restaurados posteriormente:

1. Abra as **configurações** ⚙ do launcher.
2. Selecione **pasta de perfil** 📁.
3. Um diretório será aberto em seu explorador de arquivos, aqui você pode copiar todos os seus arquivos para um local seguro ou compactá-los em um arquivo ``.zip``.

> **Obs.:** Isso não fará backup dos executáveis de seus aplicativos/jogos, apenas das preferências da biblioteca, registro de tempo e configurações pessoais.

### Guia Eletrônico

**Ninny** <img alt="coursebot" src="https://i.imgur.com/jLoh5vj.png" width="24">  é a assistente oficial do Ninty Launcher e sua guia:

- Ao iniciar o launcher pela primeira vez, ela lhe dará uma visão geral da interface principal e explicará o que cada opção no menu de configurações do launcher faz.

- Se permitido, ela o notificará sobre novas atualizações para o launcher.

> **Dica:** Você pode acessar a guia a qualquer momento nas **configurações** ⚙ do launcher.

##  Solução de Problemas

### Soluções gerais

Os seguintes passos podem evitar/resolver problemas comuns relacionados ao funcionamento geral do launcher:

+ Vá até o arquivo ``.zip`` que você baixou contendo o launcher, clique com botão direito do mouse sobre o arquivo e vá em ``Propriedades``, marque a caixa ``Desbloquear`` e clique no botão **aplicar**, extraia o launcher novamente e então o execute como **administrador** se possível. Isso pode resolver problemas relacionadas a permissões.

+ Evite armazenar o launcher e seus arquivos em diretórios com caracteres especiais (Ex.: ``â,Ñ,ç,&.``). Se você ainda estiver tendo algum problema com a inicialização do launcher, tente move-lo para o drive principal, geralmente ``C\``. Você também pode tentar isso para seus aplicativos e jogos instalados em sua biblioteca.

+ Se o launcher parece entrar em carregamentos infinitos ou não conseguir se conectar à internet, é provável que o seu sistema esteja impedindo o launcher de usar certos recursos de rede, verifique as configurações de antivírus e do firewall.

### Soluções específicas

• **A interface está com bugs visuais para mim.**
> Vá para o menu **configurações** ⚙ e mude para o modo de **renderização da interface**.

• **Meu ponteiro do mouse não está funcionando corretamente, ele não consegue alcançar certas partes da interface.**
> Se o problema estiver acontecendo no modo de janela, pressione **ALT + Enter** para alternar para o modo de tela cheia, depois vá para o menu **configurações** ⚙ e e mude para o modo de **renderização da interface** para uma opção diferente, volte para o modo de janela e veja se o ponteiro funciona corretamente.

• **Não consigo iniciar nada, mas nenhuma mensagem de erro aparece.**
> Primeiro, certifique-se de usar a versão mais recente. Se o Ninty estiver baixando algo (veja se há um ícone de conexão no canto superior esquerdo da interface), você precisa esperar que esta tarefa termine antes de iniciar qualquer coisa, mas se estiver demorando mais do que o normal, o launcher pode estar tendo problemas para baixar certos arquivos. isso pode ser devido a algo imposto pelo seu antivírus ou firewall. Veja a seção [Soluções gerais](#soluções-gerais).

• **Quando tento iniciar um jogo, ele trava o launcher.**
> Tente reinstalar o jogo na biblioteca como um atalho.

• **Quando eu começo um jogo, o tempo não é registrado e o launcher não é minimizado.**
> Este recurso funciona apenas com jogos que possuem apenas uma única instância de janela em execução, por exemplo, se você estiver tentando executar um jogo que possui seu próprio launcher, às vezes não funcionará. Reinstale-o na sua biblioteca como um atalho.

• **As anexos em forwarder não estão funcionando.**
> Se o aplicativo que você está usando como forwarder precisa de um parâmetro especial para executar arquivos anexados, ele não funcionará com o Ninty. Mas se o aplicativo não precisa de um parâmetro especial, o problema pode estar relacionado às permissões, consulte a seção [Soluções gerais](#soluções-gerais).

• **Rich presence não está funcionando com alguns jogos.**
> Se o jogo que você iniciou tiver seu próprio rich presence, ele sempre substituirá o padrão. Para atalhos, o Ninty não mudará o status.

• **Atualizei o Ninty, mas o launcher está fechando / travando quando tento iniciá-lo.**
> Feche o Ninty Launcher, abra seu explorador de arquivos, na barra de endereço digite: ``%localappdata%\Ninty_Launcher``, vá para esse diretório e exclua todos os arquivos existentes com exceção da pasta ``collection``, então abra o Ninty novamente.

## Guia de Customização

## Primeiros passos

Existem muitos temas de amostra incluídos no Ninty que você pode usar para criar seus próprios planos de fundos personalizados.

Aqui estão algumas recomendações que você deve levar em consideração:

1. Embora não haja um tamanho específico, é recomendável usar **proporção 16:9** (como ``1280x720px``) para seus planos de fundo.
2. **O arquivo de música deve estar em** ``.ogg`` (*Vorbis*)
	- Eu recomendo usar o [Audacity](https://www.audacityteam.org/) para exportar para este formato.
	- O nome do arquivo deve ser o mesmo que o arquivo de imagem do seu plano de fundo para funcionar, então se o seu plano de fundo se chama ``meutema.png``, o arquivo de música deve se chamar ``meutema.ogg``.
3. O Ninty usa **animações baseadas em faixas** (Strip), portanto, para todas as animações, cada quadro fica ao lado do outro em um único arquivo.
4. **Não faça animações muito longas**, lembre-se de que todos os frames são carregados na memória de uma vez, então animações muito longas podem ter um grande impacto no desempenho.

## Referência

Aqui está uma lista do conteúdo do arquivo de configuração e como usar seus parâmetros. O nome do arquivo deve ser o mesmo que o arquivo do seu plano de fundo para funcionar, então se o seu plano de fundo se chama ``meutema.png``, o arquivo de configuração deve se chamar ``meutema.ini``.

• **Arquivo de configuração** (Com valores padrões)
```ini
[NINTY_WALLPAPER]
theme = "1"
opaquebuttons = "1"
tiled = "0"
stretched = "0"
smooth = "1"

horizontal_offset = "0"
vertical_offset = "0"

horizontal_scrolling = "0"
vertical_scrolling = "0"

animframes = "1"
animspeed = "0"

huecolor = "0"
cursor_hue = "0"

cursor_luminosityA = "255"
cursor_saturationA = "255"

cursor_luminosityB = "64"
cursor_saturationB = "255"
```

• **Descrição dos parâmetros**

**theme** = ...
|Estado|Resultado
|-|-|
|``0``|Define a interface para tema **claro**.
|``1``|Define a interface para tema **escuro**.

**opaquebuttons** = ...
|Estado|Resultado
|-|-|
|``0``|Torna todos os ícones **translúcidos**.
|``1``|Torna todos os ícones **opacos**.

**tiled** = ...
|Estado|Resultado
|-|-|
|``0``|O plano de fundo é exibido em um único local.
|``1``|O plano de fundo é exibido em blocos (horizontal e verticalmente).

**stretched** = ...
|Estado|Resultado
|-|-|
|``0``|O plano de fundo é mantido na proporção original.
|``1``|Estende o plano de fundo ao tamanho da janela.
> Se usado, ele substitui o parâmetro **tiled**.

**smooth** = ...
|Estado|Resultado
|-|-|
|``0``|Sem anti-aliasing.
|``1``|Com anti-aliasing automático, o plano de fundo aparecerá mais suave quando redimensionado.
> O Ninty determinará automaticamente o nível de anti-aliasing com base na resolução da sua tela.

**horizontal_offset** = ...  
**vertical_offset** = ...
|Estado|Resultado
|-|-|
|``Qualquer valor``|Posição inicial do plano de fundo em relação à janela (em pixels).
> Você também pode usar valores negativos.


**horizontal_scroll** = ...  
**vertical_scroll** = ...
|Estado|Resultado
|-|-|
|``Qualquer valor``|Scrolling speed of the wallpaper (in pixels)
> Valores negativos farão a rolagem ir na direção oposta. Você também pode usar decimais.

**animframes** = ...  
|Estado|Resultado
|-|-
|``Qualquer valor``|A quantidade de quadros para animar.

**animspeed** = ...  
|Estado|Resultado
|-|-
|``Qualquer valor``|Quanto tempo leva para a animação avançar um quadro (em quadros).

**huecolor** = ...  
**cursor_hue** = ...  
|Estado|Resultado
|-|-
|``1`` ~ ``255``|Define a matiz base da interface (huecolor) e/ou cursor (cursor_hue). Veja a imagem abaixo:

![HUE Example](https://i.imgur.com/jJDaC6l.png)

> Se definido como ``0``, ele usará a cor padrão do Ninty.

 **cursor_luminosity_A/B** = ...  
 **cursor_saturation_A/B** =...
|Estado|Resultado
|-|-
|``0`` ~ ``255``|Os componentes de **luminosidade** e **saturação** da **matiz** do cursor (*HLS*).

Você pode usar este [seletor HSL](https://hslpicker.com/) para obter os componentes que deseja, você pode realizar os seguintes cálculos para converter com precisão os valores HSL para que sejam compatíveis com o seu tema:

``**H** × (256 ÷ 360)`` | *Converte matiz de 360º em 256 unidades.*  
``**S** × (256 ÷ 100)`` | *Converte a porcentagem de saturação  em 256 unidades.*
``**L** × (256 ÷ 100)`` | *Converte a porcentagem de luminosidade em 256 unidades.*   

> **A** e **B** são usados para animar a cor, se você definir ambos com o mesmo valor a cor será estática.

# Guia do Desenvolvedor

*Esta seção foi feita especificamente para desenvolvedores e pessoas interessadas em modificar o jogo.*

## Compilando

Para compilar você precisará de:

- *GameMaker Studio 2 - Runtime v23.1.1.212*.
	1. Baixe o repositório.
	2. Abra ``/Project/Ninty_Launcher.yyp`` como um projeto.
	3. Vá para **Build** > **Create Executable**.

## Overrides

### Redirecionamento da base de dados

Você pode redirecionar para onde o Ninty busca por miniaturas predefinidas, criando um novo arquivo chamado ``NETWORK.cfg`` no mesmo diretório que o layncher com o seguinte conteúdo:
```ini
[REDIRECT]
appdb = "X"
```
> **X** é para onde vai o URL do seu arquivo de banco de dados. Você pode encontrar o padrão [aqui](https://github.com/ninstar/NL-TitleDB/blob/main/database.ini).