# 🎯 FunilTrack Pro - Automação de Vendas Inteligente

Uma solução moderna e intuitiva para acompanhar oportunidades de vendas através de um sistema Kanban visual, desenvolvida com Next.js, TypeScript e shadcn/ui.

## ✨ Características

- 📊 **Sistema Kanban Visual**: 4 estágios de vendas (Lead → Contato Feito → Proposta Enviada → Fechamento)
- 💰 **Métricas em Tempo Real**: Valor total em aberto, taxa de conversão, tempo médio por etapa
- 🎯 **Drag & Drop**: Mova oportunidades entre estágios facilmente
- 💾 **Persistência Local**: Dados salvos automaticamente no localStorage
- 📱 **Responsivo**: Interface otimizada para desktop e mobile
- ⚡ **Performance**: Carregamento rápido e interações fluidas

## 🚀 Tecnologias

- **Next.js 15** com App Router
- **TypeScript** para tipagem segura
- **TailwindCSS** para estilização
- **shadcn/ui** para componentes de interface
- **@hello-pangea/dnd** para drag and drop
- **Lucide React** para ícones

## 🎯 Funcionalidades

### 📋 Gestão de Oportunidades
- ➕ Adicionar novas oportunidades com modal intuitivo
- 🔄 Arrastar e soltar entre estágios
- 🗑️ Remover oportunidades concluídas
- 💰 Visualizar valor e data de cada oportunidade

### 📊 Dashboard de Métricas
- 💵 **Valor Total em Aberto**: Soma de todas as oportunidades ativas
- 📈 **Taxa de Conversão**: Percentual de oportunidades fechadas
- ⏱️ **Tempo Médio**: Tempo médio por oportunidade
- 🎯 **Total de Oportunidades**: Visão geral do pipeline

### 🎨 Interface
- 🌈 Design moderno com cores diferenciadas por estágio
- 🔍 Informações claras em cada card
- 📱 Layout responsivo para todos os dispositivos
- ⚡ Animações suaves e feedback visual

## 🏃‍♂️ Como Executar

### Pré-requisitos
- Node.js 18+ 
- npm ou yarn

### Instalação
```bash
# Clone o repositório
git clone <url-do-repositorio>

# Entre no diretório
cd funiltrack-pro

# Instale as dependências
npm install

# Execute o projeto
npm run dev
```

O projeto estará disponível em `http://localhost:3000`

## 📦 Estrutura do Projeto

```
src/
├── app/                 # Next.js App Router
├── components/          # Componentes React
│   ├── ui/             # Componentes shadcn/ui
│   ├── KanbanBoard.tsx # Componente principal
│   ├── KanbanColumn.tsx # Coluna do Kanban
│   ├── OpportunityCard.tsx # Card de oportunidade
│   ├── MetricsPanel.tsx # Painel de métricas
│   └── AddOpportunityModal.tsx # Modal de nova oportunidade
├── hooks/              # Hooks customizados
│   ├── useLocalStorage.ts # Gerenciamento do localStorage
│   └── useOpportunities.ts # Lógica de oportunidades
├── types/              # Definições TypeScript
└── lib/                # Utilitários
```

## 🎨 Capturas de Tela

### Dashboard Principal
- Visão completa do funil de vendas
- Métricas em tempo real no topo
- 4 colunas organizadas por estágio

### Cards de Oportunidade
- Nome do cliente
- Valor da oportunidade em R$
- Data da última movimentação
- Botão de exclusão

### Modal de Nova Oportunidade
- Formulário simples e direto
- Validação de campos
- Seleção de estágio inicial

## 🔮 Próximas Funcionalidades

- 📈 Gráficos de desempenho
- 📅 Filtros por data
- 🔍 Busca de oportunidades
- 📧 Integração com email
- 🔄 Sincronização em nuvem
- 👥 Suporte multi-usuário

## 🤝 Contribuição

Contribuições são bem-vindas! Sinta-se à vontade para:

1. Fazer fork do projeto
2. Criar uma branch para sua feature
3. Commit suas mudanças
4. Push para a branch
5. Abrir um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo LICENSE para mais detalhes.

---

Desenvolvido com ❤️ para facilitar a vida de vendedores e empreendedores.