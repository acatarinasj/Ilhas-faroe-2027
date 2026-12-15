# Dinamarca e Ilhas Faroé · Junho 2027

App do roteiro de 12 dias (5 a 16 de junho de 2027): Copenhaga, Billund (LEGOLAND e LEGO House) e Ilhas Faroé, com base em Tórshavn.

- **Roteiro:** um mapa por dia com as paragens numeradas, tempo de carro e a pé, e o horário hora a hora.
- **Editar:** em cada dia, o botão "Editar" permite mudar durações e horas marcadas, reordenar, mover atividades para outro dia ou retirá-las. As horas, os tempos de carro e a pé e os mapas são recalculados automaticamente.
- **Reservas:** o que marcar e com que antecedência, com caixas para ir marcando.
- **Despesas:** registar gastos em EUR ou DKK, por dia e categoria, com total em euros (1 € = 7,46 DKK).

Os dados ficam no Supabase (projeto "buy-now-cry-later", tabelas `faroe_activities`, `faroe_days`, `faroe_bookings` e `faroe_expenses`), protegidos por login e por regras que só deixam cada conta ver as suas linhas. No primeiro login a app carrega o plano de `data/seed.json`; "Opções → Repor plano original" volta a ele.

## Instalar no telemóvel

Abrir o endereço do GitHub Pages e:

- **iPhone (Safari):** Partilhar → Adicionar ao ecrã principal.
- **Android (Chrome):** menu ⋮ → Instalar app.

Depois da primeira abertura com rede e login, a app funciona sem ligação; as alterações feitas sem rede são enviadas para o Supabase quando a rede voltar.

## Ficheiros

- `index.html` — a app (interface, cálculo de horários e rotas, sincronização com o Supabase).
- `data/seed.json` — o plano original, atividade a atividade.
- `data/graph.json` — rede de estradas das Faroé para calcular rotas no telemóvel, sem rede.
- `data/geo.json` — contornos de costa para os mapas.
- `lib/supabase.js` — biblioteca do Supabase (supabase-js 2.119.2).
- `manifest.webmanifest`, `icons/` — nome e ícone para instalar.
- `sw.js` — guarda a app para uso offline. Ao alterar `index.html` ou `data/`, subir a versão em `CACHE` para os telemóveis receberem a atualização.
- `.github/workflows/pages.yml` — publica no GitHub Pages a cada push para `main` (em **Settings → Pages → Source**, escolher **GitHub Actions**).

## Dados dos mapas

Costa e estradas das Faroé: Umhvørvisstovan (us.fo). Restante costa: © colaboradores do OpenStreetMap (ODbL). Na Dinamarca os percursos são linhas aproximadas entre paragens.
