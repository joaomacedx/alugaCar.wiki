# **Types of Pull Request**

  - _Pull requests só serão aprovados mediante o desenvolvimento de casos de teste relacionados ao recurso. Recomendo o uso da metodologia Test Driven Development para garantir coesão e qualidade no ciclo de desenvolvimento._

## **1. 🐞 fix**

Corrige um problema do sistema.

## **2. ✨ feat**

Adiciona uma nova funcionalidade ao sistema.

## **3. ⚡ perf**

Mudança para otimizar a performance do sistema.

---

## **🔖 Other Supported Types**

### **4. 📦 build**

Mudanças que afetam o processo de construção do sistema, como adicionar bibliotecas e dependências, mudanças de versão, etc.

Exemplo: adicionar/remover/atualizar npm; mudanças em NUGET;

### **5. 💚 chore**

Mudanças para melhorar a qualidade de vida do código. Não afeta o sistema em si, mas a qualidade do desenvolvimento. Isso pode ocorrer por meio da adição de linter, prettier, ferramentas de automação, etc.

Exemplo: Mudança nas regras de lint; adicionar prettier; adicionar mais extensões de arquivo ao .gitignore; adicionar swagger; adicionar storybook; etc.

### **6. ♾️ ci**
Segue a tradução:
Tipos de Pull Request

    Pull requests só serão aprovados mediante o desenvolvimento de casos de teste relacionados ao recurso. Recomendo o uso da metodologia Test Driven Development para garantir coesão e qualidade no ciclo de desenvolvimento.

1. 🐞 correção

Corrige um problema do sistema.
2. ✨ recurso

Adiciona uma nova funcionalidade ao sistema.
3. ⚡ performance

Mudança para otimizar a performance do sistema.
🔖 Outros Tipos Suportados
4. 📦 construção

Mudanças que afetam o processo de construção do sistema, como adicionar bibliotecas e dependências, mudanças de versão, etc.

Exemplo: adicionar/remover/atualizar npm; mudanças em NUGET;
5. 💚 tarefa

Mudanças para melhorar a qualidade de vida do código. Não afeta o sistema em si, mas a qualidade do desenvolvimento. Isso pode ocorrer por meio da adição de linter, prettier, ferramentas de automação, etc.

Exemplo: Mudança nas regras de lint; adicionar prettier; adicionar mais extensões de arquivo ao .gitignore; adicionar swagger; adicionar storybook; etc.
6. ♾️ ci

Mudanças relacionadas ao fluxo de Integração Contínua (CI).

Exemplo: Circle, Travis, BrowserStack, etc.

### **7. 📚 docs**

Adiciona documentação à base de código.

Exemplo: Documentação de uma função; documentação interna; mudanças no README do projeto;

### **8. ♻ refactor**

Manutenção da base de código que não altera o comportamento do sistema.

Exemplo: Reescrever parte do código para melhorar a legibilidade; aplicar uma revisão de código;

### **9. ↩ revert**

Reverte uma mudança no sistema.

Exemplo: Cherry-pick revertendo o sistema para uma versão anterior.

### **10. 🎨style**
Mudanças de ESTILO DE CÓDIGO que não geram nenhuma alteração no sistema (como adicionar ou deletar espaços e linhas em branco, quebras de linha). São aplicadas geralmente por regras de LINTER ou Prettier de forma automática, ou mudança no padrão de nomenclatura da equipe, etc.

Exemplo: Mudar o guia de estilo; mudar convenção de lint e aplicar no código; corrigir indentações; remover espaços em branco; remover comentários;

### **11. 🎯 test**

Mudança nos códigos de teste.

Exemplo: Criação de testes unitários e de integração;

### **12. 🚧 WIP**

Código em andamento. Deve ser evitado quando possível.

### **13. 🌐 Intl**

Mudanças de internacionalização e localização, como adicionar suporte para um novo idioma, ou mudanças em dicionários existentes.

Exemplo: Mudança nos registros de localização de um idioma; criação de um novo dicionário de tradução; exclusão de registros não mais utilizados;
- -

## **❗ BREAKING CHANGE**

Mudanças que quebram são mudanças relacionadas à versionamento. Diferentemente dos tipos, uma MUDANÇA QUEBRA é um modificador adicionado ao tipo do pull request. Deve ser usado sempre que uma mudança gera incompatibilidade com uma versão anterior, independentemente de sua origem.

Como modificador, pode aparecer tanto no cabeçalho quanto no rodapé. Deve aparecer em ambos como:

    Emoji ❗ antes do emoji padrão do tipo;
    ponto de exclamação após o par tipo/escopo;
    Rodapé explicando a incompatibilidade, seguindo o padrão: ❗ MUDANÇAS QUEBRANTES: <descrição>

```
❗✨feat(api/user)!: Changes User GET endpoint return contract

- Adds the fields: "email", "user_type"
- Removes the field: "is_read_only"
- Renames the "creation_timestamp" field to "creation_date" for standardization

❗ BREAKING CHANGES: change in the contract can lead to breaking logic based on it.