# 🛒 Sistema de Requisições de Compras - Madville

Sistema web completo para gestão de solicitações de compras, com formulário público e painel administrativo restrito.

![Status](https://img.shields.io/badge/status-active-success)
![Version](https://img.shields.io/badge/version-2.0-blue)

---

## 📋 Índice

- [Visão Geral](#-visão-geral)
- [Funcionalidades](#-funcionalidades)
- [Tecnologias](#-tecnologias-utilizadas)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Instalação](#-instalação-e-configuração)
- [Uso](#-guia-de-uso)
- [Deploy](#-deploy)
- [Troubleshooting](#-troubleshooting)

---

## 🎯 Visão Geral

Sistema desenvolvido para centralizar e agilizar o processo de requisições de compras na Madville.

### Fluxo Completo

1. **Solicitante** preenche formulário público (sem login)
2. Requisição é gravada no banco de dados
3. Notificação automática enviada ao solicitante
4. **Admin** visualiza no painel e pode:
   - Colocar em análise
   - Aprovar
   - Rejeitar
5. **Comprador** marca como "Comprado" quando finalizado
6. Solicitante recebe notificação de cada mudança

---

## ✨ Funcionalidades

### 📝 Formulário Público (sem login)
- ✅ Preenchimento simples e intuitivo
- ✅ Validação em tempo real
- ✅ Upload de arquivos (PDF, JPG, PNG)
- ✅ Protocolo de acompanhamento gerado automaticamente
- ✅ Totalmente responsivo

### 🔐 Painel Administrativo (com login)
- ✅ Dashboard com estatísticas em tempo real
- ✅ Filtros avançados (status, prioridade, busca)
- ✅ Gerenciamento de status das requisições
- ✅ Histórico completo de alterações
- ✅ Controle de acesso por roles (Admin, Comprador)

### 🔔 Sistema de Notificações (em desenvolvimento)
- 📧 Email automático ao criar requisição
- 📧 Notificação a cada mudança de status
- 📱 Suporte para WhatsApp (via Twilio)

---

## 🚀 Tecnologias Utilizadas

### Frontend
- **HTML5** - Estrutura
- **TailwindCSS** - Estilização (via CDN)
- **JavaScript Vanilla** - Lógica

### Backend/Database
- **Supabase** - Backend completo (Auth, Database, Storage, Realtime)
- **PostgreSQL** - Banco de dados (via Supabase)

### Hospedagem
- **Vercel** ou **Netlify** (recomendado)
- **GitHub Pages** (alternativa)

---

## 📁 Estrutura do Projeto

```
requisicoes-madville/
│
├── index.html              # Landing page
├── formulario.html         # Formulário público ⭐
├── login.html              # Página de login
├── painel.html            # Dashboard administrativo ⭐
│
├── js/
│   ├── config.js          # Configurações centralizadas ⚙️
│   ├── auth.js            # Sistema de autenticação
│   └── utils.js           # Funções utilitárias
│
├── assets/
│   └── logo.png           # Logo da empresa
│
├── .gitignore             # Arquivos ignorados
└── README.md              # Este arquivo
```

---

## ⚙️ Instalação e Configuração

### Passo 1: Criar Projeto no Supabase

1. Acesse [supabase.com](https://supabase.com) e crie uma conta
2. Clique em **"New Project"**
3. Preencha:
   - **Nome**: `madville-requisicoes`
   - **Database Password**: (anote em local seguro)
   - **Region**: South America (São Paulo)
4. Aguarde a criação (2-3 minutos)

### Passo 2: Configurar Banco de Dados

1. No Supabase Dashboard, vá em **SQL Editor**
2. Copie o conteúdo do schema SQL (fornecido anteriormente)
3. Cole no editor e clique em **RUN**
4. Verifique se todas as tabelas foram criadas em **Table Editor**

### Passo 3: Configurar Storage

1. Vá em **Storage** no menu lateral
2. Clique em **"Create a new bucket"**
3. Configure:
   - **Name**: `requisicoes-arquivos`
   - **Public**: ✅ Sim
4. Clique em **Create Bucket**

### Passo 4: Criar Usuário Admin

1. Vá em **Authentication > Users**
2. Clique em **"Add User"**
3. Preencha:
   - **Email**: `admin@madville.com`
   - **Password**: (senha forte)
   - **Auto Confirm User**: ✅ Sim
4. **Copie o User UID** (você vai precisar)
5. Volte para **SQL Editor** e execute:

```sql
INSERT INTO usuarios (auth_uid, name, email, tipo)
VALUES (
    'SEU-USER-UID-AQUI',
    'Administrador',
    'admin@madville.com',
    'admin'
);
```

### Passo 5: Configurar o Projeto Local

1. Clone ou baixe este repositório:

```bash
git clone https://github.com/seu-usuario/requisicoes-madville.git
cd requisicoes-madville
```

2. Abra o arquivo `js/config.js`
3. No Supabase Dashboard, vá em **Settings > API**
4. Copie suas credenciais:
   - **Project URL**
   - **anon/public key**
5. Substitua no arquivo `js/config.js`:

```javascript
const CONFIG = {
  SUPABASE_URL: 'https://seu-projeto.supabase.co',
  SUPABASE_ANON_KEY: 'sua-anon-key-super-longa-aqui',
  // ...
};
```

6. Salve o arquivo

### Passo 6: Testar Localmente

1. Abra um terminal na pasta do projeto
2. Inicie um servidor HTTP local:

**Opção 1 - Python:**
```bash
python -m http.server 8000
```

**Opção 2 - Node.js (npx):**
```bash
npx serve
```

**Opção 3 - VS Code:**
- Instale a extensão "Live Server"
- Clique direito em `index.html` → Open with Live Server

3. Acesse:
   - **Home**: `http://localhost:8000`
   - **Formulário**: `http://localhost:8000/formulario.html`
   - **Login**: `http://localhost:8000/login.html`

4. Teste:
   - Preencha e envie uma requisição
   - Faça login com `admin@madville.com`
   - Veja a requisição no painel

---

## 📖 Guia de Uso

### Para Solicitantes

1. Acesse o link do formulário público
2. Preencha todos os campos obrigatórios (marcados com *)
3. Selecione a prioridade adequada
4. Anexe orçamento ou especificação (opcional)
5. Clique em **"Enviar Requisição"**
6. Guarde o número do protocolo
7. Aguarde email de confirmação

### Para Administradores

1. Acesse `/login.html`
2. Faça login com suas credenciais
3. No painel, você verá todas as requisições
4. Use os filtros para encontrar específicas
5. Clique em **"Ver Detalhes"** para abrir uma requisição
6. Ações disponíveis:
   - **Pendente** → Colocar em Análise / Aprovar / Rejeitar
   - **Em Análise** → Aprovar / Rejeitar
   - **Aprovado** → Iniciar Cotação

### Para Compradores

1. Faça login normalmente
2. Filtre por status **"Aprovado"**
3. Realize a compra
4. No painel, marque como **"Comprado"**
5. Informe o valor total (opcional)

---

## 🌐 Deploy em Produção

### Opção 1: Vercel (Recomendado)

1. Crie conta em [vercel.com](https://vercel.com)
2. Clique em **"New Project"**
3. Conecte seu repositório GitHub
4. Configure:
   - **Framework Preset**: Other
   - **Root Directory**: `./`
5. Clique em **Deploy**
6. Aguarde o build
7. Seu site estará em `seu-projeto.vercel.app`

### Opção 2: Netlify

1. Crie conta em [netlify.com](https://netlify.com)
2. Arraste a pasta do projeto para o dashboard
3. Configure redirects (crie arquivo `_redirects`):
```
/*    /index.html   200
```
4. Deploy automático

### Opção 3: GitHub Pages

1. Vá em **Settings** do repositório
2. **Pages** → Source: Deploy from branch
3. Branch: `main`, Folder: `/` (root)
4. Salve e aguarde
5. Acesse em `seu-usuario.github.io/requisicoes-madville`

---

## 🐛 Troubleshooting

### Erro: "Credenciais inválidas"
✅ Verifique se copiou corretamente `SUPABASE_URL` e `ANON_KEY`  
✅ Confirme que o usuário foi criado no Auth

### Erro: "Perfil não encontrado"
✅ Execute o `INSERT` na tabela `usuarios` com o `auth_uid` correto  
✅ Verifique se o email no Auth é o mesmo da tabela

### Formulário não envia
✅ Abra Console (F12) e veja erros  
✅ Verifique as RLS policies no Supabase  
✅ Confirme que o bucket de storage foi criado

### Painel não carrega requisições
✅ Verifique se o usuário tem role 'admin' ou 'comprador'  
✅ Confirme que as policies estão corretas  
✅ Veja logs no Console (F12)

### Upload de arquivo falha
✅ Tamanho máximo: 5MB  
✅ Formatos permitidos: PDF, JPG, PNG  
✅ Bucket deve ser público

---

## 📞 Suporte

### Documentação Oficial
- [Supabase Docs](https://supabase.com/docs)
- [TailwindCSS](https://tailwindcss.com/docs)

### Contato
- **Email**: suporte@madville.com
- **WhatsApp**: [+55 47 97624021](https://wa.me/554797624021)
- **GitHub Issues**: Abra uma issue no repositório

---

## 📝 Licença

© 2025 Madville - Todos os direitos reservados.  
Sistema de uso interno.

---

## 🎉 Próximos Passos

Agora que o sistema está funcionando, você pode:

- ✅ Personalizar cores e logo da empresa
- ✅ Adicionar mais campos ao formulário
- ✅ Implementar notificações por email/WhatsApp
- ✅ Criar dashboard com gráficos
- ✅ Integrar com APIs de fornecedores
- ✅ Adicionar sistema de aprovação multi-nível
- ✅ Exportar relatórios em PDF/Excel

---

**Desenvolvido com ❤️ para Madville**
