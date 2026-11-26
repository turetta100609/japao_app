# Japão — versão React Native

Versão mobile (React Native + Expo) do site **Japão | Cultura e Tradição** do Projeto Integrador
([repositório original](https://github.com/LuisGNespolo/Site-Japao-Projeto-Integrador)).

Roda em **Android, iOS e Web** com o mesmo código.

## Como rodar

```bash
npm install
npx expo start
```

- **Celular:** instale o app **Expo Go** e escaneie o QR code que aparece no terminal.
- **Android (emulador):** aperte `a` no terminal.
- **Web:** aperte `w` no terminal.

Requisitos: Node.js 20+.

## Painel de administração e API

O app tem um painel de admin (link **Administração** no rodapé) que usa a API em PHP do site
(pasta `api/`, ver o README dela). Com ele dá para:

- trocar as **imagens do site** (banners e fotos de todas as páginas);
- editar as **lendas** (texto, nome, resumo, ativar/desativar);
- cadastrar, editar e excluir **patrimônios** (com foto), **páginas**, **seções** e **cards**.

O login é o mesmo do painel do site. O que for salvo aparece no site e no app.

**Configurar o endereço da API**

- Copie `.env.example` para `.env` e ajuste `EXPO_PUBLIC_API_URL`, ou
- troque direto no app: tela de login do admin → **Endereço do servidor** → **Testar conexão**.

No celular use o IP do computador (ex.: `http://192.168.0.10/Site-Japao-Projeto-Integrador/api`), não `localhost`.

**Sem servidor o app continua funcionando:** as páginas usam o conteúdo local e, quando a API responde,
trocam pelas imagens e lendas do banco (a última resposta fica guardada no aparelho).

## Telas

| Site (PHP)                  | App (React Native)          |
| --------------------------- | --------------------------- |
| `index.php`                 | `src/app/index.tsx`         |
| `assets/pages/futebol.php`  | `src/app/futebol.tsx`       |
| `assets/pages/culinaria.php`| `src/app/culinaria.tsx`     |
| `assets/pages/surf.php`     | `src/app/surf.tsx`          |
| `assets/pages/patrimonios.php` | `src/app/patrimonios.tsx` |
| `assets/pages/lendas.php`   | `src/app/lendas.tsx`        |
| `templates/header.php`      | `src/components/AppHeader.tsx` (menu com kanji) |
| `templates/footer.php`      | `src/components/Rodape.tsx` |
| `templates/dados.php`       | `src/data/dados.ts`         |

Interações do site que foram portadas:

- **Culinária:** noren balançando, vapor do ramen, cinco cores (washoku) e o laboratório de dashi com medidor de umami.
- **Surf:** letras "SURFA." cheias de água animada, simulador de swell com sliders, bússola dos picos e diagrama do line-up.
- **Patrimônios:** roteiro com notas de viagem (modal) e carimbos que aparecem ao fechar cada nota.
- **Lendas:** velas que tremulam e se apagam depois de ler cada lenda (modal em forma de pergaminho).
- Botões de âncora ("Explorar o Japão", "Voltar ao topo"...) rolam até a seção certa.

O progresso de carimbos e velas fica salvo no aparelho (AsyncStorage).

## Estrutura

```
src/
  app/          telas (Expo Router: cada arquivo é uma rota)
  components/   header, rodapé, página, botões, fundos
  data/         dados.ts (conteúdo) e imagens.ts (imagens locais)
  hooks/        useConjuntoSalvo (progresso salvo)
  api/          cliente da API, sessão do admin, conteúdo vindo do banco
  admin/        cadastros do painel (entidades.ts) e componentes visuais
  app/admin/    telas do painel: login, painel, imagens, [entidade] lista e edição
  theme.ts      cores e fontes
assets/img/     imagens do site, redimensionadas e comprimidas (≈6 MB, antes ≈80 MB)
```

## Diferenças em relação ao site

- **Patrimônios:** assim como no site, a página usa os textos de `dados.php`; o banco troca só as fotos (chaves `patrimonio_<id>` em Imagens do site).
- **Fontes:** Playfair Display, Poppins, Anton (Surf) e Barlow / Barlow Condensed / DotGothic16 (Futebol). Fraunces, Shippori Mincho e Cormorant foram substituídas por Playfair.
- A foto do Unsplash da seção Samurai Blue virou uma imagem local, para o app funcionar offline.

## Scripts úteis

```bash
npx tsc --noEmit   # checagem de tipos
npx expo lint      # lint
npx expo export --platform web   # gera a versão web em dist/
```
