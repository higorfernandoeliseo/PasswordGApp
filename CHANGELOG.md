# Changelog


[Unreleased]

## - 2026-11-28?

### Changed
- Modernização da interface de modo melhorar a usabilidade e coesão na identidade visual do aplicativo.
- Limite ajustados para no minimo 20 caracteres no modo aleatório e 5 palavras no modo senha-frase.
- Medidor de força com exibição mais clara e completa sobre a entropia de força da senha gerada. (`Muito Forte (209 bits)`).
- Campo de senha com fonte monoespaçada de forma melhor visualização de senhas longas e senha-frases.
- Acescentado o número da versão do aplicativo no rodapé ao lado dos Direitos autorais..

## - 2026-11-27

### Added
- Adicionado um botão da opção de gerar senhas PIN na interface e finalização da classe gerarPin() no codigo principal.
- Adicionado a opção de usar dicionario de palavras em português para gerar Senhas-frase seguras.

## - 2026-11-26

### Changed
- Alterado a função responsável por gerar as senhas Aleatórias impedindo que nunca falhe a seleção dos caracteres aleatórios.

### Fixed
- Corrigido a configuração no neutralino.config.json que tornava o executável gerado inchado com 22 MB para 1 MB.

## - 2026-11-25

### Added
- Adicionado a opção de evitar caracteres ambíguos no modo Senha Aleatória.

### Fixed
- Corrigido o cálculo correto do algoritmo de entropia de senha Aleatória e Senha-frase exibido na interface.

## - 2026-11-24

### Changed
- Alteração no número da porta usada pelo neutralino.js de 5000 para 0 que possibilita execução sem erros.

### Fixed
- Corrigido o problema que fazia a variável que somava os intervalos dos caracteres aumentar com os valores antigos em vez de recomeçar do zero.

## 1.1.5 - 2026-07-02
- Lançamento da primeira versão estável