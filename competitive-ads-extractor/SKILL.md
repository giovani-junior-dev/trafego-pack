---
name: competitive-ads-extractor
description: Analisa anuncios coletados de concorrentes e extrai o GAP de oferta/angulo que o mercado ignora. Use apos rodar /spy, ou quando o usuario pedir analise competitiva de anuncios, gap de mercado, "que angulo ninguem esta usando", oportunidade de posicionamento, matriz competitiva de ads, ou /competitive-ads-extractor. Entrega matriz de angulos + 3 gaps acionaveis com hipotese de campanha.
---

# /competitive-ads-extractor — Gap de oferta que o mercado ignora

Transforma dados brutos de anuncios (do /spy ou fornecidos pelo usuario) em OPORTUNIDADE: o angulo que ninguem esta rodando.

## Input
Relatorios do /spy (2+ concorrentes = melhor) OU lista de anuncios colada pelo usuario.
Se so tiver 1 concorrente, rode /spy em mais 2 antes — gap real precisa de visao de mercado.

## Workflow

### 1. Mapear angulos usados (matriz de cobertura)
Classifique CADA anuncio nos eixos:

**Angulo emocional:** medo de perder / ganancia-resultado / preguica-facilidade / status / pertencimento / raiva-inimigo comum / curiosidade
**Mecanica de promessa:** velocidade ("em X dias") / sem-esforco ("no automatico") / garantia-risco zero / prova social ("N clientes") / autoridade ("metodo do especialista") / novidade ("nova IA")
**Publico-alvo do anuncio:** iniciante / intermediario / avancado / dono de negocio / profissional da area
**Formato:** imagem estatica / video talking-head / video demo / carrossel / UGC-depoimento

### 2. Montar a matriz
```markdown
| Angulo x Mecanica | Velocidade | Sem-esforco | Garantia | Prova social | Autoridade | Novidade |
|---|---|---|---|---|---|---|
| Medo | ██ (2 ads) | — | — | █ | — | — |
| Ganancia | █████ (5) | ███ | — | ██ | ██ | █ |
| ...
```
Celulas vazias ou quase vazias = candidatas a GAP.

### 3. Validar cada gap (3 filtros)
1. **Demanda existe?** (a dor e real ou ninguem usa porque nao converte?)
2. **Voce consegue entregar?** (produto/prova sustentam o angulo?)
3. **Diferenciacao defensavel?** (concorrente copia em 1 semana ou voce tem vantagem?)

### 4. Entregar 3 gaps acionaveis
Para cada gap:
```markdown
## GAP #N: <nome do angulo>
- Por que esta vazio: <hipotese>
- Hipotese de campanha: publico X + angulo Y + mecanica Z
- Hook de teste: "<primeira frase pronta>"
- Risco: <o que pode dar errado>
- Como validar barato: R$XX/dia por 4 dias, metrica de corte: CTR > X% / CPL < RY
```

## Regras
- Gap sem filtro de validacao = achismo. SEMPRE aplicar os 3 filtros.
- Preferir gap com evidencia de demanda (comentarios reclamando, buscas, perguntas em grupo).
- Entregar hooks PRONTOS pra testar, nao teoria.
