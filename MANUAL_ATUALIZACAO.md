# 🛠️ Manual de Atualização — Salão Star Bela

> Como fazer alterações no app sem precisar saber programar muito.  
> Todas as mudanças são feitas no arquivo **`app.html`** usando qualquer editor de texto.

---

## ✏️ Como abrir o arquivo para editar

1. Clique com o **botão direito** no arquivo `app.html`
2. Escolha **"Abrir com"** → **Bloco de Notas** (Windows) ou **TextEdit** (Mac)
3. Faça as alterações conforme o guia abaixo
4. Salve o arquivo (`Ctrl+S` no Windows, `Cmd+S` no Mac)
5. Dê dois cliques no arquivo para abrir no navegador e ver o resultado

> 💡 Recomendação: use o **VS Code** (gratuito) para editar — ele coloriza o código e facilita muito. Baixe em: https://code.visualstudio.com

---

## 1. Alterar o nome do salão

Procure no arquivo pelo texto `STAR BELA` e substitua pelo nome desejado.

**Onde fica:**
```html
<h1>STAR <span>BELA</span></h1>
```

**Exemplo — renomear para "Bela & Chic":**
```html
<h1>BELA <span>& CHIC</span></h1>
```

A parte dentro de `<span>` fica em cor rosa. Você pode colocar qualquer palavra lá.

---

## 2. Alterar o slogan / tagline

Procure por:
```html
<p class="tagline">Salão de Beleza · Agendamento Online</p>
```

Mude o texto entre `>` e `</p>` para o slogan da Thalua.

**Exemplo:**
```html
<p class="tagline">Beleza que transforma · Agende já</p>
```

---

## 3. Adicionar, remover ou editar serviços

Todos os serviços estão na lista `SERVICES` no início do JavaScript. Procure por:

```javascript
const SERVICES = [
  { id:'corte',    icon:'✂️', name:'Corte de Cabelo', price:60,  duration:'45 min' },
  ...
];
```

**Cada linha tem 4 campos:**
- `id` — identificador único (sem espaços, sem acento). Ex: `'progressiva'`
- `icon` — emoji decorativo
- `name` — nome que aparece na tela
- `price` — preço em reais (só o número)
- `duration` — tempo de duração (texto livre)

**Exemplo — adicionar Progressiva Brasileira:**
```javascript
{ id:'progressiva', icon:'🌊', name:'Progressiva Brasileira', price:220, duration:'3h' },
```

Cole essa linha antes do `]` que fecha a lista.

**Para remover um serviço:** apague a linha inteira (incluindo a vírgula no final).

**Para mudar o preço:** troque só o número após `price:`.

---

## 4. Alterar os horários disponíveis

Procure pelas linhas:
```javascript
const SLOTS_MANHA  = ['08:00','09:00','10:00','11:00'];
const SLOTS_TARDE  = ['13:00','14:00','15:00','16:00','17:00'];
```

Adicione ou remova horários dentro dos colchetes, entre aspas simples e separados por vírgulas.

**Exemplo — adicionar 18:00 na tarde:**
```javascript
const SLOTS_TARDE  = ['13:00','14:00','15:00','16:00','17:00','18:00'];
```

---

## 5. Marcar horários como ocupados

Procure por:
```javascript
const BUSY_SLOTS = ['09:00','14:00','15:00'];
```

Substitua pelos horários que estiverem ocupados naquele dia.

> ⚠️ **Limitação do demo:** na versão atual, os horários ocupados são fixos (os mesmos todos os dias). Na versão completa, isso viria de um banco de dados em tempo real.

---

## 6. Alterar as cores do app

As cores ficam no início do arquivo, dentro de `:root { ... }`. Procure por:

```css
:root {
  --rose:   #c9707a;   /* rosa principal */
  --rose-l: #f5e8ea;   /* rosa clarinho (fundos) */
  --rose-d: #9a4f57;   /* rosa escuro (hover/destaque) */
  --gold:   #b8966a;   /* dourado */
  --gold-l: #f8f2ea;   /* dourado clarinho */
  --cream:  #fdfaf6;   /* fundo geral */
  --ink:    #2c1f20;   /* texto escuro */
  --muted:  #8a7070;   /* texto cinza */
  --border: #e8d9d1;   /* bordas */
```

Para mudar uma cor, troque o código hexadecimal (o `#xxxxxx`).

**Exemplo — mudar o rosa para um tom mais lilás:**
```css
--rose:   #9b7bc9;
--rose-l: #f0eafa;
--rose-d: #7455a8;
```

> 💡 Para encontrar códigos de cores: acesse https://colorpicker.me e copie o código hex.

---

## 7. Alterar o rodapé (footer)

Procure por:
```html
Salão Star Bela &nbsp;·&nbsp; Demo desenvolvido com ♡ para Thalua Said
```

Substitua pelo texto desejado. O `&nbsp;` é só um espaço especial, pode manter.

---

## 8. Alterar quantos dias aparecem para agendar

Procure por:
```javascript
for (let i = 1; i <= 10; i++) {
```

O `10` define que aparecem os próximos 10 dias. Troque por qualquer número.

**Exemplo — mostrar 30 dias:**
```javascript
for (let i = 1; i <= 30; i++) {
```

---

## 9. Testar as alterações

Após cada mudança:
1. Salve o arquivo
2. No navegador, pressione **F5** (ou `Cmd+R` no Mac) para recarregar
3. Verifique o resultado

Se algo "quebrar" (aparecer em branco ou com erro), pressione `Ctrl+Z` várias vezes no editor de texto para desfazer as últimas alterações até voltar ao estado que funcionava.

---

## 🚫 O que NÃO mexer (para não quebrar)

- Não apague as chaves `{`, `}`, os colchetes `[`, `]` ou os parênteses `(`, `)`
- Não apague as aspas que envolvem os textos
- Não altere os nomes dos `id` dos campos (ex: `id:'corte'`) sem atualizar em todos os lugares
- Não apague as linhas que começam com `function` ou `const`

---

## 📞 Precisa de ajuda?

Se algo não funcionar como esperado após uma alteração, entre em contato para ajuste.  
Para mudanças maiores (novo visual, novas funcionalidades, painel administrativo), isso faz parte da **versão completa** do projeto.

---

*Manual de Atualização v1.0 · Projeto Star Bela Demo*
