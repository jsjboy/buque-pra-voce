[LEIA-ME.txt](https://github.com/user-attachments/files/36510258/LEIA-ME.txt)
# Buquê digital — presente 3D

## Como testar no computador
1. Extraia o ZIP.
2. Abra a pasta `buque_digital` no VS Code.
3. Instale a extensão **Live Server** (Ritwick Dey).
4. Clique com o botão direito em `index.html` e escolha **Open with Live Server**.
5. O navegador abrirá o buquê. Arraste para girar e use o scroll para aproximar.

Também pode abrir o `index.html` diretamente em alguns navegadores, mas Live Server é mais confiável por causa dos módulos JavaScript.

## Como publicar grátis no GitHub Pages
1. Crie uma conta em https://github.com, se ainda não tiver.
2. Crie um repositório novo, por exemplo `buque-para-voce`.
3. Deixe o repositório **Public**.
4. Envie o arquivo `index.html` para a raiz do repositório (botão **Add file > Upload files**).
5. Abra **Settings > Pages**.
6. Em **Build and deployment**, selecione **Deploy from a branch**.
7. Em Branch, selecione `main` e `/ (root)`, depois clique **Save**.
8. Aguarde a publicação. O GitHub mostrará um endereço parecido com:
   `https://SEU-USUARIO.github.io/buque-para-voce/`
9. Abra esse endereço no iPhone para testar e envie o link pelo WhatsApp.

## Compatibilidade
- Feito para navegadores modernos com WebGL, incluindo Safari no iPhone.
- Precisa de internet para carregar a biblioteca Three.js do CDN.
- No iPhone, use o Safari atualizado e abra o link com conexão à internet.
- Cada flor do buquê é clicável e abre uma cartinha diferente com texto carinhoso aleatório.
- A cada recarregamento da página, um novo arranjo com flores aleatórias (entre 11 espécies e 22 variações) é montado automaticamente.
- Os botões **Recentrar** e **Girar buquê** permitem controlar a visualização.
- Arraste para girar; pinça com dois dedos ou scroll para zoom.

## Personalização
Edite ou adicione mensagens na lista `AFFECTIONATE_MESSAGES` dentro de `index.html`.
As flores são criadas por código 3D procedural, sem imagens externas.
