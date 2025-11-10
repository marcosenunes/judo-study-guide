# Guia de Publicação - Guia de Estudos de Judo

## Arquivos Inclusos

Este pacote contém todos os arquivos necessários para publicar seu Guia de Estudos de Judo em qualquer servidor web:

- **index.html** - Aplicativo completo compilado (360 KB)
- **assets/** - Pasta com CSS e JavaScript otimizados

## Opções de Publicação

### 1. **GitHub Pages (Recomendado - Gratuito)**

**Passo 1:** Criar um repositório no GitHub
- Acesse https://github.com/new
- Nomeie como `judo-study-guide`
- Marque "Public"
- Clique em "Create repository"

**Passo 2:** Fazer upload dos arquivos
- Clique em "Add file" → "Upload files"
- Selecione todos os arquivos da pasta `judo_export`
- Commit com mensagem "Initial commit"

**Passo 3:** Ativar GitHub Pages
- Vá para "Settings" → "Pages"
- Em "Source", selecione "Deploy from a branch"
- Escolha branch "main" e pasta "root"
- Clique em "Save"

**Resultado:** Seu site estará disponível em `https://seu-usuario.github.io/judo-study-guide`

---

### 2. **Netlify (Gratuito com opções premium)**

**Passo 1:** Criar conta
- Acesse https://netlify.com
- Clique em "Sign up"
- Autentique com GitHub, GitLab ou email

**Passo 2:** Deploy
- Clique em "Add new site" → "Deploy manually"
- Arraste a pasta `judo_export` para a área de upload
- Aguarde o deploy completar

**Resultado:** Seu site terá um URL como `https://seu-site-123456.netlify.app`

---

### 3. **Vercel (Gratuito com opções premium)**

**Passo 1:** Criar conta
- Acesse https://vercel.com
- Clique em "Sign Up"
- Autentique com GitHub

**Passo 2:** Deploy
- Clique em "Add New..." → "Project"
- Selecione "Other" → "Continue"
- Faça upload dos arquivos
- Clique em "Deploy"

**Resultado:** Seu site estará em `https://seu-projeto.vercel.app`

---

### 4. **Seu Próprio Servidor Web**

Se você tem um servidor web (Apache, Nginx, etc):

**Passo 1:** Fazer upload dos arquivos
```bash
# Via FTP/SFTP
scp -r judo_export/* usuario@seu-servidor.com:/var/www/html/
```

**Passo 2:** Configurar o servidor
- Certifique-se de que o servidor serve arquivos estáticos
- Configure o `index.html` como arquivo padrão
- Se usar subrotas, configure rewrite rules para SPA

**Resultado:** Seu site estará em `https://seu-dominio.com`

---

### 5. **Google Sites (Incorporado)**

Se você quer incorporar em um Google Site existente:

**Passo 1:** Publicar em uma das opções acima (GitHub Pages, Netlify, etc)

**Passo 2:** No Google Sites
- Clique em "Inserir" → "Incorporar código"
- Cole este código:

```html
<iframe 
  src="https://seu-url-publicada.com" 
  style="width:100%; height:1200px; border:none; border-radius:8px;" 
  allow="autoplay; encrypted-media"
  allowfullscreen>
</iframe>
```

---

## Características do Site

✅ **100 técnicas de Judo** com nomes em português e japonês
✅ **Sistema de Favoritos** com persistência no navegador
✅ **Notas Pessoais** para cada técnica favoritada
✅ **Vídeos do Google Drive** integrados para cada técnica
✅ **Design Responsivo** para mobile, tablet e desktop
✅ **Sem necessidade de backend** - funciona 100% no navegador

## Requisitos

- Navegador moderno (Chrome, Firefox, Safari, Edge)
- Conexão com internet (para carregar vídeos do Google Drive)

## Suporte

Se encontrar problemas:

1. Verifique se todos os arquivos foram copiados corretamente
2. Limpe o cache do navegador (Ctrl+Shift+Del)
3. Teste em outro navegador
4. Verifique se o `index.html` está na raiz do diretório publicado

## Próximas Melhorias

Você pode adicionar ao site:
- Campo de busca para encontrar técnicas
- Histórico de visualização
- Exportação de favoritos em PDF
- Modo offline com Service Worker

---

**Versão:** 1.0
**Data:** Novembro 2024
**Desenvolvido com:** React 19 + Tailwind CSS 4
