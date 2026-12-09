# No, I'm not a Human — Android (versão adaptada para Realme C71)

Esta cópia contém ajustes no aplicativo Android de compatibilidade:

- Interface do inicializador traduzida para português do Brasil e forçada para pt-BR, mesmo que o idioma do Android esteja configurado de outra forma.
- Botões organizados verticalmente para facilitar o uso em uma tela de celular.
- Resolução de renderização padrão limitada a 960 px no lado maior, em vez de 1280 px. Isso reduz a quantidade de pixels processados pela GPU; a imagem continua sendo ampliada para preencher a tela.
- A opção de resolução máxima continua disponível no inicializador, mas pode causar perda de desempenho.

## Perfil gráfico recomendado

O Realme C71 usa o Unisoc T7250 e a GPU Mali-G57 MP1. O perfil de 960 px é uma configuração inicial conservadora para essa GPU de entrada. O desempenho real depende da versão do aparelho, memória disponível, temperatura e dos arquivos do jogo.

No seletor Vulkan, mantenha **Automático** ou **Driver do sistema**. O Turnip é voltado a GPUs Adreno/Qualcomm e não é a escolha adequada para a Mali-G57. Não importe drivers aleatórios.

## Limitação importante

Esta adaptação traduz o inicializador Android, não os textos internos do jogo. O projeto não inclui os arquivos protegidos do jogo: é necessário importar uma cópia legítima da versão para PC, conforme as instruções do README original.

O ZIP contém o código-fonte modificado. Não foi gerado um APK nesta etapa; a compilação exige a toolchain Android/NDK e os componentes nativos do projeto.
