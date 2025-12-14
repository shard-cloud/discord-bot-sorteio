Esta seção explica como o bot armazena e gerencia dados dos sorteios.

## 💾 Sistema de Armazenamento

O bot utiliza um arquivo **JSON** local (`data.json`) para armazenar todos os dados dos sorteios. Esta abordagem oferece simplicidade e portabilidade sem necessidade de configuração de banco de dados externo.

## 📁 Estrutura do Arquivo `data.json`

O arquivo é criado automaticamente na primeira execução do bot e possui a seguinte estrutura:

```json
{
  "giveaways": {
    "123456789012345678": {
      "channel_id": 987654321098765432,
      "title": "Sorteio Incrível",
      "rules": "1 - Entre no servidor\n2 - Clique em participar",
      "prize": "Prêmio Surpresa",
      "image_url": "https://exemplo.com/imagem.jpg",
      "duration_days": 5,
      "end_timestamp": 1704067200,
      "winners_count": 1,
      "status": "running",
      "participants": [123456789, 987654321],
      "winners": [123456789]
    }
  }
}
```

### Campos Explicados

#### Identificação
*   **Chave do objeto** - ID da mensagem do sorteio (string)
*   `channel_id` - ID do canal onde o sorteio foi criado

#### Configuração do Sorteio
*   `title` - Título do sorteio
*   `rules` - Regras de participação (suporta Markdown)
*   `prize` - Descrição do prêmio (suporta Markdown)
*   `image_url` - URL da imagem de banner
*   `duration_days` - Duração em dias
*   `end_timestamp` - Timestamp Unix de quando o sorteio termina
*   `winners_count` - Quantidade de ganhadores

#### Estado e Dados
*   `status` - Status atual: `"setup"`, `"running"` ou `"ended"`
*   `participants` - Lista de IDs de usuários participantes (array de inteiros)
*   `winners` - Lista de IDs de usuários ganhadores (array de inteiros)

## 🔄 Estados do Sorteio

### `"setup"`
Sorteio está sendo configurado. Ainda não está aberto para participação.

**Características:**
*   Botões de edição visíveis
*   Botão "Participar" não disponível
*   Pode ser editado livremente
*   Não é verificado pelo timer automático

### `"running"`
Sorteio está ativo e aceitando participantes.

**Características:**
*   Botões de edição ocultos
*   Botão "Participar" disponível
*   Timer contando regressivamente
*   Verificado periodicamente pelo sistema automático

### `"ended"`
Sorteio foi finalizado e os ganhadores foram selecionados.

**Características:**
*   Botão "Participar" removido
*   Ganhadores exibidos
*   Botões de reroll disponíveis
*   Não é mais verificado pelo timer

## 🛠️ Classe Database

O bot utiliza uma classe `Database` para gerenciar todas as operações de leitura e escrita.

### Métodos Principais

#### `load()`
Carrega todos os dados do arquivo JSON.

```python
data = db.load()
# Retorna: {"giveaways": {...}}
```

#### `save(data)`
Salva dados no arquivo JSON.

```python
db.save({"giveaways": {...}})
```

#### `get_giveaway(message_id)`
Obtém dados de um sorteio específico.

```python
giveaway_data = db.get_giveaway("123456789012345678")
# Retorna: {...} ou None se não existir
```

#### `update_giveaway(message_id, update_data)`
Atualiza dados de um sorteio específico.

```python
db.update_giveaway("123456789012345678", {
    "title": "Novo Título",
    "status": "running"
})
```

#### `add_participant(message_id, user_id)`
Adiciona um participante a um sorteio.

```python
success = db.add_participant("123456789012345678", 123456789)
# Retorna: True se adicionado, False se já estava participando
```

#### `end_giveaway_db(message_id)`
Marca um sorteio como finalizado sem apagar os dados.

```python
db.end_giveaway_db("123456789012345678")
```

## 🔐 Persistência e Recuperação

### Recuperação Após Reinício

