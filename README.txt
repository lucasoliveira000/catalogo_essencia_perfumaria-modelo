ESSÊNCIA PERFUMARIA — CATÁLOGO DIGITAL

COMO VISUALIZAR
1. Extraia o arquivo ZIP.
2. Abra a pasta no Visual Studio Code.
3. Abra index.html no navegador ou use a extensão Live Server.

ESTRUTURA
- index.html: página inicial com as categorias.
- perfumes.html
- hidratantes.html
- body-splash.html
- desodorantes.html
- sabonetes.html
- cuidados-corpo.html
- maquiagem.html
- css/style.css: visual e responsividade.
- js/config.js: dados principais da loja.
- js/catalogo.js: produtos das páginas de categoria.

PERSONALIZAR A LOJA
Abra js/config.js e altere:
- nome: nome da perfumaria.
- whatsapp: número com código do país + DDD + número, somente dígitos.
  Exemplo: 5585999999999.
- instagram: endereço do perfil.
- cidade: cidade/UF.

WHATSAPP
Os botões individuais de cada produto montam uma mensagem com o nome do produto e categoria.
O número está centralizado em js/config.js. Atualize também o link do botão do cabeçalho caso queira que ele tenha o mesmo destino direto.

ADICIONAR FOTOS DEPOIS
Os cartões estão preparados com uma área visual ilustrativa sem fotografias.
Para adicionar fotos reais, será necessário inserir uma tag <img> em cada cartão no arquivo js/catalogo.js ou adaptar o modelo conforme suas imagens.

OBSERVAÇÕES
- Site estático, sem carrinho, pagamento, login ou banco de dados.
- Os botões encaminham para o WhatsApp.
- Google Fonts precisa de internet; o site continua funcional com fontes alternativas.
- Revise nome, número, Instagram, endereço e produtos antes de publicar.
