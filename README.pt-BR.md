# KIX 3D — E-commerce Headless de Tênis com Visualizador & Customizador 3D Interativo

🌐 [🇺🇸 English](./README.md) | **🇧🇷 Português (Brasil)**

![Status](https://img.shields.io/badge/Status-Portf%C3%B3lio%20%7C%20MVP%20Completo-2F6B3A?style=for-the-badge)
![Code Visibility](https://img.shields.io/badge/C%C3%B3digo--Fonte-Projeto%20Privado-111111?style=for-the-badge)
![Astro](https://img.shields.io/badge/Astro-5.x%20SSR-E10600?style=for-the-badge)
![React](https://img.shields.io/badge/React-18.3-111111?style=for-the-badge)
![Three.js](https://img.shields.io/badge/Three.js%20%2B%20R3F-WebGL%203D-111111?style=for-the-badge)
![Wix Headless](https://img.shields.io/badge/Wix-Headless%20%2B%20CLI-2563EB?style=for-the-badge)
![PostHog](https://img.shields.io/badge/PostHog-Analytics%20%2B%20SSR%20Proxy-F6A21A?style=for-the-badge)

> **🔒 Aviso sobre o Repositório:** Este é o **repositório público de apresentação (Showcase)** do projeto **KIX 3D**. O código-fonte completo é mantido em **repositório privado**, pois esta arquitetura também serve de fundação comercial para uma futura loja real de calçados sob demanda. Aqui você encontra a demonstração, o desenho completo da arquitetura, a stack e todas as decisões de engenharia tomadas durante a construção.

---

## 🎥 Demonstração em Vídeo

_Assista à navegação completa pela loja: Vitrine → Exploração com Filtros → Página de Produto → Visualizador 3D 360° (incluindo sola) → Customizador 3D por Partes → Swatches Proporcionais & Designs Salvos → Carrinho com `Design code` → Wix Hosted Checkout → Confirmação & Histórico de Pedidos._

https://github.com/user-attachments/assets/58f9fee6-6ece-400c-a850-68cf131c0a5d

---

## 🚀 Sobre o Projeto

O **KIX 3D** é uma plataforma de e-commerce *headless* de tênis personalizáveis (*Print-on-Demand / Custom-Made*) projetada com foco em **performance, experiência visual editorial, 3D interativo em WebGL, segurança server-side e observabilidade ponta a ponta**.

### O que o cliente faz na plataforma
- **Navega e filtra um catálogo real:** 12 modelos exclusivos em 11 categorias aninhadas, com busca, filtro de faixa de preço, seleção de cores e ordenação integrada ao backend.
- **Inspeciona cada tênis em 3D (360° + Sola):** alterna entre fotos de estúdio e um visualizador interativo em **React Three Fiber / Three.js** carregado sob demanda (*lazy*), com fallback automático para fotos se WebGL não estiver disponível.
- **Personaliza cada parte do calçado ao vivo:** altera individualmente **Upper, Sole, Accent e Laces** a partir da cor selecionada, visualiza um **swatch circular proporcional** ao lado das cores padrão e salva seus designs na própria conta.
- **Compra levando o código do design até o pedido:** toda personalização gera automaticamente um `Design code` (`KIX-XXXXXX`) sincronizado no modificador nativo de texto do produto, exibido com o swatch proporcional no `/cart` e gravado no pedido final após o **Wix Hosted Checkout**.
- **Gerencia conta, designs e histórico de pedidos:** login tradicional, Google OAuth, verificação de e-mail, recuperação de senha, designs salvos por usuário e histórico de pedidos autenticado em `/account`.

---

## 🏗️ Arquitetura do Sistema

```mermaid
flowchart TB
    subgraph Client["Navegador do Cliente (Astro Islands + React 18)"]
        UI["Design System Kix\n(Tokens centralizados + Primitivos Astro/React)"]
        PDP["PDP + Visualizador & Customizador 3D\n(R3F Lazy + MeshoptDecoder local)"]
        CartUI["Carrinho (/cart), /thank-you & Conta (/account)"]
    end

    subgraph AstroSSR["Camada SSR (Astro 5 + Wix Hosting Adapter)"]
        Pages["Rotas SSR\n/, /shop, /category/[slug], /products/[slug],\n/cart, /thank-you, /signin, /signup, /account"]
        OrdersAPI["Endpoint Seguro /api/orders\n(Valida sessão Member antes de auth.elevate)"]
        PHProxy["Proxy Reverso PostHog /kx/*\n(Bypass de adblockers + mascara PII)"]
        Middleware["Middleware de Sessão\n(Auto-recuperação de cookie revogado 403)"]
    end

    subgraph WixPlatform["Backend Headless (Wix Stores, CMS, Members & CLI)"]
        Stores["Wix Stores V3 & Categories\n(12 Tênis, Variantes, Modificador Design code)"]
        Media["Wix Media CDN\n(24 Fotos + 12 Modelos GLB otimizados < 5 MB)"]
        CMS["Wix CMS\nProductModels (público) + SavedDesigns (por membro)"]
        Members["Wix Members & OAuth\n(Login, Google, Verificação e Recovery)"]
        Ecom["Wix eCommerce Cart V2,\nHosted Checkout & Orders"]
        EventExt["Evento de Backend Wix CLI\norder-paid-posthog (onOrderPaymentStatusUpdated)"]
    end

    subgraph Analytics["Product Analytics & Observabilidade"]
        PostHog["PostHog Cloud\n(Funil de Produto + Error Tracking 3D + order_paid)"]
    end

    Pages --> Stores
    Pages --> CMS
    PDP --> Media
    PDP --> CMS
    CartUI --> Ecom
    CartUI --> OrdersAPI
    OrdersAPI --> Members
    OrdersAPI --> Ecom
    Client --> PHProxy --> PostHog
    Ecom --> EventExt --> PostHog
```

---

## 🛠️ Stack Tecnológica

| Camada | Tecnologias | Papel na Arquitetura |
|---|---|---|
| **Frontend & SSR** | **Astro 5** (`output: "server"`) + **React 18.3** + **TypeScript 5.8** | HTML renderizado no servidor com ilhas React apenas nos pontos interativos (filtros, 3D, carrinho, conta). |
| **Design System & UI** | **Tailwind CSS v4** (`@tailwindcss/vite`) + **Lucide React** | Tokens únicos em `global.css`, grids em `site.css`, primitivos reutilizáveis e showcase vivo em `/design-system`. |
| **3D / WebGL** | **Three.js 0.175** + **React Three Fiber 8** | Modelos `.glb` com compressão Meshopt, `RoomEnvironment` procedural, `Box3` framing e órbita 360° completa. |
| **E-commerce Headless** | **Wix Headless** (`@wix/stores`, `@wix/ecom`, `@wix/redirects`, `@wix/categories`) | Catálogo V3, variantes, modificador `Design code`, Cart V2, cupons, Hosted Checkout e Orders. |
| **Dados & Mídia** | **Wix Data CMS** (`@wix/data`) + **Wix Media CDN** | `ProductModels` (mapa de malhas + presets de cor) e `SavedDesigns` (isolado por `_owner`), além da CDN de fotos e GLBs. |
| **Identidade** | **Wix Members** (`@wix/members` + `@wix/astro`) | Autenticação por cookie `HttpOnly`, Google OAuth, recuperação de senha e middleware resiliente a sessões revogadas. |
| **Backend Events** | **Wix CLI `EVENT`** (`@wix/astro/builders`) | Webhook server-side em `orders.onOrderPaymentStatusUpdated` enviando receita de pedidos pagos para o PostHog. |
| **Analytics & Qualidade** | **PostHog** + `astro check` + **Auditoria E2E/Visual (1440px & 390px)** | Telemetria de produto sem PII, rastreamento de erros 3D e validação visual desktop/mobile em cada entrega. |

---

## 🧠 Decisões de Arquitetura (ADRs)

### 1. Design System Primeiro (`/design-system`) antes das páginas de negócio
Toda a identidade visual (paleta quente off-white, preto profundo, vermelho primário, tiles pastéis, tipografia `Barlow Condensed` + `Inter`, raios, sombras e estados de botão/input/badge) foi construída e validada em `/design-system` antes da Home. Páginas compõem primitivos e passam apenas classes de layout — eliminando qualquer cor hardcoded ou inconsistência visual.

### 2. Mocks com o Mesmo Contrato (DTO) do Backend Real
A vitrine inicial foi desenvolvida sobre mocks tipados com exatamente a mesma interface TypeScript da camada de dados do Wix Storefront. Quando os dados reais entraram, a integração foi uma troca limpa na fonte de dados, sem reescrever UI.

### 3. 3D Performance-First & Zero Dependência de CDNs Externas
- Os **12 modelos `.glb`** foram otimizados abaixo de **5 MB** (`1.77 MB – 4.53 MB`) mantendo malhas separadas por zona (`upper`, `sole`, `accent`, `laces`) para recoloração em tempo real.
- O visualizador 3D carrega de forma **100% lazy no navegador** (protegido contra SSR — **0 KB de Three.js no bundle do servidor**).
- Em vez de depender de CDNs externas ou wrappers pesados, usa `MeshoptDecoder` local, `RoomEnvironment` procedural, enquadramento manual por `Box3` com o tênis apoiado no piso e iluminação inferior para inspecionar a sola.
- Os subpaths `three/examples/jsm/*` foram pré-empacotados no `vite.optimizeDeps.include` para eliminar erros `504` em imports dinâmicos.
- Se WebGL estiver indisponível ou falhar, o componente registra o erro no PostHog e volta automaticamente para a galeria de fotos.

### 4. Fluxo de Personalização 3D → `Design code` até o Pedido
- Todos os 12 produtos no Wix Stores V3 carregam o modificador `FREE_TEXT` opcional `Design code` (até 20 caracteres), garantido por script idempotente via REST V3.
- Ao customizar qualquer parte em 3D (visitante ou membro logado), um código `KIX-XXXXXX` é gerado e sincronizado imediatamente no produto.
- Membros logados salvam seus designs em `SavedDesigns` com controle de acesso por autor (`SITE_MEMBER` para inserir; `SITE_MEMBER_AUTHOR` para ler/editar/deletar).
- No `/cart`, o código é exibido como badge junto ao **swatch circular proporcional** daquela combinação de cores e segue até o pedido no Wix.

### 5. Segurança Server-Side & Privacidade (Zero PII)
- **`auth.elevate()` estritamente no servidor após validar sessão:** o endpoint `/api/orders` confirma primeiro o membro autenticado (`members.getCurrentMember()`), rejeita visitantes anônimos com `401`, filtra pedidos exclusivamente pelo `memberId`/`contactId` do chamador e envia `Cache-Control: private, no-store`.
- **Resiliência de sessão:** middleware no Astro detecta cookies `wixSession` revogados (`403` / `SESSION_REVOKED`) após reset de senha, limpa o cookie e restaura o fluxo sem quebrar a navegação.
- **Proxy Reverso PostHog (`/kx/*`):** coleta métricas pelo próprio domínio sem enviar e-mails, nomes, endereços ou textos digitados (termos de busca ou cupons).

### 6. Checkout Hospedado + Evento de Backend Idempotente (`order_paid`)
- O checkout roda no **Wix Hosted Checkout** (PCI-compliant) com callbacks configurados para retornar em `/thank-you` (limpando o carrinho automaticamente) e `/cart` em caso de cancelamento.
- A captura de receita (`order_paid`) ocorre **server-to-server** via extensão backend `EVENT` (`orders.onOrderPaymentStatusUpdated`), filtrando apenas transições reais para `PAID`, usando `$insert_id` para idempotência contra retentativas de webhook e `distinct_id` opaco (zero PII).

### 7. Honestidade de Produto
Nenhum dado falso foi inventado para "enfeitar" a interface: removemos estrelas/avaliações fictícias, promessas irreais de frete grátis ou devolução e botões de gateways não integrados (como Shop Pay). O resumo do carrinho informa de forma transparente: *"Shipping: Calculated at checkout"*.

---

## 📋 Jornada de Engenharia (Spec-Driven · 13 Entregas)

O projeto foi construído de forma incremental usando especificações autocontidas (1 plano por funcionalidade, aprovação prévia, commits atômicos, testes automatizados e auditoria visual em **1440px Desktop** e **390px Mobile**):

1. **Design System (`/design-system`)** — Tokens centralizados, primitivos Astro + React e vitrine de estados.
2. **Home Page (Mock DTO)** — Hero carrossel, categorias, novidades e destaques com contrato real.
3. **Auth UI (`/signin` & `/signup`)** — Formulários completos com validação e estados de erro.
4. **Wix Members & `/account`** — Login real, Google OAuth, recuperação de senha e middleware de sessão.
5. **PostHog Reverse Proxy (`/kx/*`)** — Proxy SSR seguro com validação de path e mascaramento de referrer.
6. **Catálogo & Seed Real** — 12 tênis, 11 categorias e 24 fotos carregadas no Wix Stores V3.
7. **Home ao Vivo + Analytics** — Troca de mocks por dados reais e wrapper `track()` tipado.
8. **Explore (`/shop` & `/category/[slug]`)** — Filtros combinados (preço, cor, busca, ordenação).
9. **Página de Produto (`/products/[slug]`)** — Galeria, seletor de variantes, carrinho e recomendações.
10. **Pipeline 3D & CMS `ProductModels`** — Upload de 12 `.glb` otimizados no Wix Media e schema CMS.
11. **Visualizador 3D Interativo** — React Three Fiber *lazy*, sincronização de cores, órbita 360° + sola e fallback.
12. **Customizador 3D & `SavedDesigns`** — Recoloração por zona, swatches proporcionais e persistência por membro.
13. **Carrinho, Checkout, Pedidos & Evento Paid** — `/cart`, Wix Checkout → `/thank-you`, `/api/orders`, histórico em `/account` e evento backend `order-paid-posthog`.

---

## 📬 Contato

Desenvolvido por **Daniel** — **[@DanteNero007](https://github.com/DanteNero007)**

> Interessado em conversar sobre arquitetura Headless, WebGL/3D na web ou engenharia de software assistida por IA? Fique à vontade para entrar em contato!
