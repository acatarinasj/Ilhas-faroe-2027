# Dinamarca e Ilhas Faroé · Junho 2027

App do roteiro de 12 dias (5 a 16 de junho de 2027): Copenhaga, Billund (LEGOLAND e LEGO House) e Ilhas Faroé, com base em Tórshavn.

- **Roteiro:** um mapa por dia com as paragens numeradas, tempo de carro e a pé, e o horário hora a hora.
- **Reservas:** o que marcar e com que antecedência, com caixas para ir marcando (guardadas no próprio telemóvel).

## Instalar no telemóvel

Abrir o endereço do GitHub Pages e:

- **iPhone (Safari):** Partilhar → Adicionar ao ecrã principal.
- **Android (Chrome):** menu ⋮ → Instalar app.

Depois da primeira abertura com rede, a app funciona sem ligação.

## Ficheiros

- `index.html` — a app inteira (dados, mapas e código).
- `manifest.webmanifest`, `icons/` — nome e ícone para instalar.
- `sw.js` — guarda a app para uso offline. Ao alterar `index.html`, subir a versão em `CACHE` para os telemóveis receberem a atualização.
- `.github/workflows/pages.yml` — publica no GitHub Pages a cada push para `main` (em **Settings → Pages → Source**, escolher **GitHub Actions**).

## Dados dos mapas

Costa e estradas das Faroé: Umhvørvisstovan (us.fo). Restante costa: © colaboradores do OpenStreetMap (ODbL). Na Dinamarca os percursos são linhas aproximadas entre paragens.
