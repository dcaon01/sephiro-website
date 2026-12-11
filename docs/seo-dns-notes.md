# Sito Sephiro — note su DNS e indicizzazione

_Verificato il 2026-07-25._

## Come è gestito il dominio

`sephiro.app` è registrato e ospitato su **Aruba** (`dns.technorail.com`, `dns2.technorail.com`,
`dns3.arubadns.net`, `dns4.arubadns.cz`). **Route 53 non è usato**: l'account AWS `397845934380`
ha zero hosted zone.

Catena completa del sito:

```
sephiro.app          A      62.149.189.55        (Aruba, 301 → www)
www.sephiro.app      CNAME  d1tf6cuhjpl0.cloudfront.net
                            └─ CloudFront E39HZALLLXHK00
                               └─ OAC E1AZVIJGDTKFNV
                                  └─ S3 sephiro-website (privato)
```

Certificato: ACM in **us-east-1** (obbligatorio per CloudFront), copre `www.sephiro.app` +
`sephiro.app` come SAN, `ValidationMethod: DNS` con i record di validazione su Aruba, stato
`SUCCESS`.

Deploy: manuale, `npm run deploy` → `scripts/deploy-s3.sh` (sync `dist/client` con `assets/**`
immutable 1 anno e il resto `no-cache`, poi invalidation). Le config di S3/CloudFront stanno come
JSON in `infra/`, applicate via AWS CLI. **Non c'è IaC** per questo sito: è una scelta, la
piattaforma (`sephiro-infra`) è gestita con OpenTofu ma il sito marketing no.

## Perché il sito non compare nelle ricerche

**Non è colpa di Aruba.** Il provider DNS è irrilevante per l'indicizzazione: Google risolve il nome
e scarica le pagine, non gli interessa dove stanno i record. Spostare la zona su Route 53 non darebbe
alcun beneficio SEO.

La SEO tecnica è già corretta — verificato:

| Controllo | Valore | Esito |
|---|---|---|
| `robots.txt` | `User-agent: *` / `Allow: /` + `Sitemap:` dichiarata | ✅ |
| `<link rel="canonical">` | `https://www.sephiro.app/` | ✅ |
| `<title>` | `Sephiro \| Software Design Tool` | ✅ |
| `<meta name="description">` | presente | ✅ |
| `<meta name="robots">` noindex | assente | ✅ |
| Header `X-Robots-Tag` | assente | ✅ |
| Apex → www | `301` via `aruba-proxy` | ✅ |
| `sitemap.xml` | valida, con `hreflang` en/it/x-default | ✅ |
| Verifica Search Console | `google12d65c159d8c94fd.html` nel bucket | ✅ |

**La causa reale è l'età del sito.** La distribuzione CloudFront risulta creata/modificata il
**2026-07-12**, quindi il sito è online da meno di due settimane. Per un dominio nuovo, senza
backlink e con 3-4 pagine, non essere ancora indicizzato è normale: l'indicizzazione richiede giorni
o settimane, il posizionamento mesi.

## Cosa fare (in ordine)

1. **Search Console → Controllo URL** su `https://www.sephiro.app/` e `https://www.sephiro.app/it`,
   poi **Richiedi indicizzazione**.
2. **Search Console → Sitemap**: inviare `https://www.sephiro.app/sitemap.xml`.
3. **Search Console → Pagine**: leggere il motivo di esclusione.
   - `Rilevata, attualmente non indicizzata` → solo tempo, non fare nulla.
   - `Esclusa da tag noindex` → regressione nel build, indagare.
   - `Pagina alternativa con tag canonical appropriato` → conflitto di canonical/hreflang.
4. Backlink e contenuti: è il fattore che conta davvero, non la configurazione.

## Comandi di verifica

```bash
# Delegazione e record
dig +short NS sephiro.app
dig +short www.sephiro.app

# SEO tecnica
curl -s https://www.sephiro.app/robots.txt
curl -sI https://www.sephiro.app/ | grep -i x-robots
curl -s https://www.sephiro.app/ | grep -iE 'canonical|name="robots"'
curl -sI http://sephiro.app/ | grep -iE '^HTTP|location'

# Certificato
aws acm list-certificates --profile damiano-devfront --region us-east-1
```

## Se un giorno si valuta Route 53

Costo: **0,50 $/mese per hosted zone** + 0,40 $ per milione di query (~6 €/anno). Il costo non è il
problema. Il motivo per non spostarla è che la zona `sephiro.app` contiene **MX, SPF e DMARC della
posta aziendale**: un errore nel cutover dei nameserver blocca le email, con propagazione fino a 48h.
Il guadagno sarebbe solo poter usare record ALIAS all'apex e gestire il DNS come codice.

Alternativa a rischio molto più basso, se un domani servisse: delegare da Aruba **solo un
sottodominio** (es. `platform.sephiro.app`) a una hosted zone dedicata, lasciando il dominio
principale e la posta dove sono. Reversibile rimuovendo il record NS.
