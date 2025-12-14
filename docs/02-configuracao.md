Para que o bot funcione corretamente, é necessário configurá-lo adequadamente. Esta seção aborda as configurações essenciais.

## Variáveis de Ambiente (`.env`)

Crie um arquivo `.env` na raiz do projeto com a seguinte variável:

```env
DISCORD_TOKEN=seu_token_do_bot_aqui
```

### 📋 Explicação das Variáveis

*   **`DISCORD_TOKEN`**: O token do seu bot Discord. Você pode obtê-lo no [Portal do Desenvolvedor Discord](https://discord.com/developers/applications).

### 🔐 Como Obter o Token do Bot

1. Acesse o [Discord Developer Portal](https://discord.com/developers/applications)
2. Crie uma nova aplicação ou selecione uma existente
3. Vá para a seção **"Bot"** no menu lateral
4. Clique em **"Reset Token"** se necessário
5. Copie o token e cole no arquivo `.env`

**⚠️ Importante:** Nunca compartilhe seu token com ninguém. Mantenha o arquivo `.env` seguro e adicione-o ao `.gitignore`.

## Estrutura de Arquivos

Após a configuração inicial, o bot criará automaticamente:

```
discord-bot-sorteio/
├── app.py              # Código principal do bot
├── .env                # Variáveis de ambiente (não versionado)
├── data.json           # Banco de dados JSON (criado automaticamente)
├── LICENSE             # Licença do projeto
└── README.md           # Documentação básica
```

## Permissões Necessárias

### No Portal do Desenvolvedor

No [Discord Developer Portal](https://discord.com/developers/applications), certifique-se de ativar:

1. **Message Content Intent** - Necessário para ler mensagens (embora o bot use principalmente Slash Commands, alguns recursos podem precisar desta permissão).

### No Servidor Discord

O bot precisa das seguintes permissões no servidor:

*   **Ver Canais** - Para visualizar os canais onde os sorteios serão criados
*   **Enviar Mensagens** - Para criar e atualizar mensagens de sorteio
*   **Inserir Links** - Para exibir imagens e links nos embeds
*   **Usar Comandos de Aplicação** - Para responder a comandos slash
*   **Gerenciar Mensagens** - Para editar mensagens de sorteio (opcional, mas recomendado)

### Link de Convite Recomendado

Use este link para convidar o bot com as permissões necessárias:

```
https://discord.com/api/oauth2/authorize?client_id=SEU_CLIENT_ID&permissions=274877906944&scope=bot%20applications.commands
```

Substitua `SEU_CLIENT_ID` pelo ID da sua aplicação (encontrado na seção "General Information" do Developer Portal).

## Instalação de Dependências

### Pré-requisitos

*   Python 3.8 ou superior
*   pip (gerenciador de pacotes Python)

### Instalação

```bash
# Instale as bibliotecas necessárias
pip install discord.py python-dotenv
```

Ou usando um arquivo `requirements.txt`:

```bash
pip install -r requirements.txt
```

### Arquivo requirements.txt (Recomendado)

Crie um arquivo `requirements.txt` na raiz do projeto:

```txt
discord.py>=2.3.0
python-dotenv>=1.0.0
```

## Executando o Bot

### Modo Desenvolvimento

```bash
python app.py
```

### Verificação de Funcionamento

Após iniciar o bot, você deve ver no console:

```
Bot logado como NomeDoBot#1234
Sincronizados 2 comandos slash.
```

Isso indica que:
*   O bot conectou-se ao Discord com sucesso
*   Os comandos slash foram registrados
*   O sistema de verificação de sorteios foi iniciado

## Configuração Inicial do Servidor

1. **Convide o bot** para seu servidor usando o link de convite
2. **Verifique as permissões** - Certifique-se de que o bot tem acesso aos canais onde você deseja criar sorteios
3. **Teste o comando** - Use `/sorteio` em um canal para criar seu primeiro sorteio

## Solução de Problemas Comuns

### Bot não responde aos comandos

*   Verifique se o token está correto no arquivo `.env`
*   Confirme que o bot está online (status verde no Discord)
*   Verifique se os comandos foram sincronizados (veja a mensagem no console)

### Erro ao criar sorteio

*   Verifique se o bot tem permissão para enviar mensagens no canal
*   Confirme que você tem permissão de administrador (necessário para criar sorteios)
*   Verifique os logs do console para mensagens de erro específicas

### Sorteios não finalizam automaticamente

*   Verifique se o bot está rodando continuamente
*   Confirme que o arquivo `data.json` existe e está acessível
*   Verifique os logs do console para erros na task de verificação

## Próximos Passos

Após configurar o bot:

1. **[Comandos](03-comandos.md)** - Aprenda a usar os comandos disponíveis
2. **[Funcionalidades](04-funcionalidades.md)** - Explore todas as funcionalidades
3. **[Deploy](06-deploy.md)** - Coloque seu bot online em produção

---

**Configuração concluída!** Seu bot está pronto para criar sorteios! 🎉
