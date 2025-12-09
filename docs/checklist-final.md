## TKIC World - Checklist Final de Entrega

- [ ] Autenticacao (NextAuth JWT + Prisma Adapter, registro, middleware de sessao)
- [ ] CMS (paginas, secoes, estilos, pessoas)
- [ ] Hierarquia (continente, pais, estado)
- [ ] Filiacao (planos, assinatura Stripe, dashboard membro)
- [ ] Loja TKIC (produtos, checkout Stripe)
- [ ] Marketplace patrocinadores (planos, produtos sugeridos)
- [ ] Split (configuracao de repasse em basis points)
- [ ] Verificacao publica (membro, instrutor)
- [ ] Multilingue (pt-BR, en, es)
- [ ] UX/UI responsivo (home refinada, tema preto + dourado)
- [ ] Seguranca/LGPD (AuditLog, paginas de termos/privacidade)
- [ ] Testes e lint (executar `npm run lint` e fluxos manuais basicos)

### Roteiro rapido de testes manuais
1) Auth: registrar usuario (`POST /api/auth/register`) e obter sessao via NextAuth Credentials.
2) CMS: criar pagina em `/api/cms/pages` e listar.
3) Hierarquia: criar continente/pais/estado e listar.
4) Planos: criar plano (Admin) em `/api/membership/plans`; assinar com `/api/membership/subscribe` (Stripe).
5) Loja: criar produto TKIC e rodar `/api/store/checkout`.
6) Patrocinio: criar plano de sponsor, sugerir produto em `/api/sponsors/products`; ativar aprovando (campo `active`).
7) Split: ajustar repasse em `/api/payments/split` e conferir `AuditLog`.
8) Verificacao: consultar `/api/verify/membership?code=...` e `/api/verify/instructor?name=...`.
9) i18n: acessar `/pt-BR`, `/en`, `/es` e conferir textos.
10) Termos/Privacidade: acessar `/pt-BR/terms` e `/pt-BR/privacy`.
