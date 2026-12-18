# AgendaPro Enterprise

**Agenda, clientes e financeiro para negócios de serviços: multiempresa e com segurança desde o projeto.**

🇺🇸 [Read in English](README.md)

> [!IMPORTANT]
> **Situação: pré-produção.** O AgendaPro Enterprise foi validado apenas em ambientes locais de desenvolvimento.
> A homologação em nuvem **ainda não começou**, e o produto **ainda não está aprovado para produção nem para uso comercial**.
> Até o momento, não há clientes pagantes nem faturamento. Todos os números desta página vêm de execuções de testes registradas.
> A página de situação do projeto lista o que ainda está pendente.

Este repositório é uma **vitrine**: apresenta o produto, a arquitetura e os resultados de testes verificados.
**O código-fonte comercial é proprietário e não está publicado aqui.** Veja o [Aviso](NOTICE.md).

**Responsável pelo projeto:** Luander Santos · **Disponível para aquisição** — [contato comercial](docs/acquisition-and-partnership.md).

![Painel do AgendaPro — demonstração local com dados fictícios](assets/screenshots/01-dashboard.png)

*Aplicativo web responsivo. A captura usa dados fictícios de demonstração; este portfólio não inclui aplicativo móvel nativo nem implantação em nuvem.*

> Os documentos detalhados em `docs/` estão em inglês, para o público internacional. Este README resume todos eles em português.

---

## O problema

Negócios de serviços de pequeno e médio porte, como salões de beleza e barbearias, muitas vezes organizam o dia por mensagens, agenda de papel e planilhas. Isso provoca reservas em duplicidade e faltas. Também deixa pouco claro o que foi de fato recebido.

Muitas ferramentas tratam as regras de agendamento apenas como validação na tela. Com uso simultâneo real (duas recepcionistas, duas abas ou uma requisição repetida), essas regras podem falhar sem aviso.

## O produto

O AgendaPro Enterprise é um SaaS B2B para negócios de serviços. A interface está em português do Brasil, e o modelo de dados atende qualquer fuso horário brasileiro. Ele reúne:

- **Agenda:** visões de dia, semana, mês e lista, com expediente, pausas, feriados e bloqueios por profissional.
- **Clientes:** histórico, próximos horários, preferência de contato, e exportação e anonimização de dados pessoais conforme a LGPD.
- **Financeiro:** recebimentos, pagamentos parciais, estornos e contas a receber. Os valores ficam em centavos inteiros, num livro-caixa imutável.
- **Equipe e papéis:** proprietário, administrador, recepção, profissional e financeiro. Cada papel vê e faz apenas o que lhe é permitido.
- **Camada SaaS:** planos, cotas, assinaturas e painel da plataforma protegido por MFA.

## Funcionalidades principais

| Área | O que faz |
|---|---|
| Agendamento | Reserva com duração do serviço e tempo de preparação. Expediente da empresa e de cada profissional, feriados e bloqueios. Fluxo de status (agendado, aguardando confirmação, confirmado, em atendimento, concluído, falta, cancelado) com transições controladas e histórico |
| Segurança na concorrência | O **banco de dados** impede reservas em duplicidade, mesmo com 40 sessões tentando o mesmo horário ao mesmo tempo (testado). Chaves de idempotência tornam as repetições seguras |
| Clientes | Busca, ficha com histórico e saldos, arquivamento, exportação e anonimização LGPD que preservam o histórico financeiro |
| Financeiro | Recebimentos por forma de pagamento, pagamentos parciais, estornos compensatórios, contas a receber e previsão pela agenda futura. Lançamentos não podem ser editados nem apagados |
| Equipe | Convite vinculado ao e-mail (só o hash do token é guardado). Cinco papéis. O último proprietário ativo não pode ser rebaixado |
| Segurança | RLS em todas as tabelas. Escritas críticas só por funções no servidor. MFA, que cada empresa pode tornar obrigatório. Revogação de sessão. Auditoria com dados pessoais mascarados |
| Proteção da API | Gateway dedicado com lista de rotas permitidas e limites por IP, usuário, empresa, categoria e global. Responde 429 com `Retry-After` |
| Lembretes e webhooks | Fila de lembretes sem envio duplicado entre workers. Webhooks de pagamento assinados e idempotentes, que toleram eventos fora de ordem |
| Primeiros passos | Configuração guiada em 4 passos e empresa de demonstração claramente identificada |

> As integrações com provedor de pagamento, WhatsApp e SMTP estão projetadas, mas **ainda não estão conectadas a provedores reais**. Devem começar em ambiente de testes (sandbox) na homologação em nuvem.

## Diferenciais

