# Portal do Aluno — Plano de desenvolvimento e implantação

Base: `Portal_do_Aluno — Especificação técnica do MVP` (24/11/2026).
Prazo: 10 dias úteis (8 etapas + 2 de folga). Piloto: 2 alunas.

## 0. Correções na especificação (aplicar antes de codar)

| # | Problema | Impacto | Correção |
|---|---|---|---|
| 1 | Link mágico usa `#access_token=…` no hash; **HashRouter também usa o hash** | Login quebra | Modelos de e-mail com `{{ .SiteURL }}?token_hash={{ .TokenHash }}&type=magiclink` (e `type=invite`). Front chama `supabase.auth.verifyOtp({ token_hash, type })` antes de montar o router. Funciona entre dispositivos e com convite gerado no servidor (PKCE não funciona para convite). |
| 2 | Scanners de e-mail (Outlook/antivírus) "clicam" o link e queimam o token | Aluno recebe "link expirado" | Tela `/confirmar` com botão "Entrar" que só então chama `verifyOtp`. |
| 3 | SMTP padrão do Supabase só envia para membros da equipe da org, ~2/h | **Convite não chega à aluna** | SMTP próprio é obrigatório. Resend exige domínio verificado → registrar domínio (~R$ 40/ano `.com.br`) ou Brevo com remetente verificado. Bloqueante da etapa 1. |
| 4 | Signup desligado + `shouldCreateUser:false` impede criar a conta do professor "pelo link mágico" | Professor não entra | Criar via Dashboard → Authentication → *Invite user*; depois `update perfis set papel='professor'`. |
| 5 | GitHub Pages grátis exige repo **público**; artefatos de Actions de repo público são baixáveis por qualquer usuário logado | Backup vaza dados pessoais (LGPD) | Criptografar o dump com `age` (chave pública no repo, privada só com você) antes do upload, ou enviar para Drive. Nunca subir dump em claro. |
| 6 | `supabase db dump` sem flags = só esquema | Backup sem dados | Rodar `--schema public` + `--data-only` + `--role-only` (3 arquivos). |
| 7 | `proxima_revisao default current_date` (UTC) e consulta "cartões de hoje" com `current_date` | Cartões viram às 21h | Mover `hoje_sp()` para a migração 001; default `hoje_sp()`; criar RPC `cartoes_hoje(p_limite int)` usada pelo front. |
| 8 | `unique (aluno_id, termo)` é sensível a maiúsculas/espaços | "Deadline" e "deadline " duplicam | Coluna `termo_chave text generated always as (lower(btrim(termo))) stored`; `unique (aluno_id, termo_chave)`; `upsert(…, { onConflict: 'aluno_id,termo_chave', ignoreDuplicates: true })`. |
| 9 | `inviteUserByEmail` falha se o usuário já existe | "Reenviar convite" quebra | Na Edge Function: se já existe → `generateLink({ type: 'magiclink' })` ou responder 409 com mensagem clara. |
| 10 | Aluno menor: convite vai ao e-mail do responsável, mas o login usa `alunos.email` | Ambiguidade | Regra: se `menor_de_idade`, `alunos.email` = e-mail do responsável. Validar no formulário. |
| 11 | Funções `security definer` ficam expostas por RPC a `anon` | Advisor reclama | `revoke execute … from public, anon` em `aceitar_termo`, `eh_professor`, `meu_aluno_id`; `grant … to authenticated`. |
| 12 | Apagar material/aluno não apaga o objeto no Storage | Arquivos órfãos, LGPD | Front remove o objeto ao apagar material; botão "Excluir aluno" remove a pasta `{aluno_id}/` antes do `delete`. |
| 13 | CORS da Edge Function sem `Access-Control-Allow-Methods` | Preflight pode falhar | Adicionar `'Access-Control-Allow-Methods': 'POST, OPTIONS'`. |
| 14 | Plano grátis: máx. 2 projetos ativos por org (LIMS já ocupa 1) | Sem margem para staging | Usar o 2º slot para produção; testar local com `supabase start` (Docker). |
| 15 | Projetos novos usam chaves `sb_publishable_…`/`sb_secret_…` | Nomes de env divergem | `.env`: `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY`. Conferir nome do segredo de serviço na Edge Function. |
| 16 | `registrar_revisao(…, p_nota smallint)` | Resolução de sobrecarga no PostgREST | Usar `int` com `check`. |

## 1. Repositório e ambientes

- Repo novo **`tranchop/portal-aluno`** (público, exigência do Pages grátis). Nenhum dado real nem `.env` no repo; `gitleaks` no CI.
- Ambientes:
  - **Local**: `supabase start` + `vite dev`. Migrações e testes de RLS rodam aqui.
  - **Produção**: projeto Supabase `sa-east-1` + GitHub Pages `https://tranchop.github.io/portal-aluno/`.
- Segredos do GitHub Actions: `SUPABASE_ACCESS_TOKEN`, `SUPABASE_PROJECT_REF`, `SUPABASE_DB_PASSWORD`, `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY`, `BACKUP_AGE_RECIPIENT`.
- Segredos da Edge Function (`supabase secrets set`): `SITE_URL`.
- Branches: `main` = produção; trabalho em `feat/*` com PR.

## 2. Pipelines (GitHub Actions)

| Workflow | Gatilho | Passos |
|---|---|---|
| `ci.yml` | PR | `npm ci` → `tsc --noEmit` → `eslint` → `vitest` → `supabase start` → `supabase db reset` → testes de RLS (pgTAP) |
| `deploy.yml` | push `main` | build Vite (`base: '/portal-aluno/'`) → `actions/deploy-pages` |
| `db.yml` | push `main` com mudança em `supabase/` | `supabase db push` + `supabase functions deploy convidar-aluno` (environment `production` com aprovação manual) |
| `backup.yml` | cron semanal (dom 03:17 UTC) + manual | `supabase db dump` ×3 → `age -r` → upload artefato (retenção 30 dias). Mantém o projeto ativo. |

