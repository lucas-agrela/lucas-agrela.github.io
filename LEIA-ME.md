# Portfólio — como editar e publicar (grátis, no GitHub Pages)

## O que tem aqui
- `index.html`: o site inteiro. Seus dados e a lista de matérias ficam no bloco **EDITE AQUI**, no começo do arquivo.
- `pdfs/`: pasta para os PDFs das matérias. No `index.html`, coloque só o nome do arquivo (ex.: `pdf: "reportagem-ia.pdf"`).
- `foto.jpg` (opcional): se quiser uma foto, coloque o arquivo na mesma pasta do `index.html` e preencha `foto: "foto.jpg"`.

## Publicar pela primeira vez (uns 10 minutos)
1. Crie uma conta em https://github.com (é grátis).
2. Clique em **New repository**. No nome, use exatamente `SEUUSUARIO.github.io` (troque SEUUSUARIO pelo seu nome de usuário no GitHub). Deixe como **Public** e crie.
3. No repositório, clique em **Add file → Upload files** e arraste o `index.html` e a pasta `pdfs` (com os PDFs dentro). Clique em **Commit changes**.
4. Vá em **Settings → Pages**. Em "Branch", escolha `main` e a pasta `/ (root)`, e salve.
5. Em um ou dois minutos o site fica no ar em `https://SEUUSUARIO.github.io`.

## Adicionar uma matéria nova depois
1. No GitHub, abra o `index.html` e clique no ícone de lápis (editar).
2. Copie um bloco de matéria `{ ... },`, cole logo abaixo de `const MATERIAS = [` e troque os dados.
3. Se tiver PDF, suba o arquivo na pasta `pdfs` (**Add file → Upload files**, dentro da pasta).
4. Clique em **Commit changes**. O site se atualiza sozinho em um ou dois minutos.

## Cuidados
- A data precisa estar no formato `AAAA-MM-DD`.
- O `tema` de cada matéria precisa ser igual a um dos nomes em `TEMAS`. Você pode criar temas novos nessa lista.
- Vírgulas e aspas importam: cada matéria fica entre `{ }` e termina com vírgula.
- O GitHub aceita arquivos de até 100 MB cada. PDFs de matéria costumam ser bem menores do que isso.
- Matérias com `destaque: true` aparecem em cartões no topo. O ideal é ter entre 3 e 6.