O bot foi projetado para ser resiliente a reinicializações:

1. **Ao iniciar:** O bot carrega todos os sorteios do `data.json`
2. **Task de verificação:** Verifica periodicamente sorteios com status `"running"`
3. **Atualização:** Atualiza mensagens e finaliza sorteios que atingiram o prazo
4. **Consistência:** Mantém o banco de dados sincronizado com o estado real

### Tratamento de Mensagens Deletadas

Se uma mensagem de sorteio for deletada:

1. O evento `on_message_delete` é disparado
2. O bot verifica se a mensagem era um sorteio ativo
3. Marca o sorteio como `"ended"` no banco de dados
4. Previne tentativas futuras de atualizar a mensagem

### Sincronização de Dados

O bot mantém sincronização entre:
*   **Banco de dados** (`data.json`)
*   **Mensagens Discord** (painel visual)
*   **Estado em memória** (durante execução)

## 📊 Gerenciamento de Participantes

### Armazenamento
*   Participantes são armazenados como array de inteiros
*   IDs são padronizados como inteiros (não strings)
*   Prevenção de duplicatas no momento da adição

### Validação
*   Verificação de duplicatas antes de adicionar
*   Suporte a IDs como inteiro ou string (conversão automática)
*   Validação de existência do sorteio

## 🔄 Operações de Atualização

### Atualização Parcial
O método `update_giveaway` permite atualizar apenas campos específicos:

```python
# Atualiza apenas o título, mantendo outros campos
db.update_giveaway(message_id, {"title": "Novo Título"})
```

### Atualização Completa
Para atualizar múltiplos campos:

```python
db.update_giveaway(message_id, {
    "title": "Novo Título",
    "status": "running",
    "end_timestamp": 1704067200
})
```

## 💡 Boas Práticas

### Backup
*   Faça backup regular do arquivo `data.json`
*   Armazene backups em local seguro
*   Considere backups automáticos em produção

### Migração
*   Para migrar dados entre servidores, copie o arquivo `data.json`
*   Certifique-se de que os IDs de canal e mensagem são válidos no novo servidor
*   Verifique permissões do bot no novo servidor

### Manutenção
*   Periodicamente, limpe sorteios antigos do arquivo (opcional)
*   Monitore o tamanho do arquivo (pode crescer com muitos sorteios)
*   Considere implementar limpeza automática de sorteios muito antigos

## 🚨 Limitações e Considerações

### Limitações do Sistema JSON
*   **Escalabilidade:** Para muitos sorteios simultâneos, considere migrar para banco de dados
*   **Concorrência:** Escrita simultânea pode causar problemas (raramente ocorre)
*   **Tamanho:** Arquivos muito grandes podem ser lentos para ler/escrever

### Quando Considerar Migração
*   Mais de 100 sorteios ativos simultaneamente
*   Necessidade de consultas complexas
*   Requisitos de alta disponibilidade
*   Necessidade de backup automático

### Alternativas Sugeridas
*   **SQLite** - Banco de dados local simples
*   **PostgreSQL** - Banco de dados robusto e escalável
*   **MongoDB** - Banco de dados NoSQL flexível

## 📝 Exemplo de Migração para SQLite

Se decidir migrar para SQLite no futuro:

```python
import sqlite3

conn = sqlite3.connect('giveaways.db')
cursor = conn.cursor()

cursor.execute('''
    CREATE TABLE IF NOT EXISTS giveaways (
        message_id TEXT PRIMARY KEY,
        channel_id INTEGER,
        title TEXT,
        rules TEXT,
        prize TEXT,
        image_url TEXT,
        duration_days INTEGER,
        end_timestamp INTEGER,
        winners_count INTEGER,
        status TEXT,
        participants TEXT,
        winners TEXT
    )
''')
```

## Próximos Passos

Agora que você entende a persistência de dados:

1. **[Deploy](06-deploy.md)** - Coloque seu bot online em produção

---

**Persistência compreendida!** Seus dados estão seguros e organizados! 💾
