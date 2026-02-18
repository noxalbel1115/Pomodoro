# Foco — Timer de Estudo

App pomodoro pessoal com controle por projeto, relatórios e sons ambiente.  
Funciona como PWA instalável no Android (e iOS via Safari).

## Funcionalidades

- ⏱ Timer 25/5 configurável + modo cronômetro livre
- 📁 Projetos com cor personalizada
- ✅ Tarefa por sessão + estimativa de pomodoros
- 📝 Nota pós-sessão (onde parei / próximo passo)
- 📊 Relatórios: horas por projeto, pizza, heatmap anual, histórico
- 🎯 Meta diária + streak de dias consecutivos
- 🔔 Lembrete diário configurável
- 🎵 Sons ambiente (chuva, café, biblioteca, ruído branco)
- 💾 Dados persistentes no dispositivo
- 📤 Exportação CSV

---

## Instalar no Android via GitHub Pages

### 1. Criar repositório no GitHub

1. Acesse [github.com](https://github.com) e faça login  
2. Clique em **New repository**  
3. Nome sugerido: `foco`  
4. Marque **Public**  
5. Clique em **Create repository**

### 2. Fazer upload dos arquivos

No repositório criado, clique em **Add file → Upload files** e envie:
- `index.html`
- `manifest.json`
- `sw.js`

Depois clique em **Commit changes**.

### 3. Ativar GitHub Pages

1. Vá em **Settings** do repositório  
2. Menu lateral: **Pages**  
3. Em *Source*, selecione **Deploy from a branch**  
4. Branch: **main** / pasta: **/ (root)**  
5. Clique **Save**

Aguarde ~1 minuto. Sua URL será:  
`https://SEU_USUARIO.github.io/foco/`

### 4. Instalar no Android

1. Abra a URL acima no **Chrome para Android**  
2. Toque no menu (⋮) → **Adicionar à tela inicial**  
3. Confirme

O app abrirá em tela cheia, sem barra de navegador, como um app nativo.  
Funciona **offline** após o primeiro carregamento.

---

## Instalar no iOS (Safari)

1. Abra a URL no Safari  
2. Toque no botão de compartilhar (□↑)  
3. **Adicionar à Tela de Início**

---

## Desenvolvimento local

Basta abrir `index.html` diretamente no navegador.  
Para testar o service worker, use um servidor local:

```bash
npx serve .
# ou
python3 -m http.server 8080
```

---

## Dados

Todos os dados ficam armazenados localmente no dispositivo (`localStorage`).  
Nada é enviado para nenhum servidor.

Use **Relatórios → exportar CSV** para fazer backup.
