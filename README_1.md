# Audicon — Dashboard DRE Gerencial
**Sistema web com login + importação de Excel → Dashboard automático**

---

## Arquivos do projeto

```
index.html       → Tela de login
dashboard.html   → Dashboard principal (DRE + Balanço + Índices)
README.md        → Este guia
```

---

## PASSO 1 — Criar conta no Supabase (grátis)

1. Acesse **[supabase.com](https://supabase.com)** e clique em **"Start your project"**
2. Faça login com GitHub ou e-mail
3. Clique em **"New project"**
4. Preencha:
   - **Name:** `audicon-dashboard`
   - **Database Password:** crie uma senha forte (salve em local seguro)
   - **Region:** South America (São Paulo)
5. Aguarde ~2 minutos para o projeto ser criado

---

## PASSO 2 — Copiar as chaves do Supabase

1. No painel do Supabase, acesse **Project Settings → API**
2. Copie:
   - **Project URL** → ex: `https://xyzxyz.supabase.co`
   - **anon / public** key → string longa começando com `eyJ...`

---

## PASSO 3 — Criar a tabela no banco de dados

1. No Supabase, vá em **SQL Editor**
2. Cole e execute este SQL:

```sql
-- Tabela de dashboards salvos
CREATE TABLE dashboards (
  id            UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id       UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  empresa       TEXT NOT NULL,
  cnpj          TEXT,
  dados_dre     JSONB NOT NULL,
  criado_em     TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(user_id, empresa)
);

-- Segurança: cada usuário só vê seus próprios dados
ALTER TABLE dashboards ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Usuarios veem apenas seus dashboards"
  ON dashboards FOR ALL
  USING (auth.uid() = user_id);
```

3. Clique em **"Run"** — deve aparecer "Success"

---

## PASSO 4 — Inserir as chaves nos arquivos HTML

Abra **`index.html`** e **`dashboard.html`** em um editor de texto.

Em **ambos os arquivos**, substitua:
```javascript
const SUPABASE_URL = 'COLE_SUA_URL_AQUI';
const SUPABASE_KEY = 'COLE_SUA_ANON_KEY_AQUI';
```
pelos valores copiados no Passo 2:
```javascript
const SUPABASE_URL = 'https://xyzxyz.supabase.co';
const SUPABASE_KEY = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...';
```

---

## PASSO 5 — Criar usuários (contas de acesso)

1. No Supabase, vá em **Authentication → Users**
2. Clique em **"Add user"**
3. Preencha e-mail e senha para cada usuário
   - Ex: `clecio@audiconcontadores.com.br` / senha segura
   - Ex: `indusat@cliente.com.br` / outra senha
4. Cada usuário verá **apenas seus próprios dashboards**

---

## PASSO 6 — Publicar no GitHub Pages

1. Crie um repositório no GitHub (ex: `audicon-app`)
2. Faça upload dos 3 arquivos: `index.html`, `dashboard.html`, `README.md`
3. Vá em **Settings → Pages → Source: Deploy from branch → main / root**
4. Aguarde ~30 segundos

**URL final:** `https://seu-usuario.github.io/audicon-app/`

---

## Como usar — Importar uma DRE

1. Acesse a URL do sistema e faça login
2. Clique em **"Importar DRE (Excel)"**
3. Arraste ou selecione o arquivo `.xlsx` / `.xls` / `.csv`
4. Configure:
   - **Nome da empresa** (preenchido automaticamente)
   - **CNPJ**
   - **Aba da DRE** (auto-detectada)
   - **Coluna de Descrição** (auto-detectada)
5. Clique em **"Gerar Dashboard"**
6. O dashboard é gerado automaticamente e **salvo no Supabase**
7. Na próxima vez que entrar, o último dashboard é **restaurado automaticamente**

---

## Formato esperado da planilha DRE

O sistema tenta auto-detectar a estrutura. Funciona melhor quando:

| DESCRIÇÃO | JAN | FEV | MAR | ... |
|---|---|---|---|---|
| Venda de Mercadorias | 1.525.223 | 2.394.779 | ... | |
| PIS | -21.305 | -33.001 | ... | |
| COFINS | -98.133 | -152.008 | ... | |
| Salários | -170.265 | -162.005 | ... | |
| ... | | | | |

**Dicas:**
- Os nomes das colunas podem ser `Jan`, `Janeiro`, `01/2026` — o sistema detecta automaticamente
- A coluna de descrição pode ser qualquer coluna com texto
- Valores negativos (despesas) devem estar negativos na planilha
- Funciona com a planilha DRE Gerencial do próprio sistema (exportar do Excel gerado)

---

## Múltiplos clientes

Para ter dashboards separados por cliente:
1. Cada cliente faz login com seu próprio e-mail/senha
2. Importa sua própria DRE
3. Os dados ficam isolados — cliente A não vê dados do cliente B

Ou se você (contador) quiser gerenciar todos:
1. Use uma única conta (a sua)
2. Ao importar, coloque o nome da empresa no campo "Nome da Empresa"
3. O sistema salva um dashboard por empresa (`UNIQUE(user_id, empresa)`)
4. Importe a Indusat → salva como "Indusat"
5. Importe a NHD Foods → salva como "NHD Foods"
6. Para trocar de cliente: basta importar novamente

---

## Suporte

Desenvolvido por **Clécio Ferreira de M. Jr.** — Audicon Contadores · Uberlândia MG  
clecioferreira@audiconcontadores.com.br