- **As regras de negócio ficam no banco de dados, não só na tela.** Uma restrição de exclusão do PostgreSQL bloqueia conflitos de agenda. Chaves estrangeiras compostas bloqueiam vínculos entre empresas. As cotas usam travas de linha. Tudo isso foi testado sob carga paralela.
- **A segurança é feita em camadas, todas testadas.** As camadas são RLS que nega por padrão, funções que conferem o papel, MFA e um gateway que mantém a chave do backend fora do navegador. Cada camada tem seus próprios testes automatizados.
- **A metodologia de testes é explícita e honesta.** Os critérios de aprovação são registrados *antes* da execução, em commit próprio. Cada resultado é classificado como *aprovado*, *reprovado*, *interrompido*, *bloqueado* ou *não executado*. As falhas continuam documentadas, sem serem escondidas nem redefinidas.
- **Feito para a operação brasileira.** Trata fuso IANA por empresa, fluxos da LGPD e formatos brasileiros de moeda e data.

## Capturas de tela

Todas as capturas vêm da interface real do aplicativo, feitas em 17/12/2026 a partir da versão 3.4.5. Elas usam a **versão local de demonstração**, com uma empresa fictícia ("Studio Aurora"). Nomes, e-mails `example.com`, telefones genéricos e valores são todos sintéticos. A faixa laranja no topo é o próprio aviso do app de que se trata de uma demonstração com dados em memória.

| | |
|---|---|
| ![Início](assets/screenshots/01-dashboard.png) **Início:** indicadores do dia, próximos atendimentos, status, receita | ![Agenda semanal](assets/screenshots/02-calendar-week.png) **Agenda semanal:** cor por profissional, fora do expediente hachurado |
| ![Lista de reservas](assets/screenshots/03-calendar-list.png) **Lista de reservas:** filtros por data, status, profissional, serviço | ![Nova reserva](assets/screenshots/04-new-booking.png) **Nova reserva:** horários livres, duração, preparação e preço |
| ![Clientes](assets/screenshots/05-clients.png) **Clientes:** busca, próximo horário, atendimentos | ![Ficha do cliente](assets/screenshots/06-client-profile.png) **Ficha do cliente:** saldos, histórico, ações LGPD |
| ![Serviços](assets/screenshots/07-services.png) **Serviços:** preço, duração, preparação, profissionais | ![Profissionais](assets/screenshots/08-team.png) **Profissionais:** expediente, bloqueios, carga |
| ![Financeiro](assets/screenshots/09-finance.png) **Financeiro:** recebimentos, estornos, a receber (lançamentos manuais na demonstração) | ![Configurações](assets/screenshots/10-settings.png) **Configurações:** empresa, expediente, feriados, exportação |
| ![Configuração inicial](assets/screenshots/11-onboarding.png) **Configuração inicial** guiada | ![Entrar](assets/screenshots/14-sign-in.png) **Entrar** (modo integrado) |

<p>
<img src="assets/screenshots/12-mobile-dashboard.png" alt="Início no celular" width="260">
&nbsp;
<img src="assets/screenshots/13-mobile-calendar.png" alt="Agenda no celular" width="260">
</p>

*Layout para celular (390 px de largura).*

## Arquitetura

![Arquitetura de alto nível](assets/architecture.svg)

Na configuração-alvo, o navegador nunca fala direto com o backend. Um gateway em Cloudflare Workers aplica as regras de rota e os limites e então encaminha a requisição ao Supabase, onde o PostgreSQL dá a palavra final sobre todas as regras.

O gateway, o banco de dados e as funções estão prontos e testados localmente. A implantação em nuvem mostrada é o **alvo** e ainda não foi feita. Detalhes (em inglês): [docs/architecture.md](docs/architecture.md).

## Tecnologias

| Camada | Tecnologias |
|---|---|
| Frontend | Aplicação de página única em JavaScript puro (sem framework), Content-Security-Policy rígida e Subresource Integrity, `supabase-js` embutido (sem CDN), build por ambiente em Python |
| Backend | Supabase: PostgreSQL (11 migrations versionadas, RLS, restrições, gatilhos, RPCs `SECURITY DEFINER`), Auth com MFA, PostgREST, Edge Functions em TypeScript |
| Gateway da API | Cloudflare Workers + Durable Objects (armazenamento SQLite), testado localmente no `workerd` via Wrangler |
| Testes | Python + Playwright (ponta a ponta em navegador real), bateria de cenários no PostgreSQL, Node test runner, validador e sanitizador de evidências |
| Ferramentas | Scripts para Windows 11 (PowerShell 7/5.1) com a Supabase CLI oficial e Docker; pilha de desenvolvimento Linux; patches com SHA-256 conferido e reversão |

## Resultados de testes verificados

