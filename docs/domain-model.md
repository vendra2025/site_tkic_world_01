## TKIC World - Modelo de Dominio (rascunho inicial)

Pensado para suportar governanca multinivel (mundial -> continente -> pais -> estado), CMS institucional, filiacao/assinaturas, loja/marketplace e split futuro via Stripe Connect.

### Visao resumida das entidades
- Usuario: credenciais, perfil e papel (`member`, `instructor`, `admin_*`, `sponsor`); integracoes NextAuth e Stripe.
- Hierarquia: `Continent` -> `Country` -> `State`; `AdminScope` associa admins ao nivel correspondente.
- Filiacao: `MembershipPlan` (faixas/dan, preco, intervalo) e `Membership` (status, ligacao ao Stripe).
- Patrocinio: `SponsorProfile` + `SponsorPlan` (niveis por abrangencia, valores).
- CMS: `Page` + `PageSection`, `KarateStyle`, `Person` (liderancas por nivel).
- Comercio: `Product` (servico/produto, TKIC ou patrocinador), `Order` + `OrderItem`.
- Pagamentos/logs: `Payment` (referencia a Stripe), pronto para split na Etapa 12.

### Diagrama ER (mermaid)
```mermaid
erDiagram
  User ||--o{ Account : has
  User ||--o{ Session : has
  User ||--o{ AdminScope : scopes
  User ||--o{ Membership : holds
  User ||--o{ SponsorProfile : may_have
  User ||--o{ Order : places

  Continent ||--o{ Country : contains
  Country ||--o{ State : contains
  Continent ||--o{ AdminScope : scopes
  Country ||--o{ AdminScope : scopes
  State ||--o{ AdminScope : scopes

  MembershipPlan ||--o{ Membership : subscribes
  SponsorPlan ||--o{ SponsorProfile : chooses
  SponsorProfile ||--o{ Product : owns

  Page ||--o{ PageSection : composed_of
  KarateStyle ||--o{ Person : associated

  Order ||--o{ OrderItem : includes
  Product ||--o{ OrderItem : referenced
  Order ||--o{ Payment : captured_by
```

### Notas de modelagem
- `AdminScope` permite um usuario admin ser global ou limitado a continente/pais/estado.
- Stripe: IDs externos armazenados em `Membership` (subscription/customer), `Payment` (payment_intent/charge) e `Product` (price_id). Split sera configurado na Etapa 12.
- CMS simples com `Page` + `PageSection` cobre hero, texto/imagem, cards, CTA, timeline; conteudo institucional usara essas entidades.
- Produtos tem `ownerType` (`TKIC` ou `SPONSOR`); quando patrocinador, amarrado a `SponsorProfile`.
