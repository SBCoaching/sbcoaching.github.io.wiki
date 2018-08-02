# Loja SBCoaching
Manual para utilização

Este manual tem como objetivo principal servir de guia para configuração e manutenção da atual loja virtual, que está no endereço: https://loja.sbcoaching.com.br.

## Principais atividades

### Criar categoria
Antes de você adicionar produtos ao catálogo, é necessário que você configure uma estrutura de categorias. Todos os produtos devem ser atribuídos à pelo menos uma categoria.

#### Passo 1 - Crie uma Root Category
1. Faça login no painel administrativo através do endereço: https://loja.sbcoaching.com.br/admin
2. Vá para **Catalog -> Categories -> Add Root Category**
![](https://sbcoaching-virginia.s3.amazonaws.com/img/imagens-manual-loja-virtual/add_category122.jpg)

Então, complete os campos obrigatórios em **General Information**
* **Enable Category** - Selecione **Yes** para utilizar esta categoria
* **Category Name** - Insira o nome da categoria
* **Is Active** - Selecione **Yes**
* **Include in Menu** - Selecione **Yes **se você quiser que esta **root category** esteja no menu principal

3. Complete os campos opcionais remanescentes
* **Description **- Preencha com alguma descrição
* **Category Image** - Clique em **upload **para realizar o upload de uma imagem para **Root Category**
* **Category Thumbnail** - Clique em **upload **para realizar o upload de uma miniatura
* Complete com os dados de meta data
  * Page Title
  * Meta keywords
  * Meta Description

4. Clique em **Display Settings**
* Configure o **Display Mode** para uma das seguintes opções
  * Products Only
  * Static Block Only
  * Static Block and Products
* Se necessário, configura o bloco estático de **CMS Block** para aparecer na página da categoria. Um bloco estático pode ser utilizado para mostrar informações adicionais, textos, imagens e até mesmo vídeos encorporados.
* Em **Is Anchor** - Selecione **Yes** se você quiser que esta página de categoria mostre **"Filter by Attribute"** na sessão de navegação por abas.
* Em **Available Product Listing Sort By** - Escolha Available Attributes na lista ou marque em **Use All Available Attributes**
* Em Default Product Listing Sort By - Selecione um dos valores para serem ordenados. Por padrão, todos os atributos disponíveis são listados. Normalmente são inclusos: **Position, Name, Price**

5. Clique em **Save Category** para concluir

#### Passo 2 - Adicionar Subcategoria em Categoria Raiz (Root Category)
1. Clique na Root Category que você criou
2. Clique em **Add Subcategory**
Complete os seguintes campos obrigatórios em **General Information**
* **Enable Category** - Selecione **Yes** para usar esta categoria
* **Category Name** - Insira o nome da categoria
* **Is Active** - Selecione **Yes**
* **Include in Menu** - Selecione **Yes** se você quiser que esta categoria seja mostrada no menu

### Como fazer upload para uma categoria (**Category Image**)
![](https://sbcoaching-virginia.s3.amazonaws.com/img/imagens-manual-loja-virtual/category_image.jpg)

1. Faça login no painel administrativo da loja

2. Vá em **Catalog -> Categories**

3. Selecione a categoria que deseja alterar ou inserir a imagem

4. Vá em **Content -> Category Image -> Upload**
![](https://sbcoaching-virginia.s3.amazonaws.com/img/imagens-manual-loja-virtual/set_category_image.jpg)

5. Clique em **Save**

### Como Trocar o logo e a mensagem de boas vindas

1. Abra o painel de administração e acesse **Content->Design->Configuration->Selecione a loja instalada**
![](https://sbcoaching-virginia.s3.amazonaws.com/img/imagens-manual-loja-virtual/scope.jpg)
2. Clique em **Header**
![](https://sbcoaching-virginia.s3.amazonaws.com/img/imagens-manual-loja-virtual/upload_logo2.jpg)
* Em **Logo Image**: Clique em **Browse** para fazer o upload da imagem
* É possível configurar as dimensões em **Logo Image Width, Logo Image Height**
* Insira um texto em **Logo Image Alt**
* A mensagem de boas vindas é inserida em **Welcome Text** 

* Clique em **Save Configuration** para concluir a edição


### Como adicionar novos produtos

1. Faça login no painel administrativo
2. Vá em **Catalog->Products->Add Product**
3. Certifique-se de preencher Product Name, SKU, Price - Estes são campos obrigatórios nesta aba
![](https://sbcoaching-virginia.s3.amazonaws.com/img/imagens-manual-loja-virtual/add_p12.jpg)
* **Enable Product **- Selecione Yes
* **SKU **- Código de rastreio para utilização do estoque
* **Tax Class** - A classe de taxa que será aplicada ao produto
* **Quantity** - Quantidade em estoque
* **Weight** - Peso do produto
* **Categories** - Categorias relacionadas ao produto
4. Preencha os itens em **Search Engine Optimization (SEO)** do novo produto ao clicar nesta opção você verá:
![](https://sbcoaching-virginia.s3.amazonaws.com/img/imagens-manual-loja-virtual/search_engine2.jpg)
* Se achar necessário, adicione um novo atributo preenchendo a opção **Add Attribute**
5. Salve clicando em **Save**

### Configurar desconto em Produtos

1. Vá em **Products->Catalog**
2. Busque pelo produto e em **Price** clique em **Advanced Pricing**
![](https://sbcoaching-virginia.s3.amazonaws.com/img/imagens-manual-loja-virtual/set_special21.jpg)
* Aparecerá
  * ![](http://sbcoaching-virginia.s3.amazonaws.com/img/imagens-manual-loja-virtual/set_special2.jpg)
    * Em **Special Price:** Configure para o produto
    * Em **Specia Price From:** Escolha a data em que este preço iniciará
    * Em **To:** escolha a data final para este preço com desconto
3. Ao terminar clique em **Done**
4. Para concluir selecione **Save**

### Como configurar Produtos Relacionados (Related Products) e Sugestões de Produtos Agregados (Upselling)

1. Faça login no painel administrativo da loja
2. Vá em **Products->Catalog**
3. Busque pelo produto
4. Clique em **Related Products, Up-Sells, and Cross-Sells**
![](http://sbcoaching-virginia.s3.amazonaws.com/img/imagens-manual-loja-virtual/set_related12.jpg)
* Em **Related Products:** Clique em **Add Related Products** para adicionar produtos
* Em **Up-Sell Products:** Clique em **Add Up-Sell Products** para adicionar produtos
* Em **Cross-Sell Products:** Selecione **Cross-Sell Products** para adcionar produtos

5. Ao selecionar alguma destas opções, uma tela semelhante à esta será, mostrada
![](http://sbcoaching-virginia.s3.amazonaws.com/img/imagens-manual-loja-virtual/set_related22.jpg)

6. Clique em **Add Selected Products** para adicionar os produtos
7. Clique em **Save**

### Editar os blocos estáticos

Os blocos estáticos são os textos que estão marcados em preto na imagem que tem o mapeamento do template da loja

#### Para editar um bloco estático, siga os passos abaixo
1. Localize na imagem o nome do bloco que deseja alterar
2. Acesse o painel administrativo
3. Vá em **Content->Blocks**
4. Na barra de busca, digite o nome do bloco
5. na coluna **Action->** Clique em **Select->Edit**
6. Faça as alterações necessárias
7. Clique em **Save**

## Configurar o Megamenu

O plugin Megamenu dá a habilidade de cirar um grande menu com links em todas as páginas, não apenas com textos, mas também com imagens e vídeos.

### Mostrar o Megamenu
Após a instalação do tema, O Megamenu não estará ativo. para realizar isso por favor siga os passos abaixo.

1. Loge no Magento admin
2. Acesse **PlazaThemes->Megamenu->Manage Megamenu**
3. Habilite e configure o Megamenu
* **Enable Module:** Selecione **Yes** para habilitar
* **Show home Page:** mostra ou não na Homepage
* **New:** Se achar necessário insira um texto
* **Hot:** Configure um texto
* **Show Level:** Configure o limite de links que o usuário poderá ver no menu de navegação
* **Number Columns:** Número de colunas das subcategorias
* **Items Show:** Configure o número de itens que serão mostrados no Megamenu
[admin_menu2.jpg]

Na aba **MAIN** a configuração é realizada da seguinte maneira

[admin_menu3.jpg]

* **Category, Custommer Link, CMS Page:** Você pode mostrar as categorias, links e páginas cms no **Megamenu**

  * Para mostrar categorias, links e páginas cms siga os passos abaixo

    * Login no Magento Admin
    * **PlazaThemes->Megamenu->Menage Megamenu->Main**
    * Em **Category, Custommer Link, CMS Page:** selecione a categoria, link e a página cms  que você gostaria de mostrar
    * Clique em **Add->Save block**

  * Também é possível mudar a posição das categorias utilizando as setas para cima e para baixo.

    * Para remover algura categira, link ou página cms, apenas **Selecione a categoria** -> clique em **Remove **e **Save Block**
    * **Show link on category:** Se você quer que a categira não mostre o link, desmarque a categoria em Show link on category
  * **Effects: **Selecione o tipo de efeito
  * Clique em **Save Block** para registrar suas alterações

### Como Editar Links no Megamenu
[ex_menu_links1.jpg]

Faça login no Magento admin
Vá para **Content->Elements->Blocks->Menu Links** (has **ID: pt_menu_links**)
**Em Action:** Selecione **Edit**=> Configure de acordo com o que quiser
Clique em Save Block


