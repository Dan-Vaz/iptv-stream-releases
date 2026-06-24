# 📺 IPTV Stream — App Android

Player IPTV para Android com Xtream Codes API.

---

## 🚀 Como instalar do zero (passo a passo para iniciantes)

### Passo 1 — Instale o Android Studio

1. Acesse: **https://developer.android.com/studio**
2. Clique em "Download Android Studio"
3. Instale normalmente (Next → Next → Finish)
4. Na primeira abertura, aceite os padrões e aguarde o download do SDK (~2 GB)

---

### Passo 2 — Abra o projeto

1. Abra o Android Studio
2. Na tela inicial, clique em **"Open"** (ou File → Open)
3. Navegue até a pasta **`iptv-android`** (esta pasta)
4. Clique em **OK**

---

### Passo 3 — Sincronize o Gradle

Ao abrir o projeto pela primeira vez, o Android Studio vai pedir para sincronizar:

- Clique em **"Sync Now"** no aviso amarelo no topo
- Aguarde ~2-5 minutos (baixa as dependências)
- Quando aparecer **"BUILD SUCCESSFUL"** no rodapé, está pronto!

> 💡 Precisa de internet na primeira vez. Nas próximas, funciona offline.

---

### Passo 4 — Execute no seu celular ou emulador

#### Opção A: No seu celular (recomendado)

1. No celular, vá em **Configurações → Sobre o telefone**
2. Toque **7 vezes** em "Número da versão" (ativa o modo desenvolvedor)
3. Volte em **Configurações → Opções do desenvolvedor**
4. Ative **"Depuração USB"**
5. Conecte o cabo USB no computador
6. Aceite a pergunta de autorização no celular
7. No Android Studio, seu dispositivo aparece no topo (ex: "Pixel 6")
8. Clique em **▶ Run** (ou Shift+F10)

#### Opção B: Emulador (sem celular)

1. No Android Studio, clique em **Device Manager** (ícone de celular no lado direito)
2. Clique em **"Create Virtual Device"**
3. Escolha **Pixel 6** → **Next**
4. Escolha a versão **API 33** → Next → Finish
5. Clique no ▶ para iniciar o emulador
6. Depois clique em **▶ Run** no Android Studio

---

### Passo 5 — Use o app

1. Na tela de login, preencha:
   - **Endereço**: `http://seuservidor.com:8080`
   - **Usuário**: seu login IPTV
   - **Senha**: sua senha IPTV
2. Toque em **Entrar**
3. Aguarde carregar os canais (~5 segundos)
4. Toque em qualquer canal para assistir!

---

## ✅ Funcionalidades

| Recurso | Status |
|---|---|
| Login com Xtream Codes | ✅ |
| Categorias de canais | ✅ |
| Grade de canais com logos | ✅ |
| Player HLS (ExoPlayer) | ✅ |
| Tela cheia (landscape) | ✅ |
| Picture-in-Picture (PiP) | ✅ Android 8+ |
| Favoritos | ✅ |
| Busca de canais | ✅ |
| Reconexão automática | ✅ |

---

## 🔧 Estrutura do projeto

```
iptv-android/
├── app/src/main/java/com/iptvstream/app/
│   ├── api/
│   │   └── XtreamApiService.kt    ← Chamadas HTTP ao servidor IPTV
│   ├── model/
│   │   └── XtreamModels.kt        ← Estrutura de dados (Channel, Category...)
│   ├── ui/
│   │   ├── LoginActivity.kt       ← Tela de login
│   │   ├── MainActivity.kt        ← Lista de canais + categorias
│   │   └── PlayerActivity.kt      ← Player de vídeo com PiP
│   └── util/
│       └── Prefs.kt               ← Salvar credenciais e favoritos
└── app/src/main/res/
    ├── layout/                    ← Telas (XML)
    ├── values/                    ← Cores, textos, estilos
    └── drawable/                  ← Ícones e formas
```

---

## ❓ Problemas comuns

**"Sync failed" ao abrir:**
- Verifique sua conexão com a internet
- File → Invalidate Caches → Restart

**App instala mas não carrega canais:**
- Verifique se o endereço começa com `http://` ou `https://`
- Teste o servidor no navegador: `http://servidor:porta/player_api.php?username=USER&password=PASS`

**Tela preta no player:**
- Alguns servidores bloqueiam conexões fora do app oficial
- Tente outro canal ou verifique com seu fornecedor IPTV

**"INSTALL_FAILED_VERSION_DOWNGRADE":**
- Desinstale a versão anterior do app no celular

---

## 📋 Requisitos mínimos

- Android 5.0+ (API 21)
- Android Studio Hedgehog 2023.1.1+
- Java 17+ (incluído no Android Studio)
- Conexão com internet para baixar dependências (primeira vez)

