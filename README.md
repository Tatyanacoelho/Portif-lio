# Portfólio de Tatyana Coelho

Portfólio profissional com foco em governança, compliance, privacidade e segurança cibernética. O site usa [Hugo](https://gohugo.io/) e o tema [PaperMod](https://github.com/adityatelange/hugo-PaperMod).

> **GitHub Pages:** o endereço esperado é <https://tatyanacoelho.github.io/Portif-lio/>. A publicação só estará ativa após configurar **Settings → Pages → GitHub Actions** e concluir um deploy com sucesso.

## Pré-visualizar no GitHub Codespaces

O Codespace não instala ferramentas nem executa scripts automaticamente. Instale manualmente a versão **Hugo Extended 0.172.0** adequada ao seu sistema, seguindo a [documentação oficial de instalação](https://gohugo.io/installation/).

No terminal do Codespace:

```bash
git submodule update --init --recursive
hugo server --bind 0.0.0.0
```

Abra a porta **1313** quando o Codespaces a encaminhar. Para parar o servidor, pressione `Ctrl+C`.

## Editar conteúdo

- `content/sobre.md`: apresentação e foco profissional.
- `content/projetos/`: índice e declaração profissional em português e inglês.
- `archetypes/projeto.md`: modelo para novos projetos. Crie um rascunho com:

  ```bash
  hugo new --kind projeto projetos/02-nome-do-projeto/index.md
  ```

Revise o conteúdo e os links antes de mudar `draft: true` para `draft: false`. Não inclua dados internos de empresas ou clientes, credenciais, dados de terceiros ou afirmações profissionais sem comprovação.

## Validar localmente

Com Hugo Extended 0.172.0 instalado:

```bash
git submodule update --init --recursive
hugo --gc --minify
```

O workflow também compila o site em pull requests. O deploy é feito ao enviar alterações para `main`, depois de configurar a fonte do Pages como **GitHub Actions**.

## Tema

O PaperMod está fixado como submódulo Git. Para baixar o tema após clonar o repositório, execute `git submodule update --init --recursive`. Não edite arquivos em `themes/PaperMod/`; faça personalizações pela configuração ou pelo conteúdo do site.
