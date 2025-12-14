Esta seção descreve em detalhes todas as funcionalidades do bot de sorteios.

## 🎯 Funcionalidades Principais

### 1. Sistema de Criação Visual

O bot utiliza os novos componentes do Discord (LayoutView, Container, Sections) para criar uma interface moderna e organizada.

**Características:**
*   Interface visual intuitiva com seções organizadas
*   Edição em tempo real através de modais
*   Preview imediato das alterações
*   Suporte a imagens personalizadas

**Como funciona:**
1. O comando `/sorteio` cria um painel inicial
2. O painel exibe todas as configurações em seções visuais
3. Cada seção pode ser editada através de botões dedicados
4. As alterações são salvas automaticamente no banco de dados

### 2. Editor de Formulários (Modais)

Todos os campos do sorteio podem ser editados através de modais interativos do Discord.

**Campos editáveis:**
*   **Título** - Nome do evento/sorteio
*   **Regras** - Requisitos para participar (suporta Markdown)
*   **Prêmio** - Descrição do que está sendo sorteado (suporta Markdown)
*   **Imagem** - URL de banner personalizado
*   **Duração** - Tempo em dias até o sorteio finalizar
*   **Quantidade de Ganhadores** - Número de vencedores

**Vantagens:**
*   Não precisa decorar comandos complexos
*   Interface visual e intuitiva
*   Validação automática de dados
*   Suporte a formatação Markdown

### 3. Sistema de Persistência

O bot salva todos os dados em um arquivo `data.json` local, garantindo que:

**Benefícios:**
*   **Dados preservados** - Se o bot reiniciar, os sorteios continuam funcionando
*   **Sem configuração** - Não precisa de banco de dados externo
*   **Backup simples** - Basta copiar o arquivo `data.json`
*   **Portabilidade** - Fácil de migrar entre servidores

**O que é salvo:**
*   Informações de cada sorteio (título, prêmio, regras, etc.)
*   Lista de participantes por sorteio
*   Ganhadores sorteados
*   Status e timestamps de cada sorteio

### 4. Timer Automático

Um sistema de verificação em background checa periodicamente os sorteios ativos.

**Funcionamento:**
*   Verificação a cada 60 segundos
*   Compara o timestamp atual com o timestamp de término
*   Finaliza automaticamente sorteios que atingiram o prazo
*   Seleciona ganhadores aleatoriamente
*   Atualiza o painel com os resultados

**Características:**
*   Precisão de até 1 minuto
*   Funciona mesmo se o bot reiniciar
*   Não depende de timers externos
*   Resiliência a falhas

### 5. Sistema de Participação

Membros podem participar de sorteios ativos através de um botão dedicado.

**Funcionalidades:**
*   **Botão "Participar"** - Disponível apenas quando o sorteio está rodando
*   **Prevenção de duplicatas** - Cada usuário só pode participar uma vez
*   **Contador em tempo real** - Mostra quantas pessoas estão participando
*   **Feedback imediato** - Mensagem de confirmação ao participar

**Fluxo de participação:**
1. Usuário clica no botão "🎉 Participar"
2. Bot verifica se o usuário já está participando
3. Se não estiver, adiciona à lista de participantes
4. Atualiza o contador visual
5. Envia mensagem de confirmação (efêmera)

### 6. Sistema de Seleção de Ganhadores

Quando um sorteio finaliza, os ganhadores são selecionados aleatoriamente.

**Algoritmo:**
*   Utiliza `random.sample()` para seleção aleatória
*   Garante que não há duplicatas entre ganhadores
*   Se houver menos participantes que ganhadores solicitados, todos participam

**Exibição:**
*   Cada ganhador é exibido em uma seção separada
*   Mostra menção ao usuário e ID
*   Botão de reroll individual para cada ganhador

### 7. Sistema de Reroll (Resortear)

Permite sortear um novo ganhador para substituir um ganhador específico.

**Características:**
*   **Reroll individual** - Cada ganhador tem seu próprio botão
*   **Disponível apenas para admins** - Previne abuso
*   **Seleção inteligente** - Não seleciona ganhadores já sorteados (exceto o atual)
*   **Atualização em tempo real** - Painel é atualizado imediatamente

