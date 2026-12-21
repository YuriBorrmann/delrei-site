# Del Rei — Página e releases públicas

Este repositório hospeda apenas a página estática (GitHub Pages) e os artefatos públicos de teste (Releases) do **Del Rei**.
O código-fonte do jogo permanece em repositório privado.

- **Página de testadores:** https://yuriborrmann.github.io/delrei-site/
- **Status:** acesso de testadores · em desenvolvimento.

## Como baixar e jogar (Windows)

1. Baixe o launcher oficial: https://github.com/YuriBorrmann/delrei-site/releases/latest/download/launcher.zip
2. Extraia em uma pasta simples **fora** de `Program Files` e **fora** do `OneDrive` (ex.: `C:\Jogos\DelRei`).
3. Abra **`Jogar-DelRei.bat`**.
   - Na primeira vez ele baixa o jogo completo.
   - Nas próximas vezes ele baixa apenas o que mudou (cache por SHA-256 com hard links).
4. Se uma atualização der problema, execute `Jogar-DelRei.bat -Rollback` para voltar à versão anterior.

Alternativa manual (pacote completo): https://github.com/YuriBorrmann/delrei-site/releases/latest

## Manifesto de atualização

`https://github.com/YuriBorrmann/delrei-site/releases/latest/download/manifest.json`
