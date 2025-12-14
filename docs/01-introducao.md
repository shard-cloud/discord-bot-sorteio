## 📖 O que é este template?

O **Discord Bot Sorteio** é um bot simples, persistente e visual para gerenciar sorteios no seu servidor Discord. Ele utiliza **Slash Commands**, **Botões** e **Modais** para uma experiência moderna e intuitiva, desenvolvido em Python com discord.py.

## ✨ Funcionalidades Principais

### 🏆 Criação Fácil
Inicie um painel de sorteio com um único comando `/sorteio`. O bot cria uma interface visual completa que permite configurar todos os aspectos do sorteio de forma interativa.

### ✏️ Editor Visual
Edite título, prêmio, imagem e regras usando formulários interativos (modais) sem precisar de comandos complexos. Tudo é feito através de botões e formulários intuitivos.

### 💾 Persistência
Se o bot reiniciar, os sorteios continuam funcionando e os dados não são perdidos. O bot utiliza um arquivo `data.json` para armazenar todas as informações dos sorteios e participantes.

### ⏱️ Timer Automático
O sorteio encerra automaticamente após o tempo definido. Um sistema de verificação em background checa periodicamente os sorteios ativos e finaliza aqueles que atingiram o prazo.

### 🔄 Reroll (Resortear)
O ganhador sumiu ou não respondeu? Rode o sorteio novamente com um clique. Cada ganhador pode ser resorteado individualmente através de botões dedicados.

### 🖼️ Imagens Personalizadas
Suporte a banners personalizados no embed do sorteio através de URLs de imagem. Permite criar sorteios visualmente atraentes e profissionais.

### 🎨 Interface Moderna
Utiliza os novos componentes do Discord (LayoutView, Container, Sections) para criar uma interface moderna e organizada, proporcionando uma experiência visual superior.

## 🏗️ Arquitetura

O bot foi desenvolvido com uma arquitetura simples e eficiente:

*   **Código Único** - Toda a lógica está em `app.py`, facilitando manutenção e compreensão.
*   **Banco de Dados JSON** - Utiliza `data.json` para persistência, sem necessidade de configuração de banco de dados externo.
*   **Sistema de Views** - Interface baseada em componentes Discord modernos (LayoutView, Container, Sections).
*   **Modais Interativos** - Edição de dados através de formulários modais do Discord.
*   **Task Loop** - Verificação automática de sorteios em background.

## 🎯 Casos de Uso

### Para Servidores Pequenos
*   Sorteios simples de itens ou prêmios.
*   Eventos comunitários ocasionais.
*   Recompensas para membros ativos.

### Para Servidores Médios
*   Sorteios regulares de produtos ou serviços.
*   Eventos promocionais com múltiplos ganhadores.
*   Campanhas de engajamento com sorteios periódicos.

### Para Servidores Grandes
*   Sorteios em massa com centenas de participantes.
*   Eventos corporativos ou promocionais.
*   Sistema de recompensas integrado à comunidade.

## 🛠️ Tecnologias

*   **Python 3.8+** - Linguagem de programação moderna e versátil.
*   **discord.py** - Biblioteca oficial para interação com a API do Discord.
*   **python-dotenv** - Gerenciamento de variáveis de ambiente.
*   **JSON** - Armazenamento de dados em arquivo local.

## 🚀 Próximos Passos

Após entender as funcionalidades básicas:

1. **[Configuração](02-configuracao.md)** - Configure o bot para seu servidor
2. **[Comandos](03-comandos.md)** - Aprenda a usar os comandos disponíveis
3. **[Funcionalidades](04-funcionalidades.md)** - Explore todas as funcionalidades do bot
4. **[Persistência de Dados](05-persistencia.md)** - Entenda como os dados são armazenados
5. **[Deploy](06-deploy.md)** - Coloque seu bot online

---

**Discord Bot Sorteio** - A solução completa para sorteios no seu servidor Discord! 🎁✨
