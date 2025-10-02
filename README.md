# Paradise Mods - E-commerce de Mods para Jogos de Simulação

![Paradise Mods](https://img.shields.io/badge/Paradise-Mods-green?style=for-the-badge)
![React](https://img.shields.io/badge/React-18-blue?style=for-the-badge&logo=react)
![Vite](https://img.shields.io/badge/Vite-6.3-purple?style=for-the-badge&logo=vite)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3-cyan?style=for-the-badge&logo=tailwindcss)

## 🎮 Sobre o Projeto

Paradise Mods é um site de e-commerce completo desenvolvido especificamente para venda de mods para jogos de simulação, com foco em Euro Truck Simulator 2 e American Truck Simulator. O projeto oferece uma experiência completa tanto para vendedores quanto para compradores de mods.

## ✨ Funcionalidades Principais

### 🛒 **E-commerce Completo**
- Catálogo de produtos com filtros por categoria
- Carrinho de compras interativo
- Sistema de pagamento PIX integrado
- Área do cliente com histórico de compras
- Chat de suporte com integração WhatsApp

### 🔧 **Painel Administrativo**
- Dashboard com estatísticas de vendas
- Sistema completo de upload de mods (imagens + arquivos)
- Gerenciamento de produtos, pedidos e usuários
- Formulário para adicionar novos mods
- Controle de preços e promoções

### 🎨 **Design e UX**
- Interface moderna com tema brasileiro (verde e amarelo)
- Design totalmente responsivo
- Animações e transições suaves
- Componentes interativos com hover effects

## 🚀 Tecnologias Utilizadas

- **Frontend**: React 18 + Vite
- **Estilização**: Tailwind CSS
- **Ícones**: Lucide React
- **Componentes**: shadcn/ui
- **Backend**: Flask (estrutura preparada)
- **Banco de Dados**: SQLite (desenvolvimento)

## 📦 Instalação e Execução

### Pré-requisitos
- Node.js 18+
- pnpm (recomendado) ou npm

### Passos para executar

1. **Clone o repositório**
```bash
git clone https://github.com/seu-usuario/paradise-mods.git
cd paradise-mods
```

2. **Instale as dependências**
```bash
pnpm install
# ou
npm install
```

3. **Execute o projeto**
```bash
pnpm run dev
# ou
npm run dev
```

4. **Acesse o site**
```
http://localhost:5173
```

## 🎯 Como Usar

### Para Administradores

1. **Acesse o painel administrativo**
   - Pressione `Ctrl + Shift + A` em qualquer página

2. **Adicione novos mods**
   - Vá para "Produtos" → "Novo Produto"
   - Preencha as informações do mod
   - Faça upload da imagem e arquivo
   - Defina preços e categorias
   - Publique no site

3. **Gerencie vendas**
   - Visualize estatísticas no Dashboard
   - Controle pedidos e pagamentos
   - Gerencie usuários cadastrados

### Para Clientes

1. **Navegue pelo catálogo**
   - Use os filtros por categoria
   - Visualize detalhes dos mods

2. **Faça compras**
   - Adicione mods ao carrinho
   - Finalize com pagamento PIX
   - Acesse downloads na área do cliente

## 📁 Estrutura do Projeto

```
paradise-mods/
├── src/
│   ├── components/
│   │   ├── Header.jsx          # Cabeçalho com navegação
│   │   ├── ProductGrid.jsx     # Catálogo de produtos
│   │   ├── ShoppingCart.jsx    # Carrinho de compras
│   │   ├── PixPayment.jsx      # Sistema de pagamento
│   │   ├── AdminPanel.jsx      # Painel administrativo
│   │   ├── AddProductModal.jsx # Formulário de novos mods
│   │   └── ...
│   ├── assets/                 # Imagens e recursos
│   ├── App.jsx                 # Componente principal
│   └── main.jsx               # Ponto de entrada
├── public/                     # Arquivos estáticos
└── README.md                  # Este arquivo
```

## 🎨 Screenshots

### Página Principal
![Homepage](screenshot-home.png)

### Painel Administrativo
![Admin Panel](screenshot-admin.png)

### Sistema de Pagamento PIX
![PIX Payment](screenshot-pix.png)

## 🔧 Configuração Avançada

### Variáveis de Ambiente
Crie um arquivo `.env` na raiz do projeto:

```env
VITE_API_URL=http://localhost:5000
VITE_PAYMENT_GATEWAY=your_payment_gateway_key
```

### Deploy
O projeto está configurado para deploy em:
- Vercel
- Netlify
- GitHub Pages

## 🤝 Contribuindo

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📝 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 👥 Autores

- **Desenvolvedor Principal** - *Trabalho inicial* - [Seu GitHub](https://github.com/seu-usuario)

## 🙏 Agradecimentos

- Comunidade de jogadores de simulação
- Desenvolvedores de mods
- Contribuidores do projeto

---

**Desenvolvido com ❤️ para a comunidade de jogos de simulação**
