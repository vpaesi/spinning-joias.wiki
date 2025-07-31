# 📦 Wiki - Spinning Joias

## 📁 Estrutura da Aplicação

```
spinning-joias/
├── components/
│   ├── carrinho/            # Componentes relacionados ao carrinho de compras
│   ├── home/                # Componentes da página inicial
│   └── produto/             # Componentes da página de produto
├── context/                 # Contextos globais (ex: CarrinhoContext)
├── hooks/                   # Hooks personalizados
├── utils/                   # Funções utilitárias (formatação, cálculo, etc.)
├── routes/                  # Definição das rotas principais
├── pages/                   # Páginas principais da aplicação (home, produto, carrinho)
└── __tests__/               # Testes unitários e de integração
```

---

## 🧪 Testes

### ✔️ Cobertura Atual
<img width="1911" height="377" alt="image" src="https://github.com/user-attachments/assets/7c9f59bd-f88e-401a-9fec-f131c9cad285" />

---

### 📌 Executando os Testes

```bash
# Rodar todos os testes
npm test

# Rodar testes com coverage
npm test -- --coverage

# Rodar um teste específico
npm test -- --testNamePattern="NomeDoTeste"

# Rodar um arquivo de teste específico
npm test -- src/__tests__/Arquivo.test.tsx
```

---

### 🧰 Ferramentas Utilizadas

- **Jest**: Framework de testes
- **Testing Library (React)**: Testes baseados no comportamento do usuário
- **ts-jest**: Suporte a TypeScript no Jest
- **babel-jest**: Transformação de código com Babel
- **JSDOM**: Ambiente de simulação do DOM

---

### 🧪 Testes Específicos

- `BtnLimparCarrinho`: Testa o botão de limpeza do carrinho com simulação do `confirm`.
- `CardProdutoCarrinhoMobile`: Garante que o componente renderiza corretamente no mobile.
- `InfoEntregaCarrinho`: Verifica a exibição correta de frete, prazo e preço.
- `AppRoutes`: Testa rotas principais como home, produto, carrinho, sobre, FAQ.
- `CarrinhoContext`: Testes de lógica e atualização de estado global.
- `useProdutos`: Simulação e mock de dados de produtos.
- `utils/`: Testes de funções como formatadores de preço, tempo e textos.

---

### 📈 Visualizando o Coverage

Após rodar `npm test -- --coverage`, abra o relatório no navegador:

```bash
# Caminho típico:
./coverage/lcov-report/index.html
```