## 3. Etapas (1 dia cada)

Cada etapa fecha com PR mergeado e item testável.

### E1 — Fundação Supabase
- Registrar domínio + SMTP (Resend/Brevo); SPF/DKIM.
- Criar projeto `sa-east-1`. Auth: Site URL, Redirect URLs, signup off, modelos PT-BR com `token_hash` (#1).
- Migrações: `001_tabelas` (com #7, #8), `002_politicas` (com #11), `003_arquivos`, `004_revisao` (com #16, `cartoes_hoje`).
- Testes pgTAP de RLS (critérios de aceite 1–4) rodando local.
- Conta do professor (#4). Security Advisor limpo.
- **Pronto quando**: `supabase db reset` + pgTAP verdes; e-mail de teste chega a um Gmail externo.

### E2 — Esqueleto do front
- Vite + React + TS, HashRouter, `lib/supabase.ts`, tipos gerados.
- `/entrar`, `/confirmar` (#1, #2), `SessaoProvider`, `GuardaRota` (sem sessão → `/entrar`; aluno sem aceite → `/termo`; aluno em `/prof` → `/inicio`).
- `tokens.css` mobile-first, claro/escuro.
- `deploy.yml` publicando.
- **Pronto quando**: professor faz login no Pages pelo celular.

### E3 — Alunos (professor)
- `/prof/alunos` (lista + status: pendente/ativo/termo aceito), formulário novo/editar (#10), aba Perfil pedagógico.
- Edge Function `convidar-aluno` (#9, #13) + deploy.
- **Pronto quando**: convite ao e-mail `+a` chega, login cria vínculo `usuario_id`.

### E4 — Aulas (professor)
- `/prof/aulas/nova`, `/prof/aulas/:id` (status, tema, resumo, `notas_aula`, retomar).
- `/prof` painel: próximos 7 dias, sem aula há 14 dias.

### E5 — Materiais
- Link (colar URL) e upload ≤ 20 MB em `{aluno_id}/{aula_id}/{data}-{nome}` (normalizar nome: sem acento/espaço).
- `ListaMateriais` com `createSignedUrl(…, 3600)`; remoção apaga objeto (#12).

### E6 — Vocabulário (professor)
- `ImportarVocab`: parser `termo ; significado ; exemplo`, prévia marcando duplicados (consulta por `termo_chave`), upsert (#8).
- Aba Vocabulário na ficha (repetições, intervalo, facilidade, próxima revisão).
- Testes unitários do parser (linhas vazias, `;` faltando, espaços).

### E7 — Área do aluno
- `/termo` (texto LGPD final, cita `sa-east-1`), `/inicio`, `/aulas`, `/aulas/:id`, `/vocabulario` (busca + filtro).
- `/revisar`: fila de até 20 via `cartoes_hoje`; "Errei" volta ao fim só na tela; `rpc('registrar_revisao')`.
- Painel do professor: "não revisa há 7 dias".

### E8 — Validação e piloto
- Rodar a tabela de critérios de aceite inteira com contas `+a`/`+b` (registrar resultado em `docs/aceite.md`).
- Teste em 360 px (Playwright, viewport 360×740) em todas as telas do aluno.
- `backup.yml` executado e restauração testada em local (`psql < dump`).
- Cadastrar Camilla e Rebeka, enviar convites, acompanhar 1º acesso.

### E9–E10 — Folga
Bugs do piloto, ajustes de texto, desempenho em 3G.

## 4. Testes

| Camada | Ferramenta | Cobre |
|---|---|---|
| Banco/RLS | pgTAP via `supabase test db` | Isolamento aluno A×B, tabelas privadas vazias, `registrar_revisao` (erro de dono, sequência 1/3/8, Errei, limites de facilidade), trigger de vínculo, check de materiais |
| Storage | script Node com 2 sessões | A não abre arquivo de B |
| Edge Function | `deno test` + chamada real | 403 para aluno, 409 reenvio |
| Front | Vitest | parser de vocabulário, fila de revisão, guarda de rota |
| E2E | Playwright (local) | login por `token_hash` (Inbucket do `supabase start`), fluxo de revisão, 360 px |

## 5. Checklist de go-live

- [ ] SMTP próprio entregando em Gmail/Outlook (fora do spam)
- [ ] Signup desligado; e-mail não convidado não cria conta
- [ ] Security Advisor e Performance Advisor sem alertas
- [ ] Bucket `materiais` privado
- [ ] Nenhuma chave secreta no bundle (`grep sb_secret dist/` vazio)
- [ ] Termo LGPD revisado; canal para pedido de exclusão definido
- [ ] Backup criptografado gerado e restaurado uma vez
- [ ] Critérios de aceite 10/10

## 6. Operação pós-implantação

- Semanal: conferir execução do `backup.yml`.
- A cada migração: Advisor + pgTAP no CI.
- Consumo: Dashboard → Usage (alvo < 50% de 500 MB / 1 GB). Áudio > 5 MB → link do Drive.
- Incidente de dados: revogar sessões (`auth.admin.signOut`), rotacionar chaves, avisar alunos (LGPD art. 48).

## 7. Decisões pendentes (suas)

1. Domínio/SMTP: comprar domínio (Resend) ou Brevo com Gmail como remetente?
2. Estilo: CSS com variáveis (recomendado, menos dependências) ou Tailwind?
3. Criar o repo `tranchop/portal-aluno` agora? (esta sessão só tem acesso a `tranchop/tranchop`; após criado, eu anexo e começo a E1/E2.)
