# 🧠 Herdeiros do Einstein

Uma plataforma educacional interativa baseada em gamificação para aprendizado de matemática, construída 100% em **HTML + CSS + JavaScript (frontend puro)**.

> Inspirado em apps como Duolingo e Kahoot, com foco em experiência, retenção e progressão inteligente do usuário.

---

## 🚀 Visão do Projeto

O **Herdeiros do Einstein** é um mini SaaS educacional que transforma exercícios matemáticos em uma experiência envolvente, com:

* Sistema de níveis
* Progressão por trilha
* Feedback instantâneo
* Ranking global
* Power-ups estratégicos

Tudo isso **sem backend real**, utilizando:

* `localStorage`
* Simulação de API (`fetch`)
* Arquitetura modular em JS

---

## 🎮 Funcionalidades

### 🧩 Core Gameplay

* Geração dinâmica de questões (adição, subtração, multiplicação, divisão)
* Sistema de tempo por pergunta
* Feedback visual e sonoro
* Sistema de vidas ❤️

### 📈 Progressão

* Sistema de níveis com dificuldade crescente
* Trilha visual de evolução
* Meta de acertos por fase
* Desbloqueio de novos desafios

### ⚡ Power-ups

* 🧊 +Tempo (adiciona segundos)
* 🪄 50/50 (remove alternativas erradas)

### 🏆 Ranking

* Ranking local por nível
* Persistência via `localStorage`
* Atualização em tempo real

### 💾 Persistência

* Salvamento automático do progresso
* Recuperação de sessão
* Nome do jogador persistente

### 🔊 Experiência (UX)

* Sons de acerto/erro
* Vibração (mobile)
* Confete ao subir de nível 🎉
* Animações fluidas

### 🔥 Sistema Diário

* Streak de dias consecutivos
* Incentivo de consistência

---

## 🧠 Arquitetura

O projeto segue um padrão modular:

```
UI (Renderização)
│
├── GameRunner (Lógica principal)
├── ChronosSys (Timer)
├── DatabaseMemory (Ranking local)
├── SaveSystem (Persistência)
├── GlobalAPI (Simulação de backend)
└── State (Estado global)
```

---

## 🛠️ Tecnologias Utilizadas

* HTML5
* CSS3 (design system próprio)
* JavaScript Vanilla (ES6+)
* LocalStorage (persistência)
* Fetch API (simulação SaaS)
* Web Audio API (efeitos sonoros)

---

## 📦 Como rodar o projeto

1. Baixe o arquivo `.html`
2. Abra no navegador:

```bash
duplo clique no arquivo
```

ou

```bash
arraste para o navegador
```

> Não precisa instalar nada. Zero dependências.

---

## 🌐 Simulação de API

O projeto utiliza:

```js
https://jsonplaceholder.typicode.com/posts
```

Para simular envio de dados como se fosse um backend real.

---

## 💡 Diferenciais Técnicos

* Arquitetura organizada mesmo sendo frontend puro
* Simulação de SaaS sem backend
* UX comparável a apps reais
* Código escalável para migração futura (React / API real)

---

## 🚧 Possíveis Evoluções

* 🔐 Login real (Firebase Auth)
* ☁️ Banco real (Firestore / Supabase)
* 👨‍🏫 Dashboard de professores
* 👥 Multiplayer em tempo real
* 🤖 IA gerando exercícios personalizados
* 📱 Transformar em PWA / App mobile

---

## 📊 Possível Uso Comercial

Esse projeto pode ser evoluído para:

* Plataforma educacional (B2C)
* Ferramenta para escolas (B2B)
* Produto SaaS com assinatura
* Aplicativo mobile educacional

---

## 👨‍💻 Autor

Desenvolvido por **Raphael Freitas**

---

## 📄 Licença

Uso livre para estudo e evolução.

---

## ⭐ Considerações Finais

Esse projeto demonstra:

* Capacidade de construção de produto
* Pensamento de UX/UI
* Lógica de sistemas complexos
* Organização de código

> Não é apenas um "jogo" — é uma base de produto digital.

---
