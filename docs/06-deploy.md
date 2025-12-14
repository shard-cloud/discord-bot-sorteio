Esta seção descreve como colocar seu bot Discord de Sorteios online em produção, incluindo deploy na ShardCloud e em servidor próprio.

## ☁️ Deploy na ShardCloud (Recomendado)

A ShardCloud é uma plataforma especializada em hospedagem de bots Discord que oferece deploy simplificado e gerenciamento automático.

### 🎯 Vantagens da ShardCloud
- **Deploy Automático** - Upload e configuração em minutos
- **Gerenciamento Simplificado** - Interface web intuitiva
- **Escalabilidade Automática** - Recursos ajustados conforme necessário
- **Monitoramento Integrado** - Logs e métricas em tempo real
- **Backup Automático** - Proteção de dados garantida
- **Suporte 24/7** - Suporte técnico especializado

### 📋 Pré-requisitos
- Bot Discord criado no [Portal do Desenvolvedor](https://discord.com/developers/applications)
- Conta na [ShardCloud](https://shardcloud.app)
- Python 3.8+ (gerenciado automaticamente pela ShardCloud)

### 🚀 Passos para Deploy

#### 1. Preparar o Projeto
```bash
# Certifique-se de que o projeto está completo
# Verifique se todos os arquivos estão presentes:
# - app.py
# - requirements.txt (ou crie um)
# - .env.example
# - README.md
```

#### 2. Criar arquivo requirements.txt
Crie um arquivo `requirements.txt` na raiz do projeto:

```txt
discord.py>=2.3.0
python-dotenv>=1.0.0
```

#### 3. Configurar Variáveis de Ambiente
Configure as variáveis de ambiente no painel da ShardCloud:

**Variáveis Obrigatórias:**
```env
DISCORD_TOKEN=seu_token_do_bot
```

**Variáveis Opcionais:**
```env
# Nenhuma variável opcional é obrigatória para funcionamento básico
```

#### 4. Arquivo de Configuração ShardCloud
Crie um arquivo `.shardcloud` (ou `.shardcloud.example`):

```ini
DISPLAY_NAME=Discord Bot Sorteio
MAIN=app.py
MEMORY=256
VERSION=python3.11
DESCRIPTION=Bot de sorteios para servidores do Discord.
```

**Configurações Recomendadas:**
*   **MEMORY**: 256MB é suficiente para a maioria dos servidores. Aumente para 512MB se tiver muitos sorteios simultâneos (>50).
*   **VERSION**: Use `python3.11` ou `python3.10` para versões estáveis.

#### 5. Fazer Upload na ShardCloud
1. Acesse o painel da ShardCloud
2. Clique em "Novo Projeto" ou "Upload Projeto"
3. Faça upload do arquivo `.zip` do projeto (ou conecte via Git)
4. Configure as variáveis de ambiente no painel:
   *   `DISCORD_TOKEN` - Token do bot
5. Verifique se o arquivo `.shardcloud` está presente (ou renomeie `.shardcloud.example` para `.shardcloud`)
6. Clique em "Deploy" ou "Iniciar"

#### 6. Configurar Recursos

Para diferentes tamanhos de servidor:

```ini
# Para servidores pequenos (até 1000 membros)
MEMORY=256
CPU=0.5

# Para servidores médios (1000-5000 membros)
MEMORY=512
CPU=1.0

# Para servidores grandes (5000+ membros)
MEMORY=1024
CPU=2.0
```

### 🔧 Configuração Avançada na ShardCloud

#### Variáveis de Ambiente no Painel
Configure no painel da ShardCloud:

```env
# Variáveis obrigatórias
DISCORD_TOKEN=seu_token_do_bot

# Variáveis opcionais (se necessário)
PYTHONUNBUFFERED=1
```

#### Configuração de Recursos
Ajuste conforme necessário no painel:
*   **Memória**: 256MB - 2048MB (recomendado: 256MB)
*   **CPU**: 0.5 - 4.0 cores (recomendado: 0.5)

### 📊 Monitoramento na ShardCloud

#### Métricas Disponíveis
- **CPU Usage** - Uso de CPU em tempo real
- **Memory Usage** - Uso de memória
- **Network** - Tráfego de rede
- **Uptime** - Tempo de funcionamento
- **Logs** - Logs em tempo real

#### Alertas Automáticos
- **Alto uso de CPU** - Notificação quando CPU > 80%
- **Alto uso de memória** - Notificação quando RAM > 90%
- **Bot offline** - Notificação quando bot desconecta
- **Erros críticos** - Notificação de erros importantes

## 🖥️ Deploy em Servidor Próprio (Avançado)

Para usuários que preferem ter controle total sobre a infraestrutura.

### 🎯 Pré-requisitos
- Servidor VPS ou dedicado
- Python 3.8 ou superior
- Gerenciador de processos (PM2 com python ou systemd)

### 🚀 Passos para Deploy

#### 1. Preparar o Servidor
```bash
# Atualizar sistema (Ubuntu/Debian)
sudo apt update && sudo apt upgrade -y

# Instalar Python 3.11
sudo apt install python3.11 python3.11-venv python3-pip -y

# Verificar instalação
python3 --version
pip3 --version
```

#### 2. Configurar o Projeto
```bash
# Clonar repositório ou fazer upload dos arquivos
git clone <url_do_repositorio>
cd discord-bot-sorteio

# Criar ambiente virtual
python3 -m venv venv
source venv/bin/activate  # No Windows: venv\Scripts\activate

# Instalar dependências
pip install -r requirements.txt

# Configurar variáveis de ambiente
cp .env.example .env
nano .env
```

Edite o arquivo `.env`:
```env
DISCORD_TOKEN=seu_token_do_bot
```

#### 3. Configurar PM2 (Recomendado)

**Instalar PM2:**
```bash
# Instalar Node.js (necessário para PM2)
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Instalar PM2 globalmente
sudo npm install -g pm2

# Instalar módulo Python para PM2
pm2 install pm2-python
```

**Criar arquivo ecosystem.config.js:**
```javascript
module.exports = {
  apps: [{
    name: 'discord-bot-sorteio',
    script: 'app.py',
    interpreter: 'python3',
    instances: 1,
    autorestart: true,
    watch: false,
    max_memory_restart: '512M',
    env: {
      PYTHONUNBUFFERED: '1'
    },
    error_file: './logs/err.log',
    out_file: './logs/out.log',
    log_date_format: 'YYYY-MM-DD HH:mm:ss Z'
  }]
};
```

**Iniciar com PM2:**
```bash
# Criar pasta de logs
mkdir -p logs

# Iniciar bot
pm2 start ecosystem.config.js

# Salvar configuração
pm2 save

# Configurar para iniciar automaticamente no boot
pm2 startup
# Siga as instruções exibidas

# Ver logs
pm2 logs discord-bot-sorteio

# Ver status
pm2 status
```

#### 4. Configurar systemd (Alternativa)

Crie um arquivo de serviço `/etc/systemd/system/discord-bot-sorteio.service`:

```ini
[Unit]
Description=Discord Bot Sorteio
After=network.target

[Service]
Type=simple
User=seu_usuario
WorkingDirectory=/caminho/para/discord-bot-sorteio
Environment="PATH=/caminho/para/venv/bin"
ExecStart=/caminho/para/venv/bin/python3 app.py
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

**Gerenciar serviço:**
```bash
# Recarregar systemd
sudo systemctl daemon-reload

# Iniciar serviço
sudo systemctl start discord-bot-sorteio

# Habilitar no boot
sudo systemctl enable discord-bot-sorteio

# Ver status
sudo systemctl status discord-bot-sorteio

# Ver logs
sudo journalctl -u discord-bot-sorteio -f
```

#### 5. Configurar Firewall (Opcional)
```bash
# Permitir apenas conexões necessárias
sudo ufw allow 22/tcp  # SSH
sudo ufw enable
```

### 🔧 Configuração Avançada

#### Configuração de Logs
```bash
# PM2 - Ver logs em tempo real
pm2 logs discord-bot-sorteio

# PM2 - Ver apenas erros
pm2 logs discord-bot-sorteio --err

# PM2 - Limpar logs
pm2 flush

# systemd - Ver logs
sudo journalctl -u discord-bot-sorteio -f
```

#### Configuração de Backup
Crie um script de backup (`backup.sh`):

```bash
#!/bin/bash
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="/backup/discord-bot-sorteio"
mkdir -p $BACKUP_DIR

# Backup do data.json
cp /caminho/para/discord-bot-sorteio/data.json $BACKUP_DIR/data_$DATE.json

# Backup completo (opcional)
tar -czf $BACKUP_DIR/bot_$DATE.tar.gz /caminho/para/discord-bot-sorteio

# Manter apenas últimos 7 dias
find $BACKUP_DIR -name "*.json" -mtime +7 -delete
find $BACKUP_DIR -name "*.tar.gz" -mtime +7 -delete
```

Torne executável e adicione ao crontab:
```bash
chmod +x backup.sh
crontab -e
# Adicione: 0 2 * * * /caminho/para/backup.sh
```

#### Configuração de Monitoramento
```bash
# Instalar ferramentas de monitoramento
sudo apt install htop iotop nethogs

# Monitorar recursos
htop
```

## 🐳 Deploy com Docker (Opcional)

### 📋 Pré-requisitos
- Docker instalado
- Docker Compose instalado (opcional)

### 🚀 Configuração Docker

#### Dockerfile
Crie um arquivo `Dockerfile`:

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Instalar dependências do sistema
RUN apt-get update && apt-get install -y \
    && rm -rf /var/lib/apt/lists/*

# Copiar requirements e instalar dependências
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copiar código
COPY . .

# Criar diretório para data.json
RUN mkdir -p /app/data

# Variáveis de ambiente
ENV PYTHONUNBUFFERED=1

# Comando para executar
CMD ["python", "app.py"]
```

#### docker-compose.yml
Crie um arquivo `docker-compose.yml`:

```yaml
version: '3.8'

services:
  bot:
    build: .
    environment:
      - DISCORD_TOKEN=${DISCORD_TOKEN}
    volumes:
      - ./data.json:/app/data.json
    restart: unless-stopped
```

#### Deploy com Docker
```bash
# Construir e iniciar
docker-compose up -d

# Ver logs
docker-compose logs -f bot

# Parar
docker-compose down

# Reconstruir após mudanças
docker-compose up -d --build
```

## 🔧 Configuração de Produção

### ⚙️ Configurações Essenciais

#### Variáveis de Ambiente
```env
# Produção
DISCORD_TOKEN=seu_token_do_bot
PYTHONUNBUFFERED=1
```

#### Estrutura de Arquivos
```
discord-bot-sorteio/
├── app.py
├── requirements.txt
├── .env
├── data.json          # Criado automaticamente
├── logs/              # Logs do PM2 (se usar)
└── ecosystem.config.js  # Configuração PM2 (se usar)
```

### 📊 Monitoramento e Logs

#### Configuração de Logs do PM2
```bash
# Instalar rotação de logs
pm2 install pm2-logrotate

# Configurar rotação
pm2 set pm2-logrotate:max_size 10M
pm2 set pm2-logrotate:retain 7
pm2 set pm2-logrotate:compress true
```

#### Monitoramento de Saúde
O bot não possui endpoint de saúde HTTP, mas você pode monitorar:
*   **Status do PM2**: `pm2 status`
*   **Logs**: `pm2 logs`
*   **Uso de Recursos**: `pm2 monit`

## 🚨 Troubleshooting

### ❌ Problemas Comuns

#### Bot não conecta
*   Verifique se o token está correto no `.env`
*   Confirme se o bot tem as permissões necessárias
*   Verifique se o servidor está acessível
*   Confira os logs para erros específicos

#### Erros de memória
*   Aumente a memória alocada (ShardCloud) ou `max_memory_restart` (PM2)
*   Verifique se há vazamentos de memória
*   Configure restart automático

#### Erros de importação
*   Verifique se todas as dependências estão instaladas: `pip install -r requirements.txt`
*   Confirme que está usando o ambiente virtual correto
*   Verifique a versão do Python (deve ser 3.8+)

#### Comandos não aparecem
*   Os comandos slash podem levar até 1 hora para aparecer globalmente
*   Verifique se o bot está online
*   Confira os logs para erros de sincronização

#### data.json não é criado
*   Verifique permissões de escrita no diretório
*   Confirme que o bot tem acesso ao sistema de arquivos
*   Verifique os logs para erros de criação de arquivo

### 🔧 Soluções

#### Verificar Status
```bash
# PM2
pm2 status
pm2 logs discord-bot-sorteio

# Docker
docker-compose ps
docker-compose logs bot

# systemd
sudo systemctl status discord-bot-sorteio
sudo journalctl -u discord-bot-sorteio -f

# ShardCloud
# Verificar no painel da ShardCloud
```

#### Reiniciar Bot
```bash
# PM2
pm2 restart discord-bot-sorteio

# Docker
docker-compose restart bot

# systemd
sudo systemctl restart discord-bot-sorteio

# ShardCloud
# Reiniciar via painel
```

#### Verificar Logs
```bash
# PM2
pm2 logs discord-bot-sorteio --lines 100

# Docker
docker-compose logs -f bot

# systemd
sudo journalctl -u discord-bot-sorteio -n 100 -f

# ShardCloud
# Ver logs no painel
```

#### Verificar Dependências
```bash
# Verificar instalação
pip list

# Reinstalar dependências
pip install -r requirements.txt --upgrade

# Verificar versão do Python
python3 --version
```

## 📈 Otimização de Performance

### 🚀 Otimizações Gerais

#### Configuração de Python
```bash
# Variáveis de ambiente para otimização
export PYTHONUNBUFFERED=1
export PYTHONDONTWRITEBYTECODE=1
```

#### Configuração de PM2
```javascript
// ecosystem.config.js
module.exports = {
  apps: [{
    name: 'discord-bot-sorteio',
    script: 'app.py',
    interpreter: 'python3',
    instances: 1,
    exec_mode: 'fork',
    max_memory_restart: '512M',
    node_args: '--max-old-space-size=512'
  }]
};
```

### 📊 Monitoramento de Performance

#### Métricas Importantes
- **CPU Usage** - Uso de CPU
- **Memory Usage** - Uso de memória
- **Network I/O** - Tráfego de rede
- **File I/O** - Operações de leitura/escrita do data.json
- **Response Time** - Tempo de resposta dos comandos

#### Alertas de Performance
- **Alto uso de CPU** - CPU > 80%
- **Alto uso de memória** - RAM > 90%
- **Muitas operações de arquivo** - I/O > 1000/min
- **Bot offline** - Bot desconectado do Discord

## 🔐 Segurança

### Boas Práticas

*   **Nunca compartilhe o token**: Mantenha o `.env` seguro e nunca o commite no Git
*   **Use variáveis de ambiente**: Sempre use variáveis de ambiente para dados sensíveis
*   **Backup regular**: Faça backup regular do arquivo `data.json`
*   **Atualizações**: Mantenha o Python e dependências atualizadas
*   **Permissões mínimas**: Dê ao bot apenas as permissões necessárias
*   **Proteção de arquivos**: Configure permissões adequadas para `data.json`

### Checklist de Segurança

- [ ] Token do bot está em variável de ambiente
- [ ] `.env` está no `.gitignore`
- [ ] `data.json` tem permissões adequadas (não world-readable)
- [ ] Permissões do bot são mínimas necessárias
- [ ] Logs não contêm informações sensíveis
- [ ] Dependências estão atualizadas
- [ ] Sistema operacional está atualizado

---

**Deploy completo e otimizado para seu bot Discord de Sorteios!** 🚀✨
