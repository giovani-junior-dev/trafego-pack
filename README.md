# 🎯 Tráfego Pack — 5 skills de Claude para Gestores de Tráfego

**5 skills que transformam o Claude no seu assistente de tráfego pago.** Gratuito, open-source, direto ao ponto.

Criado por [@devjuniors7](https://instagram.com/devjuniors7) — me segue lá que toda semana sai conteúdo de Claude + tráfego.

## As 5 skills

| Skill | O que faz |
|---|---|
| 🔍 **/spy** | Vê cada anúncio ativo dos seus concorrentes em tempo real (Meta Ad Library, grátis) |
| 📊 **/competitive-ads-extractor** | Descobre o gap de oferta que o mercado inteiro ignora |
| ✍️ **/bulk-creative** | 20 variações de copy de anúncio em ~10 minutos (matriz 5 ângulos × 4 frameworks) |
| 🩺 **/ads-meta** | Auditoria de **186 pontos** da sua conta Meta Ads (checklist completo incluso) |
| 🎯 **/ads-score** | Prevê a performance ANTES de gastar 1 real (rubrica 0-100) |

## Instalação (Claude Code)

```bash
git clone https://github.com/giovani-junior-dev/trafego-pack.git
```

Copie as pastas das skills para o diretório de skills do Claude:

**Windows:**
```powershell
Copy-Item -Recurse trafego-pack\spy,trafego-pack\competitive-ads-extractor,trafego-pack\bulk-creative,trafego-pack\ads-meta,trafego-pack\ads-score $env:USERPROFILE\.claude\skills\
```

**Mac/Linux:**
```bash
cp -r trafego-pack/{spy,competitive-ads-extractor,bulk-creative,ads-meta,ads-score} ~/.claude/skills/
```

Reinicie o Claude Code (ou rode `/reload-plugins`). Pronto.

## Como usar

Fala natural com o Claude:

- *"Roda um /spy no concorrente X"*
- *"Analisa esses anúncios e me dá o gap"* → /competitive-ads-extractor
- *"Preciso de 20 copies pra esse produto"* → /bulk-creative
- *"Audita minha conta Meta"* → /ads-meta (checklist de 186 pontos)
- *"Avalia essa campanha antes de eu subir"* → /ads-score

## Requisitos

- [Claude Code](https://claude.com/claude-code) (ou qualquer agente que leia SKILL.md)
- Zero API paga: /spy usa a Biblioteca de Anúncios pública da Meta

## Aviso

Skills = instruções de método. Elas não acessam sua conta de anúncios sozinhas — você fornece os dados (prints, exports) e o Claude aplica o método. Nenhum dado seu sai da sua máquina.

## Licença

MIT — usa, modifica, compartilha. Se te ajudou, ⭐ o repo e me marca no post.

---
📲 **[@devjuniors7](https://instagram.com/devjuniors7)** — Claude + IA aplicada a tráfego e negócios, toda semana.
