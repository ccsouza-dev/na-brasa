# Espetinhos da Jaque — Na Brasa

Sistema web de gestão do bar Espetinhos da Jaque: controle de mesas e comandas, lançamento de pedidos pelo computador ou pelo celular do salão, estoque, financeiro (receitas e despesas) e caderneta de fiado.

Projeto desenvolvido como trabalho da disciplina PIT II. O manual de uso completo está em [docs/manual-do-usuario.md](docs/manual-do-usuario.md).

## Funcionalidades

### Mesas e comandas

- Painel **Gestão** com 20 mesas, cada uma marcada como livre ou ocupada, e o valor total em aberto no salão.
- Abertura de mesa com nome do cliente opcional e lançamento de itens por categoria (Bebidas, Espetinhos, Outros) ou por busca.
- Edição da comanda: alteração do nome do cliente, remoção de itens e exclusão da comanda com devolução dos itens ao estoque.
- Fechamento da conta em dinheiro (com cálculo do troco e das notas e moedas), débito, crédito, Pix ou caderneta (fiado, com data prevista de pagamento).

### Celular do salão

- Tela **Mobile** acessada pelo celular na mesma rede Wi-Fi, com QR Code do endereço gerado no computador.
- Várias comandas na mesma mesa, ajuste de quantidade dos itens e fechamento de conta com as mesmas formas de pagamento do caixa.
- Leitura do QR Code de uma NFC-e pela câmera; a nota fica pendente até o caixa conferir e importar no computador.

### Estoque

- Produtos separados em Bebidas, Espetinhos e Outros, com código EAN, custo, preço de venda, quantidade e estoque mínimo.
- Cadastro com busca do nome do produto pelo código de barras (Open Food Facts).
- Entrada de estoque, correção da quantidade contada e aviso quando um produto atinge o estoque mínimo.

### Financeiro e caixa

- Visão geral por período (diário a anual): receita total, valores a receber do fiado, despesas, lucro líquido e margem.
- Gráficos (Chart.js) de resumo do dia, fluxo de caixa, formas de pagamento, despesas por pagador e vendas por categoria, além das últimas movimentações.
- Receitas e despesas avulsas, com histórico para edição e exclusão. O fechamento de mesa já gera a receita automaticamente.
- Lançamento de despesa a partir da chave ou do QR Code da NFC-e, com consulta do fornecedor pelo CNPJ (BrasilAPI) e entrada opcional dos itens no estoque.

### Caderneta (fiado)

- Lista por cliente das comandas fechadas como fiado, com última compra, previsão de pagamento, total e itens.
- Destaque para contas atrasadas e com vencimento no dia.
- Quitação de todos os pedidos de um cliente, com opção de lançar a entrada no caixa do dia.

## Tecnologias

| Camada | Tecnologia |
| --- | --- |
| Back-end | PHP 8.2+ e Laravel 12 (padrão MVC) |
| Banco de dados | MySQL (banco `na_brasa_db`) |
| Front-end | Blade, HTML, CSS e JavaScript, com Bootstrap 5, Font Awesome, Chart.js, SweetAlert2, Axios, html5-qrcode, QRCode.js, Tailwind CSS e Alpine.js (tela Mobile) carregados por CDN |
| Build de assets | Vite 7 com laravel-vite-plugin e Tailwind CSS 4 |
| Outras bibliotecas | PHPWord (geração do cardápio) |
| Testes | PHPUnit 11 |

## Como executar localmente

### Pré-requisitos

- PHP 8.2 ou mais novo, com as extensões `pdo_mysql`, `mbstring`, `xml` e `dom` (o XAMPP já traz todas)
- Composer
- MySQL (no XAMPP, ligue o Apache e o MySQL)
- Node.js e npm, apenas se quiser compilar os assets com o Vite

### Instalação

```bash
git clone https://github.com/ccsouza-dev/na-brasa.git
cd na-brasa
composer install
cp .env.example .env          # no Windows: copy .env.example .env
php artisan key:generate
php artisan na-brasa:install
```

O arquivo `.env` já aponta para o MySQL local: banco `na_brasa_db`, usuário `root` e senha vazia (padrão do XAMPP). Se o seu MySQL tiver senha, preencha `DB_PASSWORD` antes de rodar `na-brasa:install`.

O comando `na-brasa:install` cria o banco `na_brasa_db` (se ainda não existir), executa as migrations e cadastra o cardápio inicial com 40 produtos, cada um com 30 unidades em estoque. Essa mesma criação também acontece automaticamente na primeira visita ao sistema, desde que o MySQL esteja ligado.

Depois do `git clone`, os demais passos também podem ser executados de uma vez com `composer setup`.

### Executando

Com o servidor embutido do Laravel:

```bash
php artisan serve
```

O sistema fica disponível em `http://127.0.0.1:8000`.

No XAMPP, com a pasta do projeto em `C:\xampp\htdocs\na-brasa`, o endereço é `http://localhost/na-brasa/public`.

As telas usam os arquivos de `public/assets` e bibliotecas via CDN, então não é necessário compilar nada para usar o sistema. O Vite está configurado e pode ser usado com:

```bash
npm install
npm run dev     # ou: npm run build
```

### Testes

```bash
php artisan test
```

Os testes usam SQLite em memória (configurado no `phpunit.xml`), então não precisam do MySQL.

## Documentação

- [Manual de uso](docs/manual-do-usuario.md): instalação e operação de cada tela.
- [Dicionário de dados](docs/dicionario-de-dados.md): tabelas do banco `na_brasa_db`, com tipos, chaves e significado de cada coluna.
- [Vídeo 1 — demonstração](docs/video-1-demonstracao.mp4): o sistema em funcionamento e a navegação pelo código.
- [Vídeo 2 — correções](docs/video-2-correcoes.mp4): as correções apontadas nos testes.

## Estrutura do projeto

```
app/
  Console/Commands/   comandos Artisan: na-brasa:install, menu:generate, app:make-production-ready
  Http/Controllers/   HomeController (telas) e ApiController (ações via /api.php?action=...)
  Models/             Order, OrderItem, Product, Transaction, Expense, Revenue, PendingNote etc.
  Support/            Installer: criação automática do banco, das tabelas e do cardápio
database/
  migrations/         estrutura das tabelas
  seeders/            CatalogSeeder, com o cardápio inicial
docs/                 manual, dicionário de dados e vídeos da entrega
public/
  assets/             CSS e JavaScript das telas
resources/views/      telas Blade: Gestão, Estoque, Financeiro, Caderneta e Mobile
routes/web.php        rotas das telas e da API
scripts/dev/          scripts avulsos de depuração e migração de dados usados durante o desenvolvimento
tests/                testes automatizados (PHPUnit)
```

## Autor

Desenvolvido por Christiano Collaço de Souza — [github.com/ccsouza-dev](https://github.com/ccsouza-dev)
