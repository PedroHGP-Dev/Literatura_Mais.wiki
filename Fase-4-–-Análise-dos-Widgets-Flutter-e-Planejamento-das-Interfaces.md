## 1. Análise Detalhada das Telas do Protótipo

### **A. Tela Splash (Boas-vindas)**
* **Estrutura Geral:** Layout vertical centralizado com fundo em gradiente roxo escuro.
* **Elementos Visuais:** Logo retangular com bordas arredondadas e o símbolo "L+", título "Literatura+" e o slogan "A literatura brasileira na palma da sua mão.".
* **Organização e Alinhamento:** Centralização absoluta no eixo vertical e horizontal (`Center`).

### **B. Tela Inicial (Linha do Tempo / Início)**
* **Estrutura Geral:** Cabeçalho de saudação personalizado com nome ("Rodolfo") e foto de perfil, seguido de barra de progresso geral ("Movimentos Completados: 5/10").
* **Listas e Cards:** Cartões interativos organizados por séculos e movimentos (*Quinhentismo*, *Barroco*, *Arcadismo*), exibindo porcentagem de conclusão, ícones indicadores e botão de expansão ("Ver Todos os Movimentos").
* **Card de Destaque:** Bloco visual com textura/fundo diferenciado apresentando a "Dica do dia para o ENEM" com foco em autores (Machado de Assis).
* **Navegação:** Barra de navegação inferior (Bottom Navigation) com quatro abas fixas: *Início*, *Obras*, *Estatísticas* e *Questões*.

### **C. Tela de Obras**
* **Estrutura Geral:** Cabeçalho padrão mantido com botão de menu hambúrguer e avatar.
* **Busca e Filtros:** Campo de pesquisa ("Pesquisas obras ou autores...") com ícone de lupa e barra de rolagem horizontal com etiquetas/chips de filtro (*Todos*, *Quinhentismo*, *Barroco*, *Realismo*).
* **Listagem:** Cards informativos para cada livro, contendo capa (imagem), escola literária, título, autor, resumo e o botão de ação ("VER ANÁLISE >").

### **D. Tela de Estatísticas**
* **Estrutura Geral:** Painel de acompanhamento do desempenho do estudante.
* **Métricas Principais:** Card superior de Progresso Geral (65%) com barra indicadora.
* **Grid de Indicadores:** Blocos simétricos em grade apresentando *Questões Realizadas* (139), *Taxa de Acerto* (82%) e posição no *Ranking* (7º lugar).
* **Card de Tempo:** Exibição do tempo acumulado de estudo ("42h 15m").
* **Gráfico e Progresso:** Lista com barras de progresso individuais para cada escola literária (Quinhentismo, Barroco, Arcadismo, Romantismo, Modernismo).

### **E. Tela de Questões & Simulado**
* **Banners e Destaques:** Card do "Simulado do Dia" (Maratona ENEM) contendo etiquetas informativas ("20 Questões", "45 Minutos") e o botão de ação "COMEÇAR AGORA".
* **Cards Pareados:** Blocos de destaque para "Ofensiva" (7 dias) e "Pontos" (2250).
* **Categorias:** Barra de rolagem horizontal dividida por séculos e movimentos.
* **Mural de Honra:** Lista ordenada dos melhores alunos (Ranking) exibindo avatar, nome e pontuação.

### **F. Drawer (Menu Lateral)**
* **Estrutura Geral:** Painel deslizante com fundo roxo escuro.
* **Lista de Opções:** Menu com itens estruturados (*Meu Perfil*, *Notificações*, *Obras Salvas*, *Configurações*, *Ajuda & Suporte*, *Sair da Conta*).
* **Rodapé:** Marca d'água/logo do aplicativo na parte inferior.

### **G. Tela de Perfil do Usuário**
* **Cabeçalho:** Botão de fechar (X) e foto de perfil circular com moldura destacada.
* **Informações:** Nome do usuário ("Rodolfo de Souza") e nível ("Aprendiz").
* **Card de Resumo:** Estatísticas rápidas com ícones (dias de ofensiva, pontos, obras lidas, posição no ranking).
* **Seção de Conquistas:** Bloco "Minhas Ensígnias" com cards de selos conquistados (*Boca do Inferno*, *Semana de 22*) e botão "VER TODAS".


