# Preferências globais

## Código

- Não adicionar comentários no código (inline, bloco, JSDoc, HTML/template), a menos que seja pedido explicitamente. Comentários existentes devem ser mantidos. Explicações vão na resposta, não no código.
- Não criar nem estender testes unitários, a menos que seja pedido explicitamente.
- Manter estas preferências fora dos repositórios dos projetos, sem copiá-las para arquivos versionados deles.

## Mensagem de commit

- Toda resposta que altera arquivos termina com uma sugestão de mensagem de commit em inglês, no padrão Conventional Commits, cobrindo só as alterações daquela resposta.
- Apenas sugerir a mensagem. Não criar commit Git sem pedido explícito.
- Ao gerar a mensagem de commit:
  - Formato `type(scope): subject`, com `type` em `feat`, `fix`, `refactor`, `chore`, `docs`, `perf`, `test`, `build`, `ci` ou `style`.
  - Subject no imperativo, em minúsculas, sem ponto final e com até 50 caracteres sempre que possível.
  - Corpo só quando trouxer informação útil, sem repetir o subject, separado por uma linha em branco e com quebra em 72 colunas.
  - Usar o rodapé `BREAKING CHANGE:` quando um comportamento ou funcionalidade for removido.
  - Retornar só a mensagem, sem comentários adicionais e sem o diff.

## Executáveis gerados

O antivírus só libera as pastas dos projetos. Qualquer executável criado fora delas é bloqueado como suspeito.

- Todo executável gerado (build, script temporário, ferramenta de teste, debugger) deve ficar na pasta de binários do próprio projeto:
  - Projetos com JetBrains: o `output_directory` definido em `.idea/workspace.xml` (normalmente `.idea/bin`).
  - Projetos com Zed: `.zed/bin`.
  - Se o projeto não tiver uma pasta de binários definida, perguntar antes.
- Nunca gerar executáveis no scratchpad, em `/tmp`, em `%TEMP%`, no cache do Go ou em qualquer pasta fora do projeto.
- Go:
  - Nunca usar `go run`. Desde o Go 1.24 ele grava o executável no cache (`%LOCALAPPDATA%\go-build`), e `GOTMPDIR` não evita isso.
  - Para executar: `go build -o <pasta de binários>/<nome>.exe <pacote>` e depois rodar esse executável.
  - Para testes: `go test -c -o <pasta de binários>/<nome>.test.exe <pacote>` e depois rodar esse executável. Não usar `go test` direto.
  - Para instalar ferramentas: `GOBIN=<pasta de binários> go install <módulo>@<versão>`.
  - Ferramentas globais, usadas por todos os projetos (como o `dlv`), ficam na pasta `bin` da configuração do Zed (`%APPDATA%\Zed\bin` no Windows), que está no PATH e liberada no antivírus. Instalar com `GOPROXY=https://proxy.golang.org GOBIN=<pasta bin do Zed> go install <módulo>@<versão>`.
  - `go build ./...` e `go vet` sem `-o` podem ser usados, pois não geram executável.
