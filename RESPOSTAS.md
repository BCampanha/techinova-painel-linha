# Respostas do LAB 01

Nome: Beatriz Campanha Silva

Matricula: -

Dupla (M2 em diante): João Facin Demutti

---

## M2 - Quem quebrou o painel

**Hash curto do commit que introduziu o erro:** 01ef93b

**Autor:** Tarcisio Melo

**Data:** 2026-06-15 22:38:00

**Linha alterada (antes e depois):**    

```
antes: return (leitura - 32) * 5 / 9;
depois: return leitura * 9 / 5 + 32;
```

---

## M3 - O segredo vazado

**O que voce esperava ver no `git status` e o que apareceu:**

Esperava ver a inclusão do arquivo .gitignore

Apareceu:
```
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .gitignore
```

**Depois do push, alguem que clonar o repositorio ainda consegue ler a chave?
Responda em duas linhas, explicando o motivo:**

Sim, em commits antigos. A chave ainda pode ser encontrada em versões do projeto que sejam anteriores a esse commit que excluiu o arquivo e o adicionou no .gitignore.

---

## M4 - Colisao

**O que significavam os marcadores que apareceram dentro do arquivo:**

- `<<<<<<<` : Versão atual (da main), ou Current Change
- `=======` : Separador entre as versões
- `>>>>>>>` : Versão de entrada (da branch painel-b), ou Incoming Change

**Qual pedaco veio de quem, e qual titulo voces decidiram manter:**

Pessoa A (Beatriz):
```
<<<<<<
<h1>Título da branch painel-a</h1>
```

Pessoa B (João):
```
>>>>>>
<h1>Título Sensacional Painel-B</h1>
```

Decidimos manter o título da B

---

## Casa - Incidente na linha 3

**Hash do commit que quebrou o painel:**

**Hash do commit de revert:**

**Por que `git revert` e nao `git reset` neste caso:**
