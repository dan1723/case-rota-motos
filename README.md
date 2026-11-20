<p align="center">
  <img src="img/banner.jpg" alt="Case Rota Motos: sistema para revenda de motos e oficina" width="100%">
</p>

<p align="center">
  <a href="https://dan1723.github.io/case-rota-motos/demo/"><img src="https://img.shields.io/badge/Testar_a_demonstra%C3%A7%C3%A3o-C8FF1F?style=for-the-badge&logoColor=030a26" alt="Testar a demonstração"></a>
  <a href="https://www.instagram.com/__techsolution__"><img src="https://img.shields.io/badge/Siga_no_Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Siga no Instagram"></a>
  <a href="https://wa.me/5514991556986"><img src="https://img.shields.io/badge/Fale_no_WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp"></a>
</p>

> **Sobre este case:** a "Rota Motos" é um **nome fictício**. O sistema de verdade está em desenvolvimento para um cliente, e o **código é privado**. Aqui você vê as telas, as ideias e as decisões do projeto. Todos os nomes, placas, telefones e valores são **dados de exemplo**.

---

## O problema

Uma revenda de motos seminovas com oficina controlava tudo **no caderno e em planilhas**:

- Não sabia na hora quantas motos tinha, quanto cada uma custou e quanto lucrou.
- As avaliações de compra ficavam em papel e se perdiam.
- O **RENAVE** (registro obrigatório de entrada e saída de veículos usados) exigia acompanhar várias etapas no Detran, e era fácil esquecer uma pendência.
- A oficina e as vendas não conversavam entre si.

## A solução

Um sistema web **sob medida**, que funciona no computador da loja e no celular do vendedor, com tudo em um só lugar: **estoque, avaliação, venda, RENAVE, oficina e clientes**.

<p align="center">
  <img src="img/demo.gif" alt="Demonstração das telas do sistema" width="100%">
</p>

---

## As telas, uma por uma

### 1. Entrada no sistema
<img src="img/01-login.jpg" alt="Tela de login" width="100%">

- Cada pessoa tem o **seu acesso**: o dono vê tudo, inclusive custo e lucro, e o funcionário vê só o que precisa.
- Visual com a identidade da loja, em vermelho, preto e branco.

### 2. Painel do dia
<img src="img/02-painel.jpg" alt="Painel" width="100%">

- Ao abrir, o dono já vê **motos em estoque, vendas do mês, faturamento e retorno de financiamento**.
- Gráfico de **motos vendidas por mês**.
- Avisos do que precisa de atenção: **pendências do RENAVE**, motos paradas há muito tempo e garantias para vencer.

### 3. Estoque
<img src="img/03-estoque.jpg" alt="Estoque" width="100%">

- Cada moto aparece em um card com **placa no padrão Mercosul**, preço, margem e há quantos dias está na loja.
- Filtros por situação (à venda, consignada, reservada, em preparação) e busca por modelo, placa ou cor.
- Dá para trocar entre **cards e tabela**, do jeito que o dono preferir.

### 4. Ficha da moto
<img src="img/04-ficha-moto.jpg" alt="Ficha da moto" width="100%">

- Todos os dados da moto, galeria de fotos, documentos e o **custo detalhado com a margem** (visível só para o dono).
- A **linha do tempo do RENAVE** mostra em que etapa a moto está.
- Botão para **enviar a ficha no WhatsApp** do cliente interessado.

### 5. Avaliar moto (compra, troca ou consignação)
<img src="img/05-avaliacao.jpg" alt="Avaliação de moto" width="100%">

- Substitui o caderno: **4 etapas guiadas**, com dados, fotos, laudo e valores.
- Registra a origem da moto: compra, troca ou consignação.

### 6. Nova venda
<img src="img/06-nova-venda.jpg" alt="Nova venda" width="100%">

- Escolhe a moto e o cliente, aplica desconto e forma de pagamento, e registra a **moto dada na troca**.
- O resumo mostra o **lucro da loja** antes de confirmar.
- Ao confirmar, o sistema **atualiza o estoque, o cliente e o RENAVE de uma vez só**.

### 7. RENAVE
<img src="img/07-renave.jpg" alt="Acompanhamento do RENAVE" width="100%">

- Todas as motos com a **etapa de cada uma** (entrada, confirmação do Detran, saída e ATPV-e).
- **As pendências aparecem primeiro**, com o motivo e o que fazer.

### 8. Oficina
<img src="img/08-oficina.jpg" alt="Oficina" width="100%">

- Quadro com as **ordens de serviço por etapa**, como um quadro de tarefas: da entrada até a entrega.

### 9. Clientes
<img src="img/09-clientes.jpg" alt="Clientes" width="100%">

- Contatos com **vendedor responsável, interesse e situação** (novo, em negociação, comprou).
- Ajuda a **não perder venda** por esquecer de retornar o contato.

---

## Destaques do projeto

| | |
|---|---|
| **Pensado para o celular** | Menu de baixo no celular e tela completa no computador. O vendedor usa no pátio, e o dono, no escritório. |
| **Cada um vê o que precisa** | Custos e lucro aparecem só para o dono. |
| **Menos papel, menos erro** | Avaliação, venda e RENAVE ficam ligados: uma ação atualiza tudo. |
| **Feito sob medida** | As telas foram desenhadas a partir de conversas com o dono da loja, em cima da rotina real dele. |

## Tecnologias

<p>
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Tailwind_CSS-0F172A?style=flat-square&logo=tailwindcss&logoColor=38BDF8" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/Recharts-22B5BF?style=flat-square" alt="Recharts">
</p>

## O que é público e o que é sigiloso

| Público neste repositório | Fica privado |
|---|---|
| Telas, textos, fluxo do sistema e a **demonstração com dados fictícios** | Código-fonte, banco de dados, dados reais de motos e clientes e a integração real com o RENAVE |

## Situação

**Em desenvolvimento.** A demonstração mostra o protótipo clicável apresentado ao cliente. O RENAVE e a ATPV-e estão **simulados** nesta versão.

---

<p align="center">
  <b>Precisa de um sistema assim para o seu negócio?</b><br>
  Eu sou o Danilo, da <b>TechSolution</b>. Crio sites, sistemas e aplicativos sob medida.<br><br>
  <a href="https://www.instagram.com/__techsolution__"><b>Siga @__techsolution__ no Instagram</b></a> para ver mais projetos e bastidores ·
  <a href="https://wa.me/5514991556986">WhatsApp</a> ·
  <a href="https://techsolution-links.vercel.app">Site</a>
</p>
