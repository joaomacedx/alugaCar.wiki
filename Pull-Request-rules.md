# **Types of Pull Request**

  - _Pull requests só serão aprovados mediante o desenvolvimento de casos de teste relacionados ao recurso. Recomendo o uso da metodologia Test Driven Development para garantir coesão e qualidade no ciclo de desenvolvimento._

1. 🐞 fix
Corrige um problema no sistema.

2. ✨ feat
Adiciona uma nova funcionalidade no sistema.

3. ⚡ perf
Mudança visando otimizar a performance do sistema.

4. 🚀release
Mudança para a branch main e ambiente de produção.

5. 🚢release_candidate
Mudança para a branch homolog e ambiente de homolog

6. 🧪 non_prod_release
Mudança para branch homolog e main (deve sempre ser feito para ambos) em algo que não mude código em produção, ex: Documentação, testes ou código de ensaios quando estes não serão futuramente encoporados em release_candidate ou release. NUNCA PODE CONTER ARQUIVOS QUE MODIFIQUEM O SISTEMA OU FIQUEM NA MESMA PÁGINA.

🔖 Outros tipos suportados
4. 📦 build
Mudanças que afetam o processo de build do sistema, como adição de bibliotecas e dependências, mudanças de versão, etc.
Exemplo: adicionar/remover/atualizar npm; mudanças no NUGET;

5. 💚 chore
Mudanças de qualidade de vida de código. Não afetam o sistema em si, mas a qualidade de desenvolvimento. Isso pode ocorrer via a adição de linter, prettier, ferramentas de automação, etc.
Exemplo: Mudança nas regras de lint; adicionar prettier; adicionar mais extensões de arquivos ao .gitignore; adicionar swagger; adicionar storybook; etc

6. ♾️ ci
Mudanças relacionada ao fluxo de Continuos Integration (CI).
Exemplo: Circle, Travis, BrowserStack, etc.

7. 📚 docs
Adiciona documentação à base de código.
Exemplo: Documentação de uma função; documentação do inner source; mudanças no README do projeto;

8. ♻ refactor
Manutenção na base de código que não gera mudança de comportamento do sistema.
Exemplo: Reescrita de uma parte do código para melhorar a leitura; aplicar um code review;

9.   ↩ revert
Reverte uma mudança no sistema.
Exemplo: Cherry-pick revertendo o sistema para uma versão anterior

10. 🎨 style
Mudanças de ESTILO DE CÓDIGO que não geram nenhuma mudança no sistema (como adicionar ou apagar espaços e linhas em branco, quebras de linha). São aplicados em geral por regras de LINTER ou Prettier de código automaticamente, ou mudança no padrão de nomenclatura do time, etc.
Exemplo: Mudar o style-guide; mudar de convenção lint e aplicar no código; arrumar indentações; remover espaços em brancos; remover comentários;

11. 🎯 test
Criação ou mudança de códigos de teste.
Exemplo: Criação de testes unitários, de integração;

12. 🚧 WIP
Código em progresso. deve ser evitado quando possível.

13. 🌐 Intl
Mudanças de internacionalização e localização, como adição de suporte para uma nova linguagem, ou mudanças nos dicionários já existentes.
Exemplo: Mudança nos registros de localização de uma lingua; criação de um novo dicionário de tradução; exclusão de registros não mais utilizados;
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