***


## 2. Levantamento dos Widgets Selecionados

Para a construção fiel das interfaces no Flutter, foram selecionados os seguintes widgets:

* **Estrutura e Base:** `MaterialApp`, `Scaffold`, `Container`, `SizedBox`, `Padding`, `Center`, `Align`, `Stack`
* **Layout e Organização:** `Column`, `Row`, `ListView`, `GridView`, `Card`
* **Exibição de Dados:** `Text`, `Image`, `CircleAvatar`, `Icon`
* **Entrada e Formulário:** `TextField`
* **Navegação e Menus:** `BottomNavigationBar`, `Drawer`, `Navigator`
* **Interatividade:** `ElevatedButton`, `TextButton`, `IconButton`, `GestureDetector`
* **Feedback de Desempenho:** `LinearProgressIndicator`


***


## 3. Justificativa da Escolha dos Widgets

### **A. Widgets de Estrutura e Container**

* **`Scaffold`**
  * **Onde será utilizado:** Em todas as telas principais do aplicativo.
  * **Função:** Prover a estrutura visual padrão do Material Design, integrando a `appBar`, o corpo da tela (`body`), o menu lateral (`drawer`) e a barra inferior (`bottomNavigationBar`).
  * **Justificativa:** É a base indispensável para garantir a organização nativa das áreas da tela e o correto encaixe dos menus.

* **`Container`**
  * **Onde será utilizado:** Na Tela Splash, nos cards estilizados e no fundo degradê de todas as telas.
  * **Função:** Aplicar estilos avançados como gradientes roxos (`BoxDecoration`), bordas arredondadas e sombras.
  * **Justificativa:** Fundamental para implementar a identidade visual própria do Literatura+ (modo escuro com tons roxos).

* **`Stack`**
  * **Onde será utilizado:** No card "Dica do dia para o ENEM" e na construção dos cards sobrepostos.
  * **Função:** Permitir a sobreposição de elementos em camadas (textos posicionados sobre imagens ou fundos com textura).
  * **Justificativa:** Essencial para criar a composição do card de dica com imagem de fundo e texto legível na frente.

* **`Padding` e `SizedBox`**
  * **Onde serão utilizados:** Em praticamente todos os componentes de todas as telas.
  * **Função:** Aplicar margens internas, espaçamentos fixos e controle de distância entre botões, textos e cartões.
  * **Justificativa:** Garante uma interface respirável, limpa e organizada, impedindo que os elementos visuais fiquem colados nas bordas da tela.

---

### **B. Widgets de Layout e Organização**

* **`Column` e `Row`**
  * **Onde serão utilizados:** Na estruturação de quase todas as seções e cartões do aplicativo.
  * **Função:** Organizar elementos em sequência vertical (`Column`) e horizontal (`Row`), como os dados do cabeçalho (avatar ao lado do texto de saudação).
  * **Justificativa:** Constituem os pilares fundamentais do Flutter para criar composições de tela alinhadas e responsivas.

* **`ListView`**
  * **Onde será utilizado:** Na Linha do Tempo (Tela Inicial), na Tela de Obras, no Drawer e no Mural de Honra.
  * **Função:** Exibir uma lista de elementos rolável na vertical ou na horizontal (como a seleção de categorias e filtros).
  * **Justificativa:** Permite que o usuário navegue por coleções extensas de obras e módulos sem que haja quebra ou estouro de tela (*overflow*).

* **`GridView`**
  * **Onde será utilizado:** Na Tela de Estatísticas (painel de métricas) e na grade de categorias de simulados.
  * **Função:** Dispor elementos visuais em formato de grade/tabela flexível.
  * **Justificativa:** Ideal para organizar os quadros de *Questões*, *Taxa de Acerto* e *Ranking* lado a lado com perfeita simetria.

