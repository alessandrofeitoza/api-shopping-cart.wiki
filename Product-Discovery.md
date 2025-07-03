# API Shopping Cart
API RESTful para gerenciamento de um carrinho de compras

---

### Algumas definições
- Cada usuário gerenciará apenas o seu próprio Carrinho de Compras

### Entidades/Modelos
- **ProductCategory:** A categoria do produto que será adicionado ao carrinho, por exemplo, "Eletrônicos" ou "Livros";
- **Product:** O produto em si, ou seja, um livro "Aprenda Domain-Driven Design" ou o Eletrônico "Teclado sem fio";
- **User:** O usuário, que é o cliente em potencial, que irá adicionar e gerenciar os produtos do seu próprio carrinho;
- **Order:** É o pedido, ou seja, o carrinho que se transformou em uma compra concretizada; 

### Perguntas Frequentes
<details>
<summary>Se o usuário ainda não tiver conta?</summary>
Casos assim são tratados no frontend, guardando em localStorage ou algo assim, e quando for confirmar a compra, solicita criação do usuário e começa então a usar a API.
</details>