**Casos de uso:**
*   Ganhador não respondeu
*   Ganhador foi banido do servidor
*   Ganhador não atende aos requisitos do prêmio
*   Necessidade de sortear novamente por qualquer motivo

### 8. Detecção de Exclusão de Mensagens

O bot detecta quando uma mensagem de sorteio é excluída manualmente.

**Funcionamento:**
*   Monitora eventos de exclusão de mensagens
*   Verifica se a mensagem excluída é um sorteio ativo
*   Marca o sorteio como finalizado no banco de dados
*   Previne tentativas de atualizar mensagens inexistentes

**Benefícios:**
*   Previne erros ao tentar atualizar mensagens deletadas
*   Mantém o banco de dados consistente
*   Permite recuperação de dados mesmo após exclusão

### 9. Interface Visual Moderna

Utiliza os componentes mais recentes do Discord para criar uma experiência visual superior.

**Componentes utilizados:**
*   **LayoutView** - Container principal da interface
*   **Container** - Agrupa elementos relacionados
*   **Sections** - Organiza informações em seções
*   **TextDisplay** - Exibe texto formatado
*   **MediaGallery** - Exibe imagens
*   **ActionRow** - Agrupa botões
*   **Separator** - Divide visualmente as seções

**Vantagens:**
*   Interface limpa e organizada
*   Fácil de ler e navegar
*   Visualmente atraente
*   Responsivo e adaptável

### 10. Validação e Segurança

O bot inclui várias camadas de validação e segurança.

**Validações implementadas:**
*   **Permissões** - Apenas admins podem gerenciar sorteios
*   **Dados numéricos** - Validação de números inteiros positivos
*   **Duplicatas** - Prevenção de participação múltipla
*   **Status** - Verificação de status antes de ações
*   **Existência** - Verificação de sorteios e mensagens existentes

**Segurança:**
*   Validação de entrada em todos os modais
*   Tratamento de erros robusto
*   Prevenção de crashes
*   Logs de ações importantes

## 🔄 Fluxo Completo de um Sorteio

### Fase 1: Criação (Setup)
1. Admin executa `/sorteio`
2. Painel de configuração é criado
3. Admin edita os campos necessários
4. Admin clica em "▶️ Iniciar"

### Fase 2: Execução (Running)
1. Status muda para "Running"
2. Botão "Participar" fica disponível
3. Membros começam a participar
4. Contador é atualizado em tempo real
5. Timer começa a contar regressivamente

### Fase 3: Finalização (Ended)
1. Timer atinge zero OU admin usa `/sortearagora`
2. Ganhadores são selecionados aleatoriamente
3. Painel é atualizado com os resultados
4. Botão "Participar" é removido
5. Botões de reroll aparecem para cada ganhador

### Fase 4: Pós-Finalização
1. Ganhadores podem ser resorteados se necessário
2. Dados permanecem salvos no banco de dados
3. Histórico completo é mantido

## 📊 Estatísticas e Informações

O painel exibe várias informações úteis:

*   **Título do sorteio** - Nome do evento
*   **Regras** - Requisitos para participar
*   **Prêmio** - O que está sendo sorteado
*   **Imagem** - Banner visual (opcional)
*   **Data de término** - Quando o sorteio finaliza
*   **Tempo restante** - Contagem regressiva em dias, horas e minutos
*   **Quantidade de ganhadores** - Quantos serão sorteados
*   **Contador de participantes** - Quantas pessoas estão participando
*   **Ganhadores** - Lista de vencedores (após finalização)

## 🎨 Personalização Visual

### Cores e Estilo
*   Cor de destaque configurável no código
*   Suporte a emojis em todos os campos
*   Formatação Markdown completa
*   Imagens personalizadas via URL

### Formatação de Texto
*   Negrito, itálico, sublinhado
*   Listas numeradas e com marcadores
*   Citações e blocos de código
*   Links e spoilers

## Próximos Passos

Agora que você conhece todas as funcionalidades:

1. **[Persistência de Dados](05-persistencia.md)** - Entenda como os dados são armazenados
2. **[Deploy](06-deploy.md)** - Coloque seu bot online em produção

---

**Funcionalidades exploradas!** Você está pronto para aproveitar ao máximo o bot! 🚀
