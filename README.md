# starbela
Primeiro projeto teste de app web para serviço de agendamento de salão de beleza Star Bela
# ✦ Salão Star Bela — App de Agendamento Online

> **Projeto demo** criado para apresentação à Thalua Said.  
> Versão: `1.0.0-demo` · Tecnologia: HTML + CSS + JavaScript puro

---

## 📖 O que é este projeto?

É um aplicativo simples de **agendamento de horários para salão de beleza**, que roda direto no navegador — sem precisar instalar nada, sem servidor, sem banco de dados.

O cliente acessa a página, escolhe o serviço, a data e o horário, preenche os dados e recebe a confirmação na tela.

---

## 🚀 Como usar (abrir o app)

1. Localize o arquivo **`app.html`** na pasta do projeto
2. Dê dois cliques nele
3. Ele abrirá automaticamente no seu navegador (Chrome, Edge, Firefox, etc.)
4. Pronto — o app já está funcionando!

> Não precisa de internet para rodar (apenas as fontes visuais dependem de conexão)

---

## 🗂️ Estrutura de arquivos

```
projeto-star-bela/
├── app.html                ← O aplicativo principal (tudo aqui)
├── README.md               ← Este arquivo explicativo
└── MANUAL_ATUALIZACAO.md  ← Como fazer alterações no app
```

---

## 🔄 Fluxo do agendamento (como funciona)

```
[Tela 1] Escolher serviço
      ↓
[Tela 2] Escolher data e horário
      ↓
[Tela 3] Preencher nome, telefone e e-mail
      ↓
[Tela 4] Confirmação na tela ✓
```

Cada etapa é validada antes de avançar. Não é possível pular sem preencher os campos obrigatórios.

---

## 💅 Serviços cadastrados (versão demo)

| Serviço        | Preço  | Duração  |
|----------------|--------|----------|
| Corte de Cabelo | R$ 60  | 45 min   |
| Coloração       | R$ 160 | 2h30     |
| Hidratação      | R$ 90  | 1h       |
| Escova          | R$ 55  | 45 min   |
| Manicure        | R$ 35  | 45 min   |
| Sobrancelha     | R$ 30  | 20 min   |
| Maquiagem       | R$ 120 | 1h       |
| Depilação       | R$ 80  | 1h       |

---

## 📅 Funcionamento dos horários

- Horários disponíveis: **segunda a sábado** (domingo bloqueado automaticamente)
- O app mostra os próximos **10 dias úteis** a partir de amanhã
- Horários "ocupados" aparecem riscados e não podem ser selecionados
- Na versão demo, os horários 09:00, 14:00 e 15:00 estão fixados como ocupados para demonstração

---

## ⚙️ Tecnologias utilizadas

| Tecnologia | Para quê |
|---|---|
| **HTML** | Estrutura da página |
| **CSS** | Visual e animações |
| **JavaScript puro** | Toda a lógica de navegação, validação e estado |
| **Google Fonts** | Tipografia (Cormorant Garamond + Jost) |

Nenhuma biblioteca externa, nenhum framework, nenhuma dependência. Um único arquivo `.html` que funciona em qualquer dispositivo com navegador.

---

## 📱 Responsividade

O app é **responsivo**: funciona em celular, tablet e computador.  
Em telas pequenas, o layout se adapta automaticamente.

---

## 🔒 Limitações da versão demo

Esta é uma **versão de demonstração**. O que ela **ainda não faz**:

- ❌ Salvar agendamentos em banco de dados
- ❌ Enviar mensagem real pelo WhatsApp ou e-mail
- ❌ Painel administrativo para a Thalua ver os agendamentos
- ❌ Login de clientes
- ❌ Pagamento online

Tudo isso pode ser adicionado na **versão completa** após aprovação!

---

## 🌸 Próximos passos (versão completa)

- [ ] Identidade visual personalizada do Salão Star Bela
- [ ] Integração com WhatsApp Business para confirmações automáticas
- [ ] Painel de gerenciamento para a dona do salão
- [ ] Cadastro de profissionais/cabelereiras
- [ ] Versão mobile como app no celular (PWA)

---

*Desenvolvido com ♡ · Projeto inicial para avaliação de Thalua Said*
