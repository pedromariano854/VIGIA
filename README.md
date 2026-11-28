# VIGIA
VIGIA é um painel de gerenciamento de assinaturas que ajuda você a acompanhar seus serviços, organizar gastos e receber lembretes de próximas renovações, evitando cobranças inesperadas.

> **Status: protótipo de frontend em desenvolvimento.** Os dados são de demonstração e ficam salvos apenas no navegador (`localStorage`). Ainda não há backend nem login real.

<!-- Adicione aqui uma captura de tela do dashboard, por exemplo:
![Dashboard do VIGIA](docs/dashboard.png)
-->

## O que já funciona

- **Visão geral:** total mensal, próximas cobranças, gastos por categoria e gastos mensais (estimativa).
- **Assinaturas:** cadastro, edição e exclusão por meio de um modal com validação, listadas em tabela.
- **Perfil:** nome e e-mail, refletidos na barra lateral e na saudação do dashboard.
- **Persistência local:** os dados continuam depois de recarregar a página.
- **Layout responsivo:** barra lateral flutuante no desktop e adaptação para telas menores.

## Tecnologias

- React 19
- React Router 7
- Vite
- ESLint
- CSS puro, com variáveis de design (sem biblioteca de UI)

## Como rodar

Requisitos: Node.js 20 ou superior.

```bash
git clone https://github.com/SEU-USUARIO/vigia.git
cd vigia
npm install
npm run dev
```

O site abre em `http://localhost:5173`. Como a tela de login ainda é só visual, acesse o painel direto em `http://localhost:5173/app/visao-geral`.

Outros comandos:

```bash
npm run build     # gera a versão de produção em dist/
npm run preview   # serve a versão de produção localmente
npm run lint      # verifica o código com ESLint
```

Para voltar aos dados de demonstração originais, limpe o `localStorage` do site nas ferramentas do navegador.

## Estrutura

```
src/
  components/   layout (barra lateral) e elementos de interface reutilizáveis
  constants/    rotas, categorias e status
  contexts/     estado compartilhado (perfil)
  data/         dados de demonstração
  hooks/        useLocalStorage, usePerfil, useSubscriptions
  pages/        Dashboard, Assinaturas, Perfil, Login
  utils/        formatação de moeda e datas, cálculos de assinaturas
```

## Limitações conhecidas

- A tela de login ainda não autentica ninguém: criar conta e entrar não têm efeito.
- As rotas do painel não são protegidas.
- O gráfico de gastos mensais usa uma estimativa, não histórico real.
- As páginas Calendário e Configurações ainda estão em construção.

## Próximos passos

- Backend com FastAPI e PostgreSQL, com login e senha protegida por hash.
- Lembretes de renovação por e-mail e notificações push.
- Versão instalável como PWA.
- Planos Free e Premium.
- Redesenho do dashboard: tabela de assinaturas, próximas cobranças com selos de urgência e gráficos de rosca e de área.

## Licença

Defina a licença do projeto antes de publicar (por exemplo, MIT).