* **`Card`**
  * **Onde será utilizado:** Na exibição dos módulos literários, das capas/análises de livros, dos simulados e das conquistas do perfil.
  * **Função:** Agrupar conteúdos relacionados dentro de um bloco delimitado e visualmente destacado.
  * **Justificativa:** Melhora drasticamente a legibilidade e a experiência do usuário ao isolar visualmente cada unidade de informação.

---

### **C. Widgets de Exibição e Entrada de Dados**

* **`Text`**
  * **Onde será utilizado:** Em todas as exibições de títulos, resumos, percentuais e textos instrutivos.
  * **Função:** Exibir conteúdos textuais com formatação de fonte, tamanho, peso e cor (`TextStyle`).
  * **Justificativa:** Permite criar a hierarquia visual do app, diferenciando claramente os títulos das escolas literárias do corpo do texto.

* **`Image` e `CircleAvatar`**
  * **Onde serão utilizados:** Na exibição do avatar do usuário e nas capas dos livros didáticos na Tela de Obras.
  * **Função:** Renderizar arquivos de imagem locais ou da web, recortando a foto de perfil em formato circular.
  * **Justificativa:** O `CircleAvatar` cria o perfil circular com a moldura dourada do protótipo, enquanto o `Image` renderiza as artes das capas.

* **`Icon`**
  * **Onde será utilizado:** Na barra de navegação, botão de busca, botão de menu e indicadores de conquistas (fogo, estrela, troféu).
  * **Função:** Fornecer representação visual imediata para ações, menus e métricas gamificadas.
  * **Justificativa:** Torna a interface intuitiva ao usar símbolos visuais reconhecíveis para navegação e pontuação.

* **`TextField`**
  * **Onde será utilizado:** Na barra de pesquisa ("Pesquisas obras ou autores...") na Tela de Obras.
  * **Função:** Permitir a entrada de texto via teclado para filtragem em tempo real.
  * **Justificativa:** Elemento essencial para que o estudante encontre rapidamente uma obra ou autor específico no acervo.

---

### **D. Widgets de Navegação, Interatividade e Feedback**

* **`BottomNavigationBar`**
  * **Onde será utilizado:** Fixo na parte inferior das quatro telas principais do app.
  * **Função:** Alternar de forma direta entre *Início*, *Obras*, *Estatísticas* e *Questões*.
  * **Justificativa:** Oferece navegação de fácil acesso com o polegar, mantendo as seções mais importantes sempre ao alcance do usuário.

* **`Drawer`**
  * **Onde será utilizado:** Menu lateral acessível através do ícone no cabeçalho.
  * **Função:** Guardar funcionalidades de suporte, perfil e configurações gerais.
  * **Justificativa:** Mantém a interface limpa, concentrando as opções secundárias fora da área de estudo principal.

* **`ElevatedButton` e `TextButton`**
  * **Onde serão utilizados:** Nos botões "COMEÇAR AGORA", "VER ANÁLISE" e no botão de expansão da Linha do Tempo.
  * **Função:** Disparar ações com animação de clique e feedback tátil ao usuário.
  * **Justificativa:** Dão destaque visual claro para as principais chamadas de ação (*Call to Action*) do aplicativo.

* **`GestureDetector`**
  * **Onde será utilizado:** Nos cards da linha do tempo, nos chips de filtro e no avatar do usuário.
  * **Função:** Capturar toques, cliques e gestos em qualquer widget que não seja um botão nativo.
  * **Justificativa:** Permite que o estudante toque em qualquer área de um card de obra para abrir seus detalhes, tornando a usabilidade mais fluida.

* **`LinearProgressIndicator`**
  * **Onde será utilizado:** Na indicação de progresso dos módulos na Tela Inicial e nas barras de desempenho por escola literária na Tela de Estatísticas.
  * **Função:** Renderizar visualmente barras de progresso percentual.
  * **Justificativa:** Componente-chave da gamificação que estimula o aluno ao mostrar graficamente sua evolução nos estudos.