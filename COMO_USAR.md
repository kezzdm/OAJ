# 🎵 OAJ Ritmo Challenge - Treino Auditivo

## ✨ Novo Conceito:

Em vez de apenas ler perguntas, agora o usuário **OUVE** um trecho da música e precisa **IDENTIFICAR as figuras rítmicas**!

### 🎧 Como Funciona:

1. **Escolhe seu instrumento e a música**
2. **Clica em "TOCAR"** - Ouve um trecho curto de sua partitura
3. **Identifica qual figura rítmica ouviu** (Semínima? Colcheia? Semicolcheia?)
4. **Acerta e aprende** - Conecta o que lê na partitura com o que toca

---

## 📁 Arquivos Necessários (2):

1. **index.html** - App principal
2. **exercicios_auditivos.json** - Banco de exercícios com dados reais

**Ambos devem estar na MESMA PASTA!**

---

## 🚀 Como Usar:

### Opção 1: Abrir Direto (Mais Rápido)
```
1. Baixe index.html
2. Baixe exercicios_auditivos.json
3. Coloque os 2 na mesma pasta
4. Duplo clique em index.html
5. Pronto! Funciona offline
```

### Opção 2: Deploy Online
```
1. Upload os 2 arquivos para GitHub
2. Ativa GitHub Pages
3. Compartilha o link: https://seu-usuario.github.io/seu-repo/
```

### Opção 3: Netlify/Vercel
```
1. Conecta seu GitHub
2. Deploy automático
3. Domínio gerado automaticamente
```

---

## 🎯 O Que o App Oferece:

### Para o Usuário:
✅ **Treino auditivo** - Ouve e identifica figuras
✅ **Sintetizado em tempo real** - Sons gerados dinamicamente
✅ **Feedback imediato** - Acertou ou errou?
✅ **Pontuação** - 100pts acerto 1ª vez, 50pts 2ª, etc
✅ **Score por sessão** - Acompanha progresso

### Para o Professor:
✅ **Dados reais das partituras** - Exercícios baseados em dados XML
✅ **45 combinações** - 5 músicas × 9 instrumentos
✅ **Customizável** - Fácil adicionar mais músicas

---

## 🔊 Exercícios Gerados:

Para cada instrumento/música, 3 tipos de exercícios:

1. **Identify Figure** - Ouça e diga qual figura é
2. **Rhythm Pattern** - Padrão rítmico de um compasso
3. **Fastest Figure** - Qual é a figura mais rápida?

---

## 📊 Dados Inclusos:

- ✅ Armageddon (9 instrumentos)
- ✅ Castelo Forte (9 instrumentos)
- ✅ Fairest Lord Jesus (9 instrumentos)
- ✅ The Holy City (9 instrumentos)
- ✅ O Lírio Ressurgiu (7 instrumentos)

**Total: 43 combinações diferentes de treino!**

---

## 🎵 Figuras Rítmicas Treinadas:

Cada exercício trabalha com:
- **Semibreve** (4 tempos)
- **Mínima** (2 tempos)
- **Semínima** (1 tempo)
- **Colcheia** (1/2 tempo)
- **Semicolcheia** (1/4 de tempo)

---

## 🎧 Como o Áudio Funciona:

- Som sintetizado (não é reprodução de áudio pré-gravado)
- Gerado dinamicamente baseado nas figuras reais
- Cada figura tem duração correta em BPM 120
- Frequências variadas para diferenciar as notas

---

## 💡 Dicas:

1. **Comece fácil** - Comece com músicas que conhece bem
2. **Repita** - Clique "TOCAR NOVAMENTE" para escutar de novo
3. **Sem pressa** - Pode escutar quantas vezes quiser
4. **Relacione** - Veja a visualização rítmica enquanto ouve

---

## 🔧 Customização:

### Adicionar Mais Músicas:
1. Processe os XMLs com o script Python
2. Atualize `exercicios_auditivos.json`
3. App reconhecerá automaticamente!

### Mudar Velocidade (BPM):
No arquivo HTML, procure `synthesizeRhythm(figures, 120)` e mude o 120 para outro valor (80, 100, 140, etc)

---

## 🎯 Objetivo Final:

Ajudar os músicos da OAJ a:
1. **Ler melhor** - Identificar figuras na partitura
2. **Tocar melhor** - Sincronizar tempo correto
3. **Escutar melhor** - Reconhecer figuras pelo som
4. **Aprender conexão** - Leitura + Som + Execução

---

**Desenvolvido com Opus 4.6 ✨**
**Orquestra Adventista de Jequié**
**Abril 2026**

