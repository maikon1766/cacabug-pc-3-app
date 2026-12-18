# 🐞 Caça-Bug — versão 2.32 (17/12)

**Novo na 2.32:** ⚡ AI Studio 17/12-S dentro do chat econômico: o `.md` vira página, comando tem ⌨️ Terminal, e o ▶ Rodar projeto aceita .md/.tsx/.jsx. 🔁 Um por Um atualizado (16/12-D).
- **💬 Chat oficial no PC não pede mais Termux:** dentro do programa ele usa o terminal e a ponte do próprio Caça-Bug. E saiu a "tela firme" dele (não trava a rolagem).
- **📑 Leitor MD** (🧰 Ferramentas → 🔍 Entender): os manuais .md aparecem arrumados, igual no Mini SK; nos blocos de comando, **⌨️ Terminal** manda para o 💻 Terminal do Caça-Bug. Recebe o projeto sozinho.

# 🐞 Caça-Bug — versão 2.30 (16/12)
Feito em cima da SUA 2.25 (a que funciona no celular e no PC). Nada do que funcionava foi tirado.
- **🧭 Caçador de Rotas** (🧰 Ferramentas → 🔍 Entender o projeto): recebe o projeto sozinho e tira TODAS as rotas /api (dos manuais .md e do código), em ordem; mostra as que a tela chama e o servidor não tem; apaga chaves e senhas; divide em partes para a IA.
- **🔁 Um por Um** (🧰 Ferramentas → 💬 IA e código): converte o projeto arquivo por arquivo com a IA (mapa de quem usa quem, secador para os grandes, prévia com os erros e as rotas, pacote para o Claude). No PC usa o terminal do Caça-Bug.
- **⚡ AI Studio novo (15/12-R)** dentro: 📜 Receitas com **💾 Guardar / ☁️ Nuvem** (copiar, compartilhar, baixar e guardar no seu GitHub privado — puxa as mesmas em qualquer app); receita **🧹 Tirar repetidos** (só apaga se digitar APAGAR); ▶ Rodar não fica mais pedindo Termux à toa.
- **💻 Terminal do PC:** `set X=…` agora vale para as próximas linhas (as receitas precisam), e `cd pasta && comando` vai inteiro para o Windows.

# 🐞 Caça-Bug — versão 2.1 (04/12)
- **🤖 IA agora é o AI Studio** (o Meu Chat, que não estava funcionando, saiu). Econômico, com as suas chaves (Claude, Gemini, Groq, OpenRouter, Monica no PC), Ollama, voz, ⚖️ regras e 📌 mini resumo.
- **Claude 5.5 (Haiku) não dá mais o erro 400 de "temperature":** se o modelo recusar, o AI Studio manda de novo sem ela, sozinho, e lembra.
- **📑 Índice do zip:** ao anexar um projeto .zip no AI Studio, aparece a lista dos arquivos com o tamanho de cada um. Você marca só o que a IA precisa ler (ou manda só o índice). Mais barato.
- Os 📎 do Caça-Bug (Diagnóstico, Plano, Relatório, Arquivo) põem o texto direto na caixa do AI Studio.

# 🐞 Caça-Bug — versão 2.0 (03/12)

**Novo na 2.0:**
- **🧰 Ferramentas: de 8 para 29**, separadas por assunto e com busca. Entraram os seus códigos que estavam perdidos:
  - 🐞 *Achar e consertar erros:* Scanner Pro, Analisador + Corretor, Corretor Automático, Cirurgião Jurídico, Dependências (npm, pnpm, yarn, pip).
  - 🔍 *Entender o projeto:* Mapeador, Dissecador, Raio-X de Projetos, Analisador de Projeto, Comparador de Versões, Catalogador de Códigos.
  - 📂 *Arquivos e zip:* Raio-X de ZIP, Raio-X de Pacotes (APK/.exe), Leitor Universal, Dividir e Juntar, Procurar e Substituir.
  - 🚀 *Preparar e publicar:* Preparador Universal, PWA Corrector, SK Oficina v4.
  - 🗄️ *Banco:* Caça Esquema SQL. · 💬 *IA e código:* Playground IA.
- **Uma conversa com a outra:** as ferramentas recebem o projeto em uso sozinhas. E quando uma ferramenta gera um **.zip** (ex.: o Preparador, o Corretor), o Caça-Bug pergunta se quer guardar como projeto — aí ele segue para a próxima ferramenta.
- **▶ Abrir o app** (em 📁 Projetos): roda o projeto aqui dentro, sem servidor — inclusive o **jurídico HTML**. Funciona na página publicada, no APK e no PC.
- **☁️ GitHub** (em 📁 Projetos): guarda o projeto num repositório seu, **privado**, como cópia de segurança. Cada envio vira uma versão. Nunca manda node_modules, .git, restos da Replit nem senhas (.env). O token fica só no aparelho.
- **Versão de PC:** motor novo (o mesmo do jurídico de PC): ponte das IAs (Monica e outras que o navegador bloqueia), terminal, faxina, e não "abre e fecha".

Ficaram de fora (já existe coisa melhor dentro): Cirurgião 2.0 e 3.0 (o 4.5 já está), Gerador APK (= Gerador EAS), e as cópias mais velhas do Raio-X, do Preparador e do Caça SQL.

# 🐞 Caça-Bug para PC (.exe) — 1.4 (16/11)

O Caça-Bug numa janela própria do Windows, **com o terminal do computador** ligando sozinho (aba 💻 Terminal).
Os projetos que você manda para o terminal ficam em **C:\Mini-SK\NOME**.

## Os quatro juntos
Mini SK = **7680** · Laboratório = **7690** · Laboratório 2 = **7700** · Caça-Bug = **7710**. Abrem ao mesmo tempo, cada um na sua janela.

## No 💻 Terminal
▶ Ligar tudo · 🚀 Rodar · ⏹ Parar · 🦙 Ollama · 🗣 Voz Francisco (no PC já liga sozinha) · 🧰 Verificar e instalar (winget, só o que falta) · 🩺 Terminal parado?
🔎 Análise (git log/diff, o que pesa, arquivos grandes, restos da Replit, pacotes sem uso, npm audit) · 🚀 Publicar na Vercel/Netlify · 🧼 Zip limpo · 👁 ver o projeto rodando aqui dentro.

## Como gerar o .exe
1. No Mini SK: abra este zip como projeto → 🐙 GitHub → repositório **privado** → enviar.
2. GitHub → **Actions** → "Programa .exe para Windows" → **Run workflow**.
3. Quando ficar verde: **Releases** → baixe **CacaBug-Instalar.exe**.
