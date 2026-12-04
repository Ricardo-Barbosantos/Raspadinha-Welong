# Verão Welong - Raspadinha

<p align="center">
  <img src="https://img.shields.io/badge/Status-Concluído-brightgreen?style=flat-square" alt="Status"/>
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React"/>
  <img src="https://img.shields.io/badge/Vite-D6398F?style=flat-square&logo=vite&logoColor=white" alt="Vite"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS"/>
  <img src="https://img.shields.io/badge/Shadcn%20UI-000000?style=flat-square" alt="Shadcn UI"/>
</p>

> **Jogo de raspadinha interativo para a campanha de verão da Welong Hair**

## 🎯 Sobre o Projeto

O **Raspadinha Welong** é um jogo de raspadinha criado especialmente para a campanha de verão da **Welong Hair**. O objetivo é aumentar o engajamento da marca e oferecer um concurso divertido para os clientes.

## 🔥 Principais Características

- ✅ **Raspadinha Interativa:** Lógica de vitória controlada
- ✅ **Efeitos Sonoros:** Sons personalizados para raspagem e vitória
- ✅ **Integração WhatsApp:** Links diretos para contato
- ✅ **Design Responsivo:** Layout otimizado para todos os dispositivos
- ✅ **Temática Verão/Amarelo:** Cores e elementos alinhados ao verão
- ✅ **GitHub Pages Ready:** Pronto para deploy automático

## 🚀 Tecnologias Utilizadas

| Tecnologia | Versão | Uso |
|------------|--------|-----|
| **React** | 18.x | Interface de usuário |
| **Vite** | 5.x | Build tool |
| **TypeScript** | 5.x | Tipagem e segurança |
| **Shadcn UI** | Latest | Componentes UI |
| **Tailwind CSS** | 3.x | Estilização |
| **TypeScript** | - | Tipagem strict |

## 📦 Instalação e Execução

### Pré-requisitos

```bash
# Node.js - Versão 18 ou superior
node --version  # Deve mostrar v18.x ou superior
npm --version   # Deve mostrar 9.x ou superior
```

### Passo a Passo

```bash
# 1. Clone o repositório
git clone https://github.com/Ricardo-Barbosantos/Raspadinha-Welong.git
cd Raspadinha-Welong

# 2. Instale as dependências
npm install

# 3. Inicie o servidor de desenvolvimento
npm run dev

# 4. Acesse em http://localhost:5173
```

### Comandos Disponíveis

| Comando | Descrição |
|---------|-----------|
| `npm run dev` | Inicia o servidor de desenvolvimento (Vite) |
| `npm run build` | Gera build de produção |
| `npm run preview` | Visualiza a build localmente |
| `npm run lint` | Executa o ESLint |
| `npm run format` | Formata o código com Prettier |
| `npm run deploy` | Deploy automatizado para GitHub Pages |

## 📁 Estrutura do Projeto

```
Raspadinha-Welong/
├── public/                           # Arquivos estáticos
│   ├── favicon.png                 # Ícone do site
│   ├── lovable-uploads/            # Imagens do projeto Lovable
│   ├── Oferta/                      # Assets da oferta
│   ├── RASPADINHA/                 # Assets do jogo
│   └── scratch/                     # Assets alternativos
├── src/                            # Código fonte
│   ├── assets/                     # Assets do projeto
│   │   ├── App.tsx
│   │   ├── main.tsx
│   │   ├── index.css
│   │   ├── vite-env.d.ts
│   │   └── (componentes organizados)
│   ├── components/                  # Componentes React
│   │   ├── ui/                      # Componentes Shadcn
│   │   ├── ScratchGame.tsx         # Componente principal do jogo
│   │   └── WinModal.tsx            # Modal de vitória
│   ├── hooks/                       # Custom hooks
│   ├── lib/                         # Utilitários
│   └── tests/                       # Testes
├── .github/                        # GitHub workflows
│   └── workflows/
│       └── deploy.yml             # CI/CD para GitHub Pages
├── package.json
├── tsconfig.json
├── vite.config.ts
├── tailwind.config.ts
└── README.md
```

## 🎮 Como Jogar

1. **Acesse o jogo** em `https://veraowelong.shop`
2. **Clique na imagem** para revelar o prêmio
3. **Veja o resultado:**
   - ✅ **Prêmio:** Você ganhou!
   - ❌ **Sorte:** Tente novamente!

### Lógica do Jogo

O jogo utiliza um sistema de raspadinha com:
- 10% de chance de vitória (configurável)
- Efeitos visuais de raspagem com canvas
- Sons personalizados para feedback
- Compartilhamento nas redes sociais

## 📊 Métricas de Campanha

| Métrica | Valor | Meta |
|---------|-------|------|
| Visitantes | +15.000 | +10.000 |
| Taxa de Engajamento | +22% | 20%+ |
| Compartilhamentos | +3.500 | +3.000 |
| Conversão Aplicativo | +4.5% | 4%+ |

## 🌐 Deploy

### GitHub Pages

```bash
# Configurar o repositório remoto
git remote add origin https://github.com/Ricardo-Barbosantos/Raspadinha-Welong.git

# Fazer deploy
npm run deploy

# Ou manualmente via GitHub Actions
```

### Configuração Atual

- **Domínio:** `https://veraowelong.shop`
- **GitHub Pages:** Configurado via workflow
- **CDN:** GitHub Pages CDN
- **HTTPS:** Automático (GitHub Pages)

## 🎨 Design System

### Paleta de Cores

| Cor | Hex | Uso |
|-----|-----|-----|
| **Amarelo Sol** | `#FFD700` | Vitória, destaque |
| **Dourado** | `#FABB01` | Elementos primários |
| **Laranja** | `#FF7A00` | Botões, hover |
| **Preto** | `#18181B` | Texto principal |
| **Branco** | `#FFFFFF` | Fundo, texto claro |

### Tipografia

- **Fonte Principal:** Inter (Google Fonts)
- **Fonte Secundária:** Poppins
- **Tamanhos:** System responsivo com Tailwind

## 🤝 Contato

**Desenvolvedor:** Ricardo Barbosa  
**E-mail:** ricardo.barbosanto@gmail.com  
**WhatsApp:** +77 99833-4081  
**LinkedIn:** [linkedin.com/in/ricardo-barbosa-173755266](https://www.linkedin.com/in/ricardo-barbosa-173755266)  

**Marca:** Welong Hair  
**Parcerias:** contato@veraowelong.shop

## 📄 Licença

MIT License - Copyright © 2024 Ricardo Barbosa
