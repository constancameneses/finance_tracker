Mural: [https\://app.mural.co/t/artofsoftware8784/m/artofsoftware8784/1796204841705/81892ac05a6ba9454a06131efd7e1d2049d35b9e](https://app.mural.co/t/artofsoftware8784/m/artofsoftware8784/1796204841705/81892ac05a6ba9454a06131efd7e1d2049d35b9e)

# Promps

## Ideia

Vamos fazer brainstorming de uma especificação (Spec Driven Development) para: \[IDEIA DO PROJETO\]

 Regras:  
 \- Não escrevas código nem cries ficheiros. Só falamos do que o produto deve fazer e porquê, não de como se implementa.  
 \- Faz-me as perguntas sempre com a ferramenta AskUserQuestion, poucas de cada vez, com opções concretas.  
 \- Depois de cada resposta, resume o que já decidimos e aponta o que ainda está vago.

 Cobre, por esta ordem: o problema, os utilizadores, o que entra e o que fica de fora, as funcionalidades e como sabemos que estão bem feitas.

 No fim, escreve a especificação em Markdown aqui na conversa.

## Questoes

Marca as questões que eu ainda não respondi como questões em aberto na propria spec.

## Representação Visual

Cria-me uma representação visual simples, num ficheiro html, curta, com principalmente blocos visuais, diagramas, icones, que represente o que discutimos até agora.

## Spec Structure

Here is the list of concepts that are important to consider when creating a spec:

Stack Tecnologica
Metodologia e workflow
como fazer deploy
Padrões de segurança, privacidade, desempenho e acessibilidade
Definir como é que se fazem os testes
Definir para fazer apenas o que for pedido (não inventar)
Propósito claro e valor para o utilizador ou para o negócio.
O público alvo do sistema
Condições testáveis que definem quando a tarefa está concluída.
Definir os critérios de aceitação
Regras de Negócio e Restrições
Interações passo a passo e respostas do sistema.
Definir o que não deve ser construído para evitar que a IA invente funcionalidades
Requisitos a cumprir

Structure the big spec we created, into different files, following this division structure:

**\# Canonical docs**

Project knowledge

Architecture decisions, conventions, the long-term memory of your project.

**\# Work-tracks**

Big-picture initiatives

Epics. The strategic layer that organizes effort over weeks and months.

\# **Work-items**

Atomic tasks

One unit of work for an agent, with acceptance criteria.

\# **Work-specs**

Implementation detail

The precise instructions the agent executes. Reviewed before code is written.

\# Rules:

* Every topic lands in exactly one layer; if it fits two, split it. \- Anything true beyond this piece of work is a canonical doc. \- Keep each work-item small enough for one agent run. \- List what is missing before coding can start. Show me the proposed file tree and wait for my review.  
* Fewer specs than topics  
* Half the list is usually canonical knowledge — written once, read by every future task.  
* Acceptance criteria appear  
* If the agent can't write them for an item, the item isn't atomic yet. Split it.  
* You get a gap list  
* The questions it raises are the real output. Answer them before a single file is written.  
* Canonical docs come first  
* Write those before any work-spec — they stop the agent re-deciding the same thing on every task.

