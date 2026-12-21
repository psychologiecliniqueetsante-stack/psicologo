# Website profissional — Psicologia Clínica

Website estático, autónomo e preparado para publicação através do **GitHub Pages**. Não necessita de bibliotecas, instalação, servidor próprio ou processo de compilação.

## Personalização obrigatória

Abra `index.html` e procure o bloco `const SITE = {` no início do JavaScript, perto do fim do ficheiro. Edite os valores:

- `name`: nome profissional a apresentar;
- `oppNumber`: número da cédula profissional OPP;
- `photo`: caminho da fotografia;
- `address` e `city`: localização do gabinete;
- `email` e `phone`: contactos;
- `formUrl`: endereço do formulário externo (opcional);
- `privacyUrl`: endereço da política de privacidade (opcional);
- `entity`, `ers` e `license`: dados da entidade/estabelecimento, quando aplicáveis.

### Fotografia profissional

1. Crie uma pasta `assets` na raiz do repositório.
2. Coloque aí a fotografia, preferencialmente em JPG ou WebP, com o nome `profissional.jpg`.
3. Mantenha `photo: "assets/profissional.jpg"` ou altere o caminho no bloco `SITE`.

A fotografia é carregada diretamente do repositório e fica visível a todos os visitantes. Se o ficheiro não existir, o website apresenta um símbolo gráfico de substituição.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (por exemplo, `website-psicologia`).
2. Carregue `index.html`, `README.md` e a pasta `assets` com a fotografia.
3. No repositório, abra **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Escolha a branch `main` e a pasta `/ (root)` e grave.
6. Aguarde a publicação; o GitHub apresentará o endereço público do website na mesma página.

## Notas antes da publicação

- Substitua todos os campos entre parênteses retos no bloco `SITE` e no conteúdo institucional.
- Configure o formulário e a política de privacidade, se aplicáveis. O formulário não está ligado a um serviço de submissão nesta versão.
- Confirme os dados da entidade e do estabelecimento, incluindo referências ERS/licenciamento apenas quando aplicáveis.
- Reveja os contactos e a informação legal/deontológica antes de tornar o website público.
- O número OPP é apresentado como dado de identificação profissional; confirme que corresponde à cédula efetiva.

## Estrutura mínima

```text
/
├── index.html
├── README.md
└── assets/
    └── profissional.jpg
```
