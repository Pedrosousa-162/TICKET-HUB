# Configuração do Stripe - TicketHub

## 📋 Pré-requisitos

1. Conta no Stripe (https://stripe.com)
2. Chaves de API do Stripe (Test mode)

## 🔑 Chaves de API

Você precisa obter suas chaves de API do Stripe:
- Chave SECRETA (Secret Key) - começa com `rk_test_` ou `rk_live_`
- Chave PÚBLICA (Publishable Key) - começa com `pk_test_` ou `pk_live_`

**IMPORTANTE**: Nunca compartilhe suas chaves secretas publicamente.

## 🛠️ Passo a Passo de Configuração

### 1. Obter as Chaves do Stripe

1. Acesse o [Dashboard do Stripe](https://dashboard.stripe.com)
2. Vá em **Developers** > **API Keys**
3. Copie:
   - **Publishable key** (começa com `pk_test_`)
   - **Secret key** (começa com `sk_test_` ou `rk_test_`)

### 2. Configurar Variáveis de Ambiente

Atualize o arquivo `.env.local` com suas chaves reais:

```env
# Stripe Keys
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_sua_chave_publica_aqui
STRIPE_SECRET_KEY=rk_test_sua_chave_secreta_aqui
```

### 3. Criar Tabela de Vendas no Supabase

Execute o script SQL no Supabase SQL Editor:

```bash
# Arquivo: add-sales-table.sql
```

Ou execute diretamente no Supabase:
1. Vá em **SQL Editor**
2. Copie e cole o conteúdo de `add-sales-table.sql`
3. Clique em **Run**

### 4. Configurar Webhook do Stripe (Opcional mas Recomendado)

Para receber confirmações de pagamento em tempo real:

1. No Dashboard do Stripe, vá em **Developers** > **Webhooks**
2. Clique em **Add endpoint**
3. Configure:
   - **Endpoint URL**: `https://seu-dominio.com/api/webhook`
   - **Events to listen**: Selecione `checkout.session.completed`
4. Copie o **Signing secret** (começa com `whsec_`)
5. Adicione ao `.env.local`:
   ```env
   STRIPE_WEBHOOK_SECRET=whsec_seu_secret_aqui
   ```

### 5. Testar Localmente com Stripe CLI (Opcional)

Para testar webhooks localmente:

```bash
# Instalar Stripe CLI
# Windows: scoop install stripe
# Mac: brew install stripe/stripe-cli/stripe

# Login
stripe login

# Encaminhar webhooks para localhost
stripe listen --forward-to localhost:3000/api/webhook
```

## 💳 Como Funciona

### Fluxo de Pagamento

1. **Usuário seleciona bilhetes** na página do evento
2. **Clica em "Comprar Bilhetes"**
3. **Sistema cria sessão de checkout** via `/api/checkout`
4. **Usuário é redirecionado** para página de pagamento do Stripe
5. **Preenche dados do cartão** na página segura do Stripe
6. **Stripe processa pagamento**
7. **Webhook confirma pagamento** e cria registro na tabela `sales`
8. **Usuário é redirecionado** para `/payment/success`

### Cartões de Teste (Modo Test)

Use estes números para testar:

```
Sucesso: 4242 4242 4242 4242
Falha: 4000 0000 0000 0002
3D Secure: 4000 0025 0000 3155
```

- **Data de expiração**: Qualquer data futura
- **CVC**: Qualquer 3 dígitos
- **CEP**: Qualquer código

## 📁 Arquivos Criados

### Backend (API Routes)
- `src/app/api/checkout/route.ts` - Cria sessão de checkout
- `src/app/api/webhook/route.ts` - Recebe confirmações de pagamento

### Frontend
- `src/lib/stripe.ts` - Utilitário do Stripe
- `src/app/payment/success/page.tsx` - Página de sucesso
- `src/components/SalesHistory.tsx` - Componente de histórico de vendas

### Database
- `add-sales-table.sql` - Schema da tabela de vendas

### Configuração
- `.env.local` - Variáveis de ambiente

## 🔒 Segurança

- ✅ Chave secreta armazenada em variável de ambiente
- ✅ Validação de webhook signature
- ✅ RLS policies no Supabase
- ✅ Checkout seguro via Stripe Checkout
- ✅ PCI compliance automático (Stripe gerencia cartões)

## 📊 Monitoramento

Acesse o Dashboard do Stripe para:
- Ver todas as transações
- Gerenciar reembolsos
- Exportar relatórios
- Configurar notificações

## 🚀 Próximos Passos

1. [ ] Execute o script SQL no Supabase
2. [ ] Obtenha a chave Publishable do Stripe
3. [ ] Atualize o `.env.local`
4. [ ] Reinicie o servidor: `npm run dev`
5. [ ] Teste uma compra com cartão de teste
6. [ ] Configure webhook para produção

## ⚠️ Importante para Produção

Quando for para produção:
1. Mude para chaves de produção (começam com `pk_live_` e `sk_live_`)
2. Configure webhook em produção
3. Ative verificação 3D Secure
4. Configure políticas de reembolso
5. Teste completamente antes de lançar

## 📞 Suporte

- Documentação Stripe: https://stripe.com/docs
- Dashboard: https://dashboard.stripe.com
- Status: https://status.stripe.com
