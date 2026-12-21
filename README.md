# LogoAX

Ambiente web interativo de aprendizagem e exploração geométrica baseado na linguagem **Logo**, desenvolvido em **HTML5**, **CSS3**, **JavaScript (ES6)** e **Python** (via interpretador **[Skulpt](https://skulpt.org/)** no navegador).

O projeto foi concebido para apoiar as atividades da disciplina **Tecnologias Digitais em Educação Matemática** (Licenciatura em Matemática e Programa Educimat — Ifes), oferecendo um espaço direto para movimentação da tartaruga, trabalho com coordenadas cartesianas, estruturas de repetição (`repita`) e criação de procedimentos (`aprenda`).

## Links de Acesso

- **Página do Projeto (GitHub Pages):** https://alexjordane.github.io/LogoAX/
  - **Aplicativo Interativo (LogoAX):** https://alexjordane.github.io/LogoAX/LogoAX.html
  - **Manual Online (HTML):** https://alexjordane.github.io/LogoAX/Manual_Logo.html
  - **Manual em PDF:** https://alexjordane.github.io/LogoAX/Manual_Logo.pdf
- **Repositório no GitHub:** https://github.com/AlexJordane/LogoAX/

---

## Fundamento Pedagógico e Recursos da Linguagem

Inspirado na linguagem **Logo** — desenvolvida no final da década de 1960 por **Seymour Papert** e sua equipe —, o LogoAX utiliza a programação de computadores como recurso para a investigação geométrica, o pensamento computacional e o desenvolvimento cognitivo.

### 1. Plano Cartesiano da Área de Desenho

A Área de Desenho possui dimensões fixas de $700 \times 500$ pixels e funciona como um plano cartesiano com a origem $(0, 0)$ localizada no centro da tela:

- **Eixo $X$ (horizontal):** de $-350$ (borda esquerda) a $350$ (borda direita).
- **Eixo $Y$ (vertical):** de $-250$ (borda inferior) a $250$ (borda superior).

### 2. Categorias de Comandos Disponíveis

- **Movimento relativo:** `pf n` (para frente), `pt n` (para trás), `pd a` (gira $a^\circ$ à direita) e `pe a` (gira $a^\circ$ à esquerda).
- **Controle de tela:** `tat` (apaga desenhos e retorna a tartaruga ao centro apontada para cima) e `lt` (recarrega o ambiente limpando memória, histórico e tela).
- **Posicionamento e coordenadas:** `mudepos x y`, `mudex x`, `mudey y`, `centro` e `cima` ($90^\circ$).
- **Lápis e cores:** `ul` (use lápis), `un` (use nada), `ub` (use borracha — uso não recomendado) e `mudecl cor` (aceita nome da cor, código numérico de `0` a `16` ou lista RGB no formato `[R G B]`).
- **Estruturas de repetição e procedimentos:**
  - Repetição cíclica:
    ```logo
    repita 4 [pf 100 pd 90]
    ```
  - Definição de novos comandos com parâmetros no Editor de Procedimentos:
    ```logo
    aprenda quadrado :lado
        repita 4 [pf :lado pd 90]
    fim
    ```

---

## Arquivos e Ferramentas do Repositório

### 1. Página Inicial (`index.html`)
Portal de entrada publicado no GitHub Pages que apresenta o projeto, resume os principais comandos e direciona para o aplicativo interativo, o manual online e o manual em PDF.

### 2. Aplicativo Interativo (`LogoAX.html`)
Aplicação web autônoma (*client-side*) baseada em HTML/JS e Python via **Skulpt**, reunindo:
- **Área de Desenho ($700 \times 500$ px):** palco onde a tartaruga executa as animações geométricas.
- **Editor de Procedimentos:** área para escrever roteiros completos e ensinar novos comandos (`aprenda ... fim`), com botões **Executar** e **Salvar** (exportação em `.txt`).
- **Histórico (Modo Interativo):** registro sequencial dos comandos enviados, com opção **Salvar Histórico** em `.txt`.
- **Comando Interativo:** envio imediato de instruções (via botão **Executar** ou tecla `Enter`), botão **Limpar Histórico** e alertas informativos em destaque amarelo para erros de sintaxe ou comandos não aprendidos.

### 3. Manual Online (`Manual_Logo.html`)
Página web ilustrada (utilizando as capturas de tela `imagem_*.png` presentes no repositório) com a descrição detalhada de cada painel da interface, tabelas de comandos, tabela visual das 17 cores padrão, exemplos comentados de `repita` e `aprenda` e links para vídeos demonstrativos.

### 4. Manual em PDF (`Manual_Logo.pdf`)
Versão formatada para leitura offline e impressão do manual completo do aplicativo LogoAX.

### Execução local
Por ser uma aplicação totalmente *client-side* (executada no navegador por meio do interpretador Skulpt), não é necessária a instalação de pacotes ou servidores locais: basta clonar ou baixar o repositório e abrir `index.html` ou `LogoAX.html` em qualquer navegador web moderno.

---

## Autoria

Elaborado por **Alex Jordane**, em colaboração com Inteligência Artificial (Gemini).
