## Arquitetura da Aplicação e Padrão de Projeto

### Camada Core (lib/core/)

**Tema e Identidade Visual:** Centralização das cores globais (AppColors) para o Dark Mode (#130924, #1E1428, #E056FD).

**Rotas e Navegação:** Estruturação para alternância entre abas principais e páginas secundárias.

**Serviços Globais:** Módulos utilitários acessíveis em toda a aplicação.

---

### Camada de Apresentação (lib/presentation/)

**Páginas (Pages):** Telas completas da aplicação (HomePage, ObrasPage, EstatisticasPage).

**Abas (Tabs):** Módulos integrados ao menu de navegação inferior.

**Componentes (Widgets):** Módulos visuais isolados e reaproveitáveis.

---

### Camada de Serviços (lib/services/)

**Consumo de APIs:** Gerenciamento de requisições HTTP externas para captação de dados dinâmicos.

**Processamento de Respostas:** Tratamento de dados JSON e gestão de fallback.

---

## Componentização e Soluções de UI/UX

### Menu Lateral Customizado (Drawer)

**Header:** Exibição do ativo icon.png em tamanho 100x100px.

**Estilização:** Borda branca (outline) com 3px de espessura e raio de curvatura de 20px.

---

### Row do Ranking Gamificado (_buildRankingRow)

**Alinhamento:** Uso de Row com CrossAxisAlignment.center para estabilidade vertical.

**Elementos:** Larguras fixas reservadas para posição, avatar do usuário, pontuação e ícone de destaque.

---

### Cards de Categoria Literária (_buildCategoryCard)

**Navegação:** Carrossel horizontal encapsulado em SingleChildScrollView.

**Destaque Visual:** Rótulos de século estilizados na cor rosa vibrante (AppColors.accent) e fonte em itálico para os movimentos.

---

## Automação de Conteúdo e Integração de APIs (Busca Dinâmica de Capas)

### Estrutura do BookCoverService

**Busca Primária (Open Library API):** Realiza a consulta usando título e autor para obter o identificador único da capa (cover_i).

**Mecanismo de Fallback (Google Books API):** Acionado automaticamente caso a consulta primária não retorne imagem para edições brasileiras.

**Segurança de Tráfego:** Conversão automatizada dos links retornados do protocolo http:// para https:// para evitar bloqueios no Android e iOS.

**Mecanismo de Cache:** Armazenamento local das URLs recuperadas em memória (Map<String, String>) para evitar consumo redundante de dados.

---

### Resumo dos Benefícios

**Projeto Leve:** Eliminação de dezenas de arquivos de imagem no repositório local.

**Automação:** Novas obras adicionadas ao app recebem capas instantaneamente sem necessidade de download manual.