Última regressão completa: **17/12/2026, versão 3.4.5**, pilha de desenvolvimento Linux. A pilha rodou PostgreSQL 16.15 com o Auth e o PostgREST oficiais do Supabase. Algumas partes foram emuladas, e cada bateria indica a sua natureza.

| Resultado | Quantidade |
|---|---|
| Aprovados | **375** |
| Reprovados | **1** (L26: limitação conhecida, documentada abaixo) |
| Não executados | **1** (N12: só pode rodar contra um projeto hospedado na nuvem) |
| **Total de verificações** | **377** |

Destaques:

- **96/96** cenários de banco, incluindo 40 sessões paralelas disputando um horário: 1 reserva e 39 recusas.
- **15/15** fluxos ponta a ponta em navegador real, direto e pelo gateway.
- **17/17** verificações ponta a ponta do gateway.
- **15/15** verificações do ciclo de vida da sessão, com latência e ordem das respostas controladas, direto e pelo gateway.

**Reprovações documentadas, mantidas de propósito:**

- **L26:** o limitador do banco não consegue contar chamadas recusadas, porque elas são desfeitas junto com a transação. A correção leva a contagem para o gateway, fora do banco. Ela passa localmente (G04) e está **pendente de validação na nuvem**.
- **L18T:** na execução do proprietário no Windows, com a pilha local oficial, o gateway de desenvolvimento respondeu HTTP 500 durante uma queda provocada. O esperado era 502, 503 ou 504. Os critérios não foram alterados.

Detalhamento completo, resultados do Windows relatados pelo proprietário e como verificar (em inglês): [docs/test-results.md](docs/test-results.md).

## Histórico do projeto

O controle de versões começa na v3.1.0 (13/12/2026). A versão atual é a **v3.4.5** (17/12/2026), depois de 11 versões marcadas. Elas cobrem a base de banco e segurança, a integração real com o Auth, as ferramentas de homologação no Windows, o gateway da API, o endurecimento do ciclo de vida da sessão e a metodologia de testes. Linha do tempo: [docs/project-history.md](docs/project-history.md).

## Situação atual e pendências

- ✅ Pronto: agenda, clientes, financeiro, equipe e papéis, planos e cotas, fluxos LGPD, auditoria, MFA, gateway da API, funções de lembrete e de webhook.
- ✅ Validado em ambientes locais (desenvolvimento Linux e execuções do proprietário no Windows 11 com a Supabase CLI oficial).
- ⏳ **Homologação em nuvem não iniciada:** projeto Supabase de homologação separado, gateway na Cloudflare, HTTPS e domínio, SMTP real, CAPTCHA e as verificações N01–N12 na nuvem.
- ⏳ Pagamentos e WhatsApp em sandbox; ensaio de backup e restauração; monitoramento; critérios para entrar em produção.
- ⏳ Ainda sem auditoria de segurança ou teste de invasão independentes.

Detalhes e critérios (em inglês): [docs/status-and-roadmap.md](docs/status-and-roadmap.md).

## Vídeo de apresentação

O roteiro cena a cena de um vídeo comercial de 3 minutos está em [docs/demo-video-script.md](docs/demo-video-script.md). *O vídeo ainda não foi gravado.*

## Uso de IA: transparência

O AgendaPro foi desenvolvido pelo proprietário com apoio substancial de um assistente de IA (Claude, da Anthropic), que escreveu a maior parte do código, dos testes e da documentação. O proprietário dirigiu o trabalho, definiu os requisitos e os critérios de aceitação, tomou as decisões e executou a homologação no Windows. O ChatGPT, da OpenAI, também apoiou o planejamento, a revisão das evidências exportadas, a investigação de problemas e o posicionamento comercial.

Todos os resultados aqui apresentados vêm de execuções reais; nenhum foi estimado ou escrito à mão. Veja [docs/ai-transparency.md](docs/ai-transparency.md).

## Aquisição e parceria

A prioridade é a **aquisição do produto e dos direitos transferíveis**. Propostas de licenciamento ou parceria podem ser avaliadas individualmente, sem compromisso prévio com a operação futura.

A avaliação técnica poderá ser organizada para interessados qualificados, após triagem, acordo de confidencialidade e definição de acesso controlado. O código-fonte e as evidências brutas não são públicos. Veja [docs/acquisition-and-partnership.md](docs/acquisition-and-partnership.md).

**Contato:** Luander2010@outlook.com · https://www.linkedin.com/in/luander-santos-17ba06260/

---

© 2026 Luander Santos. Todos os direitos reservados. O AgendaPro Enterprise é software proprietário. Este repositório não concede nenhuma licença. Veja [NOTICE.md](NOTICE.md).
