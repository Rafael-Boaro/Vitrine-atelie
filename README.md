# Ateliê da Paula - Vitrine Reborn

Vitrine virtual responsiva para um ateliê de bebês reborn, que apresenta o portfólio e leva o visitante a pedir orçamento pelo WhatsApp com uma mensagem pré-formatada.

<p align="center">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Vite-B73BFE?style=for-the-badge&logo=vite&logoColor=FFD62E" alt="Vite" />
</p>

## Contexto e Problema

Uma artesã que vende bebês reborn sob encomenda precisa mostrar o trabalho (fotos, processo e cuidados) e receber contatos de clientes em potencial. Sem um site próprio, a divulgação e o primeiro contato dependem de redes sociais e de conversas soltas.

## Solução Proposta

Uma Single Page Application de página única, com quatro seções navegáveis por âncora, que direciona todos os botões de contato para uma conversa de WhatsApp já iniciada com texto padrão.

```text
Visitante
  -> Início (apresentação)
  -> Galeria (fotos do portfólio)
  -> Enxoval
  -> Cuidados
  -> botão WhatsApp (wa.me com mensagem pré-formatada via encodeURIComponent)
```

## Problemas Resolvidos e Desafios Técnicos

| Problema ou Desafio | Solução Adotada | Resultado / Benefício |
|---|---|---|
| Primeiro contato do cliente sem contexto | Link `wa.me` único (`LINK_WHATSAPP`) reutilizado no cabeçalho, no Hero e no rodapé, com mensagem codificada | A conversa já chega com o assunto, em qualquer ponto da página |
| Dados do portfólio sem estrutura | Interface TypeScript `BebeReborn` e lista tipada `bebesGaleria` | Galeria renderizada a partir de dados, sem repetir marcação |
| Peso das imagens do portfólio | `loading="lazy"` nas imagens da galeria e da seção de cuidados | Imagens fora da tela deixam de bloquear o carregamento inicial |

## Funcionalidades

- Seções Início, Galeria, Enxoval e Cuidados, com navegação por âncoras.
- Galeria de fotos gerada a partir de uma lista tipada.
- Botões de contato para o WhatsApp com mensagem pré-formatada.
- Layout responsivo com Tailwind CSS.

## Arquitetura e Tecnologias

| Camada | Tecnologia | Papel na Solução |
|---|---|---|
| Interface | React 19 | Componentes `Header`, `Hero`, `Galeria`, `Enxoval` e `Cuidados` |
| Linguagem | TypeScript | Tipagem dos dados da galeria |
| Estilo | Tailwind CSS 4 | Layout responsivo e paleta de cores |
| Build | Vite | Servidor de desenvolvimento e build estático |
| Qualidade | ESLint | Verificação estática do código |

Os componentes estão todos em `src/App.tsx`. A dependência `zustand` consta no `package.json`, mas não é usada no código.

## Decisões Técnicas e Trade-offs

- **Site estático sem backend.** O contato acontece pelo WhatsApp, o que dispensa servidor e formulário, ao custo de não registrar os pedidos em um sistema próprio.
- **Componentes em um único arquivo.** Simples para uma página única, mas dificulta a manutenção se o site crescer.

## Instalação e Execução

```bash
git clone https://github.com/Rafael-Boaro/Vitrine-atelie.git
cd Vitrine-atelie
npm install
npm run dev
```

No Windows, os mesmos comandos funcionam no PowerShell. Outros comandos: `npm run build` (checagem de tipos e build em `dist/`), `npm run lint` e `npm run preview`.

## Configuração

O projeto não usa variáveis de ambiente. O número de WhatsApp e o texto da mensagem são constantes no início de `src/App.tsx` (`TELEFONE_WHATSAPP` e `MENSAGEM`). Por privacidade, `TELEFONE_WHATSAPP` está preenchido com o valor de exemplo `5500900000000`; substitua pelo número comercial real antes da publicação.

## Resultados e Limitações Conhecidas

- **Resultados verificados:** a estrutura de seções, a galeria tipada, o carregamento tardio de imagens e o link de WhatsApp descritos acima estão no código.
- **Limitações conhecidas:**
  - Não há testes automatizados.
  - Não há medição de desempenho (por exemplo, Lighthouse) registrada, então a otimização de carregamento se limita ao `loading="lazy"`.
  - O conteúdo da galeria e o número de contato (atualmente um placeholder `5500900000000`) estão fixos no código, sem painel de edição.
