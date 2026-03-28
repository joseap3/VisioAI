# 🔮 VisioAI — Ver é Entender

**PWA Instalável** | Assistente Visual Inteligente com IA

---

## 🚀 Como Usar

### 1. Pré-requisito: API Key Anthropic
- Acesse **console.anthropic.com**
- Crie uma conta e gere uma API Key
- No app, toque em 🔑 e insira sua chave

### 2. Instalar como PWA
- **Android (Chrome)**: Menu ⋮ → "Adicionar à tela inicial"
- **iPhone (Safari)**: Compartilhar → "Adicionar à Tela de Início"
- **PC (Chrome/Edge)**: Ícone de instalação na barra de endereço

### 3. Hospedar o App
Para usar com câmera, o app precisa ser servido em HTTPS.

**Opção A — GitHub Pages (gratuito)**:
1. Crie um repositório público no GitHub
2. Faça upload dos 3 arquivos: `index.html`, `manifest.json`, `sw.js`
3. Vá em Settings → Pages → Ativar
4. Acesse `https://seuusuario.github.io/repositorio`

**Opção B — Netlify (gratuito)**:
1. Acesse netlify.com
2. Arraste a pasta com os 3 arquivos
3. Pronto! URL gerada automaticamente

**Opção C — Local com Python**:
```bash
python3 -m http.server 8080
# Acesse http://localhost:8080
```

---

## ✨ Funcionalidades

| Feature | Descrição |
|---------|-----------|
| 📷 **Câmera + IA** | Fotografa e analisa qualquer coisa com Claude AI |
| 🔍 **Modo Análise** | Identifica objetos, lugares, textos, situações |
| 🌐 **Tradução Visual** | Traduz texto em fotos em tempo real |
| 📊 **QR/Códigos** | Lê QR codes, códigos de barras, ISBN |
| 🧮 **Matemática** | Resolve equações e problemas fotografados |
| 🎤 **Voz** | Comandos e perguntas por voz |
| 🔊 **TTS** | Leitura em voz alta de qualquer resultado |
| 🌐 **Tradução de Texto** | Traduz entre 11 idiomas |
| 🔍 **Busca Inteligente** | 4 modos: Geral, Explicar, Código, Comparar |
| 📚 **Histórico** | Salva tudo com edição e exclusão |
| ⚡ **Tempo Real** | Análise contínua da câmera (opcional) |
| 💾 **Offline** | Funciona sem internet (exceto IA) |

---

## 🗂️ Arquivos

```
visioai/
├── index.html    → App principal (tudo em 1 arquivo)
├── manifest.json → Configuração PWA
└── sw.js         → Service Worker (offline/cache)
```

---

## 🔒 Privacidade

- A API Key é salva **apenas no seu dispositivo** (localStorage)
- As imagens são enviadas diretamente para a API Anthropic
- Nenhum dado é armazenado em servidores externos

---

Feito com ❤️ e 🔮 Claude AI
