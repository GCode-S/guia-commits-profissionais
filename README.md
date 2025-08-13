# 📜 Guia de Commits Profissionais

Este projeto segue o padrão **Conventional Commits** para manter um histórico limpo, legível e fácil de entender por qualquer desenvolvedor.

## 📌 Formato do Commit

```
<tipo>(escopo): descrição curta no imperativo

[linha em branco]
Descrição detalhada opcional com contexto, motivo e impacto da mudança.
```

### 🔹 Tipos de Commit
| Tipo       | Uso                                                                 |
|------------|----------------------------------------------------------------------|
| **feat**   | Nova funcionalidade.                                                |
| **fix**    | Correção de bug.                                                    |
| **docs**   | Alterações na documentação.                                         |
| **style**  | Ajustes de formatação (espaços, vírgulas, etc.) sem alterar código. |
| **refactor**| Refatoração sem mudar comportamento.                               |
| **perf**   | Melhoria de performance.                                            |
| **test**   | Adição ou ajuste de testes.                                         |
| **chore**  | Tarefas de manutenção, configs e scripts.                           |

---

## ✅ Boas Práticas
1. **Título curto** → máximo 72 caracteres.  
2. **Sempre no imperativo**: "add" e não "added" ou "adding".  
3. **Contexto no corpo**: explique o porquê e o impacto.  
4. **Um commit = uma mudança**: não misture assuntos.  
5. **Evite mensagens vagas** como "update code" ou "fix bug".

---

## 📂 Exemplos de Commits

### Nova funcionalidade
```
feat(tasks): add pagination to task list

Implements server-side pagination for the task list to improve
performance when loading more than 100 tasks.
```

### Correção de bug
```
fix(ui): prevent form from submitting twice

The submit button is now disabled after the first click to avoid
duplicate form submissions.
```

### Refatoração
```
refactor(auth): extract token validation to middleware

Moved token validation logic from controllers to a dedicated
middleware for better reusability and separation of concerns.
```

---

## ⚙️ Ferramentas Recomendadas
- **[Commitizen](https://github.com/commitizen/cz-cli)** → Ajuda a escrever commits no padrão com prompts interativos.
- **[Commitlint](https://commitlint.js.org/)** + **[Husky](https://typicode.github.io/husky)** → Valida commits automaticamente.

---

💡 **Dica:** Commits bem feitos são como um bom histórico médico do projeto — facilitam manutenção, revisão de código e mostram profissionalismo.
