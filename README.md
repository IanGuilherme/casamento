# Site do casamento — Jéssica & [Nome dele] 🌻

Site estático para publicar gratuitamente no GitHub Pages.

## Como personalizar
1. Abra `index.html` e substitua `[Nome dele]` pelo nome do seu futuro marido.
2. Troque os textos da linha do tempo e os espaços "Foto 1", "Foto 2" etc. por imagens. Para isso, crie uma pasta `fotos`, coloque as imagens nela e substitua cada `div.moment-photo` por, por exemplo: `<img class="moment-photo" src="fotos/primeiro-encontro.jpg" alt="Nosso primeiro encontro">`. Para a foto principal, substitua `.photo-placeholder` por uma imagem.
3. Edite `presentes.js` para colocar os presentes e, se quiser, links de lojas.
4. Faça upload de todos os arquivos para um repositório GitHub.

## Publicar no GitHub Pages
- Crie um repositório público no GitHub.
- Envie `index.html`, `presentes.html`, `style.css`, `app.js` e `presentes.js` (e a pasta de fotos).
- Vá em **Settings → Pages**.
- Em **Build and deployment**, escolha **Deploy from a branch**, branch `main` e pasta `/ (root)`.
- Salve. O GitHub mostrará o endereço do site.

## Importante sobre os dados
A área de organização usa `localStorage`: os convidados, tarefas e gastos ficam salvos somente no navegador e aparelho em que foram inseridos. Para vocês dois compartilharem os dados, usem **Exportar dados** em um aparelho e **Importar dados** no outro. Se os dois editarem ao mesmo tempo, combinem quem exporta/importa para não sobrescrever alterações. A lista de presentes, por outro lado, é pública e vem do arquivo `presentes.js`, então todos os convidados veem a mesma lista depois que vocês atualizarem e publicarem o arquivo.

Este primeiro modelo não possui login nem banco de dados online. Não coloquem informações sensíveis; usem apenas nomes e dados necessários para a organização.
