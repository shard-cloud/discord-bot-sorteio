Esta seção descreve todos os comandos disponíveis no bot e como utilizá-los.

## 📋 Comandos Disponíveis

O bot possui **2 comandos slash** principais:

### `/sorteio`

Cria um novo painel de sorteio configurável.

**Permissões:** Apenas administradores do servidor podem usar este comando.

**Uso:**
```
/sorteio
```

**O que acontece:**
1. O bot cria uma mensagem com um painel visual de configuração
2. A mensagem é visível para todos, mas apenas administradores podem interagir
3. O painel permite configurar todos os aspectos do sorteio antes de iniciá-lo

**Exemplo:**
```
Usuário: /sorteio
Bot: Criando painel de sorteio... (mensagem efêmera)
     [Painel visual aparece no canal]
```

### `/sortearagora`

Finaliza um sorteio imediatamente, sem esperar o tempo programado.

**Permissões:** Apenas administradores do servidor podem usar este comando.

**Parâmetros:**
*   `message_id` (obrigatório) - O ID da mensagem do sorteio que deseja finalizar

**Uso:**
```
/sortearagora message_id:123456789012345678
```

**Como obter o ID da mensagem:**
1. Ative o Modo Desenvolvedor no Discord (Configurações > Avançado > Modo Desenvolvedor)
2. Clique com o botão direito na mensagem do sorteio
3. Selecione "Copiar ID"
4. Cole o ID no comando

**O que acontece:**
1. O bot verifica se o sorteio existe e está ativo
2. Se válido, o sorteio é finalizado imediatamente
3. Os ganhadores são selecionados e anunciados
4. O painel é atualizado com os resultados

**Exemplo:**
```
Usuário: /sortearagora message_id:123456789012345678
Bot: Encerrando sorteio 123456789012345678... (mensagem efêmera)
     [Sorteio é finalizado e ganhadores são anunciados]
```

## 🎛️ Controles do Painel de Sorteio

Além dos comandos slash, o bot oferece controles interativos através de botões e modais:

### Botões de Edição (Modo Setup)

Quando um sorteio está em modo de configuração, os seguintes botões estão disponíveis:

#### ✏️ Editar Título
Abre um modal para editar o título do sorteio.

#### 📜 Editar Regras
Abre um modal para editar as regras de participação (suporta Markdown).

#### 🏆 Editar Prêmio
Abre um modal para editar a descrição do prêmio (suporta Markdown).

#### 🖼️ Editar Imagem
Abre um modal para inserir a URL de uma imagem de banner.

#### ⏱️ Editar Duração
Abre um modal para definir quantos dias o sorteio vai durar.

#### 👥 Editar Ganhadores
Abre um modal para definir quantos ganhadores serão sorteados.

### Botão de Iniciar

#### ▶️ Iniciar
Disponível apenas no modo setup. Inicia o sorteio e libera a participação.

**O que acontece:**
*   O status muda para "Running"
*   O cronômetro começa a contar
*   O botão "Participar" é liberado para todos os membros
*   Os botões de edição são ocultados

### Botão de Participação

#### 🎉 Participar
Disponível apenas quando o sorteio está rodando. Permite que membros entrem no sorteio.

**O que acontece:**
*   O usuário é adicionado à lista de participantes
*   O contador de participantes é atualizado
*   Uma mensagem de confirmação é enviada (efêmera)

**Limitações:**
*   Cada usuário só pode participar uma vez por sorteio
*   Se tentar participar novamente, receberá uma mensagem informando que já está participando

### Botão de Reroll

#### 🔄 Resortear
Disponível apenas após o sorteio ser finalizado. Permite sortear um novo ganhador para substituir um ganhador específico.

**Permissões:** Apenas administradores podem usar.

**O que acontece:**
*   Um novo ganhador é selecionado aleatoriamente entre os participantes restantes
*   O ganhador anterior é substituído
*   O painel é atualizado com o novo ganhador
*   Uma mensagem de confirmação é enviada (efêmera)

## 📝 Formatação Markdown

Nos campos de **Regras** e **Prêmio**, você pode usar formatação Markdown do Discord:

### Formatação Básica

| Estilo | Como digitar | Resultado |
|--------|--------------|-----------|
| **Negrito** | `**Texto**` | **Texto** |
| *Itálico* | `*Texto*` ou `_Texto_` | *Texto* |
| __Sublinhado__ | `__Texto__` | __Texto__ |
| ~~Riscado~~ | `~~Texto~~` | ~~Texto~~ |
| Spoiler | `\|\|Texto Oculto\|\|` | ||Texto Oculto|| |

### Citações

```
> Texto citado em uma linha
```

```
>>> Texto citado em múltiplas linhas
```

### Links

```
[Texto do link](https://exemplo.com)
```

### Listas

```
1. Item um
2. Item dois
3. Item três
```

```
- Item um
- Item dois
- Item três
```

## 🎨 Exemplos de Uso

### Exemplo 1: Sorteio Simples

1. Execute `/sorteio`
2. Clique em "✏️ Editar Título" e digite: `Sorteio de Nitro`
3. Clique em "🏆 Editar Prêmio" e digite: `1 mês de Discord Nitro`
4. Clique em "⏱️ Editar Duração" e digite: `7` (dias)
5. Clique em "▶️ Iniciar"

### Exemplo 2: Sorteio com Regras Detalhadas

1. Execute `/sorteio`
2. Configure título e prêmio
3. Clique em "📜 Editar Regras" e digite:
   ```
   **Regras para participar:**
   
   1. ✅ Ser membro do servidor há pelo menos 7 dias
   2. ✅ Ter pelo menos 5 mensagens enviadas
   3. ✅ Não estar mutado ou banido
   
   > Boa sorte a todos! 🍀
   ```
4. Inicie o sorteio

### Exemplo 3: Sorteio com Múltiplos Ganhadores

1. Execute `/sorteio`
2. Configure título, prêmio e duração
3. Clique em "👥 Editar Ganhadores" e digite: `3`
4. Inicie o sorteio
5. Quando finalizar, 3 ganhadores serão sorteados

## ⚠️ Limitações e Observações

*   **Permissões:** Apenas administradores podem criar e gerenciar sorteios
*   **Participação:** Cada usuário só pode participar uma vez por sorteio
*   **Duração Mínima:** O sorteio precisa ter pelo menos 1 dia de duração
*   **Ganhadores:** Deve haver pelo menos 1 ganhador
*   **Participantes:** Se houver menos participantes que ganhadores solicitados, todos os participantes serão selecionados como ganhadores

## Próximos Passos

Agora que você conhece os comandos:

1. **[Funcionalidades](04-funcionalidades.md)** - Explore todas as funcionalidades em detalhes
2. **[Persistência de Dados](05-persistencia.md)** - Entenda como os dados são armazenados
3. **[Deploy](06-deploy.md)** - Coloque seu bot online

---

**Comandos configurados!** Você está pronto para criar seus primeiros sorteios! 🎁
