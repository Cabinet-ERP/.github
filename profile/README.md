# Cabinet ERP

**ERP modular e multiempresa para o varejo e a distribuição de iluminação e projetos de interiores.**
Venda consultiva por ambiente, preço que nasce certo, estoque com reserva, financeiro com cobrança bancária e fiscal com regra que tem vigência, num só sistema web.

> Esta é a página da organização **Cabinet-ERP**. Ela descreve o escopo do produto, o plano de entrega e a forma como o sistema é construído. Os detalhes de código ficam no README de cada repositório.

---

## Sumário

1. [O que é o Cabinet](#o-que-é-o-cabinet)
2. [Para quem é](#para-quem-é)
3. [Princípios do produto](#princípios-do-produto)
4. [Escopo funcional](#escopo-funcional)
5. [Fora do escopo](#fora-do-escopo)
6. [Plano de entrega](#plano-de-entrega)
7. [Arquitetura](#arquitetura)
8. [Princípios de engenharia](#princípios-de-engenharia)
9. [Segurança, privacidade e LGPD](#segurança-privacidade-e-lgpd)
10. [Repositórios](#repositórios)
11. [Como trabalhamos](#como-trabalhamos)
12. [Glossário](#glossário)

---

## O que é o Cabinet

O Cabinet é um ERP web que substitui um ERP desktop legado (Delphi + SQL Server) e as planilhas que cresceram ao redor dele. O objetivo não é copiar o sistema antigo tela por tela. O objetivo é **levar para o Cabinet todo processo que ainda está vivo**, medido de ponta a ponta, e deixar para trás o que ninguém usa.

O produto nasce para um grupo empresarial de iluminação com várias empresas (CNPJs) e é desenhado, desde o início, para atender **outros clientes sem código novo**: a diferença entre clientes é configuração, nunca um fork.

### O que torna o Cabinet diferente de um ERP genérico

| Necessidade do negócio | Como o Cabinet atende |
|---|---|
| Venda consultiva para obras e projetos | Orçamento por **ambiente** da obra, com serviços (instalação, projeto), participação de arquitetos e especificadores, reserva técnica e apresentação em PDF e PPTX |
| Produto com muitas variações | Produto com **variantes** (acabamento × tamanho), ficha técnica de iluminação, vários fornecedores e preço por variante |
| Preço calculado, não digitado | **Venda = tabela × índice**: custo por fornecedor (descontos em cascata, IPI, frete, ICMS, créditos de imposto) e índice de 4 casas |
| Grupo com várias empresas | Multiempresa com troca de empresa sem relogar, visão consolidada do grupo, repasse intercompany a preço de custo e DRE consolidado com eliminação |
| Desconto e exceção sob controle | Alçadas: desconto acima do teto vira pedido de aprovação, com autor e motivo gravados |
| Reforma tributária | Crédito de imposto em campo próprio no custo e regras fiscais com **início e fim de vigência**, prontas para IBS/CBS |

---

## Para quem é

| Perfil | O que faz no Cabinet |
|---|---|
| **Vendedor e atendente** | Cadastra cliente, monta orçamento por ambiente, aplica condição de pagamento, imprime e compartilha a proposta, converte em pedido |
| **Gerente comercial** | Aprova descontos, acompanha funil de CRM, metas e desempenho por vendedor |
| **Compras** | Transforma necessidade de venda em ordem de compra por fornecedor, acompanha chegada e recebe com conferência |
| **Estoque e expedição** | Movimenta e reserva saldo, separa pedidos, monta romaneios de entrega |
| **Financeiro** | Controla títulos a pagar e a receber com parcelas, emite boleto e PIX, concilia extratos, fecha o mês |
| **Fiscal e contador** | Emite e cancela notas, mantém as regras tributárias com vigência, consulta o histórico |
| **Diretoria** | Relatórios gerenciais, DRE consolidado do grupo, visão por empresa |
| **Administrador** | Empresas, colaboradores, cargos e permissões, timbre, políticas de venda, conexões bancárias |

---

## Princípios do produto

1. **Processo antes de tela.** O escopo é medido por processo de negócio de ponta a ponta (ex.: "venda com entrega e boleto"), não por número de telas.
2. **Não copiar o legado 1:1.** Replica-se o que está vivo; o que estava pausado muda de fase; o que está morto sai.
3. **Provar antes de avançar.** Cada fase termina num *gate* com critérios escritos e evidência: teste automatizado, carga conciliada por valor, aceite assinado pelo dono do processo.
4. **Usuário real, tarefa real.** Cada fatia é testada com quem vai usar, observando a tarefa em vez de perguntar a opinião.
5. **Legado ligado até o novo provar o serviço.** A troca acontece por partes, com volta possível a cada passo, nunca num *big bang*.
6. **Configuração, não customização.** Regras de negócio (descontos, parcelas, validade, alíquotas) moram em configuração por empresa, com vigência; nunca em código.

---

## Escopo funcional

O sistema é um monólito modular. Cada módulo tem fronteira e dono, e conversa com os outros por interfaces públicas.

Legenda de situação: **Disponível** (em uso no ambiente de desenvolvimento, com testes) · **Em construção** · **Planejado**.

### 1. Acesso, empresas e governança

| Capacidade | Situação |
|---|---|
| Login com sessão por cookie seguro, troca de senha, convite e redefinição | Disponível |
| Multiempresa: vínculo do usuário por empresa, troca de empresa ativa sem relogar, escopo "empresa" ou "grupo" | Disponível |
| Organização (grupo econômico) com várias empresas | Disponível |
| Cargos e permissões por ação, com catálogo de permissões e cargos-modelo | Disponível (aplicação obrigatória das permissões em construção) |
| Fila unificada de aprovações (alçadas) | Disponível |
| Suporte com concessão temporária e auditada, sem super-administrador | Disponível |
| Timbre da empresa e configurações de impressão | Disponível |
| Visões salvas e favoritos por colaborador | Disponível |

### 2. Cadastros

| Capacidade | Situação |
|---|---|
| Parceiros: cliente, fornecedor e profissional (arquiteto, eletricista) no mesmo cadastro, PF e PJ, contatos, endereços, dados bancários, redes sociais | Disponível |
| CNPJ alfanumérico (novo padrão da Receita) | Em construção (falta validar o dígito verificador) |
| Consulta de CNPJ e CEP | Disponível |
| Colaboradores, comissões por faixa, transportadoras, listas de apoio | Disponível |

### 3. Catálogo e preço

| Capacidade | Situação |
|---|---|
| Produto com variantes, vários fornecedores e preço de tabela com vigência | Disponível |
| Ficha técnica de iluminação | Em construção |
| Kit (produto composto) | Planejado |
| Perfis de custo (descontos em cascata, IPI, frete, ICMS, créditos de PIS/Cofins/ICMS) e simulação de margem | Disponível |
| Índices de preço e reajuste em massa com histórico | Disponível |
| Créditos de CBS/IBS no custo (base de 2027) | Planejado |
| Etiquetas de produto com layouts em milímetros | Disponível |

### 4. Vendas

| Capacidade | Situação |
|---|---|
| Orçamento por ambiente da obra, com itens, serviços e revisões | Disponível |
| Condições de pagamento, política de parcelamento, teto de desconto e alçada | Disponível |
| Participantes do pedido (vendedor, arquiteto, eletricista) com faixas de comissão congeladas | Disponível |
| Pedido de venda: conversão do orçamento, cancelamento com estorno, conclusão | Disponível |
| Demonstração (empréstimo com retorno) e devolução | Disponível |
| Impressão timbrada de orçamento e pedido em PDF; apresentação em PPTX | Disponível |
| Proposta compartilhável por link, com prazo, revogação e aceite do cliente | Planejado |
| Repasse intercompany a preço de custo entre empresas do grupo | Disponível |
| Numeração contínua por empresa, gerada pelo banco | Em construção |

### 5. CRM e rotina

| Capacidade | Situação |
|---|---|
| Funis múltiplos, estágios em kanban, oportunidades, motivos de perda e relatório | Disponível |
| Oportunidade que vira orçamento | Disponível |
| Prazo para "esfriar" por estágio | Em construção |
| Tarefas em kanban, A Fazer, agenda, atividades sobre qualquer registro, caixa de entrada e boletim | Disponível |

### 6. Compras

| Capacidade | Situação |
|---|---|
| Requisição de compra, ordem de compra, envio, reagendamento e cancelamento | Disponível |
| Previsão de chegada e sugestão de reposição | Disponível |
| Recebimento com conferência e lançamento no estoque | Disponível |
| Necessidade gerada a partir da venda, agrupada em uma ordem por fornecedor | Planejado |

### 7. Estoque e logística

| Capacidade | Situação |
|---|---|
| Depósitos por empresa, saldos físico, reservado e disponível, kardex | Disponível |
| Reserva técnica de estoque | Disponível |
| Fila de separação, romaneio de entrega, situação física do pedido item a item | Disponível |
| Saldo sempre igual ao kardex, com atualização atômica e reconciliação | Em construção |
| Inventário e transferência entre depósitos | Planejado |

### 8. Financeiro

| Capacidade | Situação |
|---|---|
| Títulos a pagar e a receber com várias parcelas, baixas individuais e em lote, cancelamento | Disponível |
| Contas bancárias, caixas, livro-caixa, transferências, plano de contas e centro de custo | Disponível |
| Importação de extrato OFX/CSV e conciliação automática | Disponível |
| Períodos de fechamento | Disponível (checklist do fechamento mensal em construção) |
| DRE consolidado do grupo com eliminação intercompany | Disponível |
| Comissões: apuração, fechamento e borderô | Disponível |

### 9. Cobrança bancária

| Capacidade | Situação |
|---|---|
| Conector bancário agnóstico por contrato (sem banco "fixo" no código) | Disponível |
| Boleto, PIX e boleto com QR PIX por parcela, com PDF | Disponível em simulador local |
| Baixa automática por webhook assinado (HMAC-SHA256), idempotente | Disponível em simulador local |
| Credenciais do banco criptografadas (AES-256-GCM) | Disponível |
| Conector de banco real homologado | Planejado |

### 10. Fiscal

| Capacidade | Situação |
|---|---|
| CFOP, tipos de imposto, origem da mercadoria | Disponível |
| Nota interna gerada a partir do pedido | Disponível |
| Motor de regras tributárias com vigência (NCM × operação × CFOP × UF) | Planejado |
| IBS/CBS (CST, cClassTrib), ICMS e ST | Planejado |
| Emissão de NF-e e NFC-e autorizadas pela SEFAZ, cancelamento, carta de correção, DANFE | Planejado |
| NF-e de devolução e de demonstração | Planejado |

### 11. Relatórios

| Capacidade | Situação |
|---|---|
| Curva ABC, produtos vendidos, comparativo de vendas, desempenho por vendedor, ranking de profissionais, movimento por fornecedor, estoque valorizado, estoque parado, orçado × estoque, aniversariantes | Disponível |
| Central de relatórios | Disponível |

### 12. Plataforma (vários clientes)

| Capacidade | Situação |
|---|---|
| Isolamento por empresa no banco de dados (Row-Level Security) | Disponível |
| Banco de dados por cliente + banco de controle | Planejado |
| Cliente novo criado por rotina, sem passo manual | Planejado |
| Limites por cliente (conexões, tempo de consulta, taxa de requisições) | Planejado |
| Backup com restauração por cliente | Planejado |
| Medição de uso por função | Planejado |

---

## Fora do escopo

**Não será replicado do legado**, por estar sem uso há anos ou fora do negócio atual: módulos sem movimento (como NFS-e, MDF-e e ECF, salvo decisão em contrário com o contador), funcionalidades específicas de outro país e controle de licença do sistema antigo. Funções com uso incerto (metas, promoções, rateios) só entram se o uso for confirmado.

**Horizonte "Depois"** (sem data; só sobe para o plano com o problema validado):

| Tema | Ideia | Entra quando |
|---|---|---|
| Inteligência artificial | Relatórios, previsões e assistentes sobre dado que já é fonte única, fora do caminho crítico do ERP | Cadastro sem duplicata e previsão comparável ao realizado |
| Venda online | Vitrine alimentada pelo Cabinet; pedido online entra como pedido | Demanda de venda online medida |
| Mobile no depósito | Separação, entrega e conferência pelo celular | Fluxo-piloto do depósito definido |
| Automações | Regras e alertas configuráveis sobre eventos do sistema, sem deploy | Tarefas repetitivas medidas |
| Base de iluminação | Catálogo curado de fabricantes, fichas e fotos, compartilhado | Quem mantém e quanto custa decidido |
| Plataforma em escala | Faturamento por cliente, SLA por volume, auditoria particionada | Mais de um cliente pagante |
| Split payment | Imposto retido na liquidação, título ligado ao pagamento | Obrigatoriedade regulamentada |

---

## Plano de entrega

O plano segue um **Story Map de Releases**: 5 fases × 5 etapas (Descobrir, Construir, Provar, Usar, Garantir). Cada fase termina num gate.

```mermaid
flowchart LR
  F1["1 · PRE-ALPHA<br/>fundação"] -->|Gate 1| F2["2 · ALPHA<br/>núcleo no servidor"]
  F2 -->|Gate 2| F3["3 · PILOTO<br/>venda no Cabinet"]
  F3 -->|Gate 3| F4["4 · MVP<br/>legado desligado"]
  F4 -->|Gate 4| F5["5 · MVP+<br/>funções novas + 2º cliente"]
  F5 -->|Entrega| D["Depois"]
```

| Fase | Objetivo | Sai do gate quando |
|---|---|---|
| **1 · PRE-ALPHA** | Ninguém precisa perguntar o que construir nem como isolar o dado | Esqueleto andante no servidor real; a bateria de isolamento reprova num banco sabotado; decisões de base registradas em ADR |
| **2 · ALPHA** | O núcleo roda no servidor real: cadastro completo e preço que nasce certo | Cadastro sem campo perdido; usuário da empresa A não alcança a B, provado no CI; cobertura do contrato publicada |
| **3 · PILOTO** | Um grupo de vendedores vende só no Cabinet e o legado para de vender | Desvio zero na comparação com o legado; 3 cargas de ensaio conciliadas por valor; go/no-go aprovado |
| **4 · MVP** | O cliente vende, compra, fatura e fecha o mês no Cabinet; o legado fica só leitura | 1º fechamento mensal no Cabinet; carga final conciliada por valor; data de desligar acordada |
| **5 · MVP+** | O Cabinet faz o que o legado não fazia e está pronto para outro cliente | 2º cliente criado sem código novo; SLO cumprido com orçamento de erro; modelo comercial escrito |

**Situação atual:** a maior parte dos módulos de cadastro, preço, venda, compras, estoque, financeiro, cobrança (em simulador), CRM e rotina já está construída. O trabalho agora é **provar e implantar**: servidor real com backup, testes de conformidade e de preço com dado real, carga do legado, piloto com usuários e o módulo fiscal.

---

## Arquitetura

```mermaid
flowchart LR
  U["Navegador<br/>SPA React"] -- "cookie de sessão<br/>HttpOnly" --> BFF["BFF<br/>Bun + Hono"]
  BFF -- "HTTP interno" --> API["Backend<br/>Java + Spring Boot"]
  API --> DB[("PostgreSQL<br/>RLS por empresa")]
  API -- "contrato de conector" --> BC["Conectores bancários"]
  BC -- "webhook HMAC" --> BFF
  API -. "planejado" .-> FC["Conectores fiscais<br/>NF-e / NFC-e"]
```

| Camada | Tecnologia | Papel |
|---|---|---|
| **Frontend** | React 19, Vite, TanStack Router e Query, Tailwind CSS v4, design system próprio | Telas do ERP, navegação por teclado (Alt+letra, paleta Ctrl+K), visão por empresa ou grupo |
| **BFF** | Bun, Hono, Zod, Decimal.js | Única porta do navegador: sessão por cookie opaco, validação de entrada e saída pelo contrato, erros padronizados, tradução de paginação, webhooks públicos |
| **Backend** | Java 25, Spring Boot 4, Spring Data JPA, Flyway, MapStruct, Spring Session JDBC | Regras de negócio, transações, autorização por ação, isolamento por empresa |
| **Banco** | PostgreSQL 16 | Row-Level Security com `FORCE` em todas as tabelas multiempresa; aplicação roda com usuário sem permissão de ignorar o RLS |
| **Conectores** | Bun + Hono, por contrato | Bancos (boleto e PIX) hoje; fiscal (NF-e) planejado. Cada provedor é um conector que implementa o mesmo contrato |
| **Contratos** | OpenAPI 3 | `openapi-v1.json` (API do ERP) e `banking-conector-v1.json` (conectores bancários): fonte única da verdade |

### Isolamento de dados em dois níveis

1. **Empresa (CNPJ):** cada linha de dado de negócio pertence a uma empresa. O PostgreSQL só devolve linhas da empresa ativa da sessão (RLS + `FORCE`). Esquecer um filtro resulta em tela vazia, nunca em dado do vizinho.
2. **Cliente (organização):** planejado na fase 5, cada cliente terá banco próprio, com credenciais e sessões num banco de controle separado.

---

## Princípios de engenharia

Estas regras valem para todos os repositórios da organização.

| Regra | Por quê |
|---|---|
| **O contrato OpenAPI é lei.** Mudança de API muda contrato, DTO Java e schema Zod no mesmo PR. Na versão 1.x só se acrescenta; quebra vira `/v2` | Frontend, BFF e backend nunca divergem em silêncio |
| **Dinheiro em centavos inteiros** (`BIGINT *_cents`, `Long`, `number` inteiro), nunca ponto flutuante | Sem erro de arredondamento em preço, imposto e baixa |
| **O banco só muda por migração Flyway em SQL.** O JPA nunca gera DDL | Schema previsível e revisável |
| **O contexto da empresa é definido por transação** (`SET LOCAL`), e a aplicação roda sem `BYPASSRLS` | O isolamento não depende de cada desenvolvedor lembrar o filtro |
| **Sessão por cookie opaco**, sem token no navegador | Menor superfície de ataque |
| **Erros no formato RFC 9457** (Problem Details) com identificadores estáveis `urn:cabinet:erro:*` | O frontend trata erro por tipo, não por texto |
| **Regra fiscal e de negócio com vigência em tabela**, nunca alíquota no código | A reforma tributária muda regras por data |
| **Toda decisão de base tem um ADR** (contexto, decisão, consequências) | O porquê não se perde quando alguém sai |
| **Guardas de arquitetura são testes** que rodam em todo PR | Fronteiras entre camadas e módulos não se degradam |
| **Código em inglês; textos do usuário, documentação e mensagens em português do Brasil** | Padrão técnico e produto para o mercado brasileiro |

---

## Segurança, privacidade e LGPD

- Isolamento por empresa no próprio banco de dados (RLS), com prova automatizada no CI.
- Autorização por ação em cada operação do backend.
- Credenciais bancárias criptografadas em repouso; webhooks assinados com HMAC e processados de forma idempotente.
- Acesso de suporte só por concessão temporária, com motivo, prazo máximo e trilha de auditoria. Não existe super-administrador com acesso permanente aos dados dos clientes.
- LGPD: cada cliente é controlador dos próprios dados. O plano inclui exportação e anonimização por titular, DPA por cliente, lista de suboperadores e logs sem dado pessoal.
- Backups com restauração ensaiada periodicamente; um snapshot do provedor não conta como backup.

Encontrou uma vulnerabilidade? Não abra uma issue pública: fale diretamente com os mantenedores da organização.

---

## Repositórios

| Repositório | Conteúdo | Situação |
|---|---|---|
| **`cabinet-erp`** | Monorepo principal: backend Java (`apps/backend`), frontend + BFF (`apps/web`), conector bancário simulado (`apps/banking-connectors/sandbox-connector`), contratos (`contracts/`) e guias técnicos (`docs/`) | Ativo |
| Ferramenta de migração do legado | Extração, validação e carga repetível dos dados do ERP antigo, com relatório de conciliação por valor | Planejado |
| Conectores fiscais | Emissão de NF-e e NFC-e por contrato agnóstico, com simulador local | Planejado |
| Conectores bancários reais | Um conector por banco homologado, implementando o contrato bancário | Planejado |

### Ambiente local em 1 minuto

```bash
git clone https://github.com/Cabinet-ERP/cabinet-erp.git
cd cabinet-erp
cp .env.example .env
docker compose up --build -d
```

| Serviço | Endereço |
|---|---|
| Aplicação (BFF + SPA) | http://localhost:3000 |
| API Java (Swagger) | http://localhost:8090/api/v1/swagger-ui.html |
| Conector bancário simulado | http://localhost:8095/health |

Os comandos de desenvolvimento por módulo, testes e lint estão no README do `cabinet-erp`.

---

## Como trabalhamos

- **`main` protegida:** toda mudança entra por Pull Request com CI verde. Não há push direto.
- **CI por área:** backend (build e testes contra PostgreSQL real com o usuário sem `BYPASSRLS`), web (tipos, lint, testes do BFF e da interface, build) e conectores.
- **Commits** no estilo *Conventional Commits* (`feat`, `fix`, `docs`, `test`, `refactor`…), com escopo do módulo.
- **Ferramentas:** Bun para todo o TypeScript (sem Node.js nem `package-lock.json`), Maven Wrapper para o Java, Biome para lint e formatação.
- **Definição de pronto:** código, testes, contrato atualizado, documentação e, quando a fatia chega ao usuário, teste com quem vai usar. Pronto não é "codado".
- **Uso de IA:** os repositórios têm instruções para assistentes (`AGENTS.md`, `CLAUDE.md`). Todo código gerado passa pelo mesmo PR, CI e revisão que o código escrito à mão.

---

## Glossário

| Termo | Significado |
|---|---|
| **Ambiente (da obra)** | Cômodo ou área do projeto do cliente (sala, cozinha, fachada). O orçamento é organizado por ambiente |
| **Profissional / especificador** | Arquiteto, designer ou eletricista que indica ou acompanha a venda e pode receber comissão ou reserva técnica |
| **Reserva técnica** | Valor devido ao profissional que especificou os produtos |
| **Índice de preço** | Multiplicador aplicado ao custo líquido para chegar ao preço de venda |
| **Repasse intercompany** | Transferência gerencial, a preço de custo, entre empresas do mesmo grupo quando uma vende o estoque da outra |
| **Alçada** | Limite de autonomia (ex.: desconto máximo) acima do qual a operação precisa de aprovação |
| **Kardex** | Histórico de movimentos de estoque; o saldo é sempre a soma dele |
| **Gate** | Ponto de decisão ao fim de cada fase, com critérios escritos e evidência |
| **Parallel Run** | Rodar o mesmo cálculo no sistema novo e no legado e comparar até a diferença zerar |
| **RLS** | Row-Level Security: regra do PostgreSQL que filtra as linhas pela empresa ativa |
| **BFF** | Backend-for-Frontend: a camada entre o navegador e a API, que cuida de sessão, validação e contrato |
| **ADR** | Architecture Decision Record: registro curto de uma decisão técnica e do seu porquê |

---

<sub>Cabinet ERP · documentação da organização · atualizado em dezembro de 2026</sub>
