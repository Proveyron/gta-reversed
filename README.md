## gtasa-reversed [![Build Status](https://github.com/gta-reversed/gta-reversed/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/gta-reversed/gta-reversed/actions?query=workflow%3ABuild)

Um projeto para reverter completamente o Grand Theft Auto San Andreas e reescrever e documentar todas as funções.

### Comunidade
Por favor, junte-se à nossa comunidade Discord: [GTA Groupies](https://discord.gg/FG8XJ5Npqe) [O convite é permanente, fique à vontade para compartilhá-lo!]

## Sobre o projeto
Construir este projeto resultará em um arquivo DLL que pode ser injetado no GTA:SA usando qualquer carregador ASI disponível. Após a injeção do arquivo DLL, as funções do jogo serão substituídas pelas invertidas. O jogo se comportará da mesma forma. Agora, se fizermos alguma alteração no código invertido, ela terá efeito no jogo. O objetivo é continuar revertendo até que o jogo inteiro seja revertido para compilar um executável independente.

## Progresso
O progresso das aulas invertidas pode ser rastreado [here](docs/ReversedClasses.md). (precisa ser atualizado) Atualmente estimamos que cerca de 50-60% do código está pronto. Como este projeto é feito como um hobby e trabalhado em intervalos irregulares, **não há estimativa de quando será concluído.**

## Instruções de construção
#### 0. Requisitos/Pré-requisitos
* [Visual Studio 2026](https://visualstudio.microsoft.com/en/downloads/)
* [Python](https://www.python.org/downloads/) >= 3.x (para Conan)
* [Conan](https://docs.conan.io/2/installation.html#install-with-pip-recommended) (>= 2.x)
* [CMake](https://cmake.org/download/) (>= 4.2.0)

#### 1. Instale Python e Conan
* Instale o [latest Python](https://www.python.org/downloads/) [Ao instalar, certifique-se de marcar a caixa de seleção "Adicionar ao PATH"!]
* Instale o Conan usando `pip install conan` [Talvez seja necessário recarregar o console se você instalou o Python recentemente.] (Veja [guide](https://docs.conan.io/2/installation.html#install-with-pip-recommended) )
* Se você estiver instalando o Conan pela primeira vez, execute também `conan profile detect`

#### 2. Configurando o VS
0) Execute o script de configuração com `python setup.py ` - O padrão é ` windows-msvc ` x86 Debug. Se você quiser uma configuração diferente você deve passar Conan config/options para o script (ex.: ` python setup.py -s arch=x86 -s build_type=Release ` ) ou usar perfis customizados. 1) Abra a pasta com a integração nativa do CMake do VS (clique com o botão direito -> "Abrir no Visual Studio") - O `.sln ` gerado pelo CMake deveria (em teoria) funcionar também, mas a integração do CMake funciona um pouco melhor. 2) Se você quiser apenas construir, use ` python setup.py --build ` (ou se tiver experiência com ` conan`, você também pode usá-lo diretamente)

### 3. Configure o jogo e o ASI
0. GTA SA ***Exe compacto***: Nosso código exige que você use este exe, caso contrário, você experimentará travamentos aleatórios.**Você deve possuir o jogo e os recursos originais para que isso funcione.**

> [!IMPORTANT]
> GTA SA ***Compact exe***is not the same as***1.0 US exe***, so check that your executable is exactly `5'189'632 bytes` (4.94 MiB).

1. Para instalar todos os arquivos necessários (após compilar o projeto!), execute `contrib/install.py` com **__privilégios de administrador__** [Necessário para criar links simbólicos no Windows] no diretório raiz.
Alternativamente, você pode instalá-los sozinho:
 * [ASI Loader](https://gtaforums.com/topic/523982-relopensrc-silents-asi-loader/)
 * Mouse Fix (**dinput8.dll**) [Pode ser encontrado no zip na pasta `contrib`]

Você pode baixá-los em um único [archive](https://github.com/gta-reversed/gta-reversed-modern/blob/master/contrib/plugins.zip).

### Outros plug-ins
O uso de outros plug-ins (além dos que testamos) é fortemente desencorajado e não oferecemos __**suporte**__.

## Contribuindo

### Diretrizes de codificação/contribuição
Antes de começar a escrever código, certifique-se de ler o [coding guidelines](docs/CodingGuidelines.MD) deste projeto. Considere estes pontos antes de abrir um PR:

* Siga as diretrizes de codificação, elas existem por um motivo.
* Tente focar suas mudanças em um único assunto, não crie PRs que cubram muitas coisas ao mesmo tempo. Isso ocorre porque é difícil testar e revisar adequadamente esses PRs.
* Se você pretende adicionar recursos não-vanilla, consulte-nos primeiro para não perder tempo.

### No que trabalhar?
Confira [this discussion](https://github.com/gta-reversed/gta-reversed-modern/discussions/402) para se inspirar;)

### Depuração
0) Certifique-se de que a DLL mais recente esteja na pasta `scripts ` da instalação do GTASA - Pule esta etapa se você usou ` contrib/install.py` (pois ele usa links simbólicos (para a versão de depuração)!) 1) Inicie o jogo 2) Anexe usando o [ReAttach plugin](https://marketplace.visualstudio.com/items?itemName=ErlandR.ReAttach) para facilitar sua vida

# Créditos
- Todos os contribuidores do projeto [plugin-sdk](https://github.com/DK22Pac/plugin-sdk).
- Todos os contribuidores do [original project](https://github.com/codenulls/gta-reversed).
- Centenas de pessoas incríveis em [gtaforums.com](https://gtaforums.com/topic/194199-documenting-gta-sa-memory-addresses).
- [re3 team](https://github.com/GTAmodding/re3).
- E todos que contribuíram para a reversão do GTA:SA.

# História das Estrelas
<a href="https://star-history.dera.page/#gta-reversed/gta-reversed&type=date&legend=top-left"> <picture> <source media="(prefers-color-scheme: dark)" srcset="https://star-history.dera.page/svg?repos=gta-reversed/gta-reversed&type=date&theme=dark&legend=top-left" /> <source media="(prefers-color-scheme: light)" srcset="https://star-history.dera.page/svg?repos=gta-reversed/gta-reversed&type=date&legend=top-left" /> <img alt="Star History Chart" src="https://star-history.dera.page/svg?repos=gta-reversed/gta-reversed&type=date&legend=top-left" /> </picture> </a>
