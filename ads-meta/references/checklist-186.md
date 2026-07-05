# Checklist 186 pontos — Auditoria Meta Ads

Marcar cada item: OK / FALHA / N-A (nao aplicavel). 12 secoes.

## S1 — Conta & Estrutura (15)
1. Business Manager proprio (nao de agencia/terceiro)
2. Dominio verificado no BM
3. 2FA ativo em todos admins
4. Metodo de pagamento principal + backup cadastrados
5. Limite de gasto da conta configurado conscientemente (nao travando escala)
6. Acessos revisados (sem ex-funcionario/ex-agencia com admin)
7. Contas de anuncio nomeadas com padrao claro
8. Estrutura de campanha segue funil (TOFU/MOFU/BOFU separados)
9. Nomenclatura padronizada de campanha/conjunto/anuncio (data-objetivo-publico-criativo)
10. Sem campanhas duplicadas competindo pelo mesmo publico (sobreposicao de leilao)
11. Maximo 3-5 conjuntos por campanha (fragmentacao mata aprendizado)
12. Campanhas antigas pausadas arquivadas (conta limpa)
13. Fuso horario e moeda da conta corretos
14. Regras automatizadas revisadas (nenhuma regra esquecida pausando coisa boa)
15. Pixel/conjunto de dados compartilhado corretamente entre BM e conta

## S2 — Pixel, CAPI & Rastreamento (18)
16. Pixel instalado em TODAS as paginas do site
17. Pixel dispara PageView em 100% das rotas (testar com Pixel Helper)
18. API de Conversoes (CAPI) ativa
19. Deduplicacao pixel+CAPI configurada (event_id igual nos dois)
20. EMQ (qualidade de correspondencia de evento) >= 6 nos eventos-chave
21. Evento de conversao principal definido e priorizado
22. Eventos padrao usados (Lead, Purchase, etc.) e nao so eventos custom
23. Valor de conversao sendo enviado (purchase value) quando ha venda
24. Advanced matching ativo (email/telefone hasheados)
25. UTMs padronizadas em TODOS os anuncios ativos
26. Parametros dinamicos usados ({{campaign.name}} etc.)
27. Conversoes batendo com o CRM/planilha (divergencia < 20%)
28. Janela de atribuicao consciente (7d clique / 1d view — e todos sabem qual e)
29. Teste de evento feito apos ultima mudanca no site
30. Dominio do site sem bloqueio de rastreamento (consent mode ok p/ LGPD)
31. Eventos de funil intermediarios rastreados (ViewContent, AddToCart, InitiateCheckout)
32. Sem eventos duplicados disparando 2x (inflando conversao)
33. Conversoes offline importadas (se venda fecha fora do site — WhatsApp/telefone)

## S3 — Publicos & Segmentacao (20)
34. Publico amplo (advantage+ ou aberto) sendo testado (nao so interesse)
35. Publicos salvos nomeados e organizados
36. Lookalike de COMPRADORES existe (nao so de leads)
37. Lookalike com fonte >= 100 pessoas (idealmente 1000+)
38. Custom audience de site (180d) criada e atualizando
39. Custom audience de engajamento IG/FB criada
40. Lista de clientes subida e atualizada (ultimos 90d)
41. Exclusao de compradores nas campanhas de aquisicao
42. Exclusao de leads recentes nas campanhas de captacao
43. Sem sobreposicao > 30% entre conjuntos ativos (ferramenta de sobreposicao)
44. Retargeting segmentado por temperatura (7d / 30d / 180d separados)
45. Publico de retargeting com tamanho suficiente (> 1000; senao consolidar)
46. Localizacao correta (sem gastar em cidade/pais errado)
47. "Pessoas que moram neste local" vs "recentemente no local" — escolhido de proposito
48. Idade/genero baseados em DADO de comprador, nao em achismo
49. Idioma configurado quando publico multilingue
50. Advantage detailed targeting avaliado (ligado/desligado por decisao, nao default)
51. Publicos de interesse revisados no ultimo trimestre (interesse morre)
52. Estrategia clara de funil: publico frio nao ve anuncio de fundo de funil
53. Tamanho de publico compativel com verba (publico de 200k com R$500/dia = saturacao)

## S4 — Criativos (25)
54. Minimo 3-5 criativos ativos por conjunto
55. Mix de formatos: estatico + video + carrossel em teste
56. Criativo vertical 9:16 para posicionamento stories/reels
57. Criativo 4:5 ou 1:1 para feed (nao esticado/cortado)
58. Video com hook nos primeiros 3 segundos
59. Video funciona SEM som (legenda/texto na tela)
60. Primeiros 3s do video mostram a promessa (nao logo/vinheta)
61. Fadiga monitorada: frequencia < 3 em aquisicao (ou CTR caindo 2+ semanas)
62. Criativo vencedor identificado (dado, nao opiniao)
63. Iteracoes do vencedor sendo testadas (variar hook, manter resto)
64. UGC/depoimento em teste (formato que mais escala em 2025-26)
65. Criativo nativo (nao cara de anuncio) em teste
66. Imagem com menos de 20% de texto sobreposto (performance)
67. Contraste forte / legivel no celular (testar em tela pequena)
68. CTA visual presente (botao/seta/texto)
69. Prova social no criativo (numero, print, estrela) quando disponivel
70. Sem criativo reprovado/limitado rodando ha semanas sem revisao
71. Advantage+ creative avaliado (melhorias automaticas: decisao consciente)
72. Placements customizados quando criativo nao serve pra todos
73. Catalogo (se e-commerce) com imagens/precos corretos
74. Videos < 60s em aquisicao (retencao)
75. Miniatura de video escolhida (nao frame aleatorio)
76. Biblioteca de criativos organizada (nomes, versoes, vencedores marcados)
77. Ritmo de producao: novos criativos toda semana/quinzena
78. Criativo alinhado a consciencia do publico (frio = dor/curiosidade; quente = oferta)

## S5 — Copy (15)
79. Hook na primeira linha (para o scroll antes do "ver mais")
80. Primeira linha NAO comeca com nome do produto/empresa
81. Copy fala do CLIENTE (voce) mais que da empresa (nos)
82. 1 ideia por linha, quebras generosas (parede de texto = morte no mobile)
83. CTA explicito no texto (nao so no botao)
84. Copy diferente por temperatura (frio educa, quente oferta)
85. Sem palavras que trigam revisao/bloqueio ("renda garantida", "cura", "elimine dividas")
86. Sem promessa irrealista (compliance + confianca)
87. Numeros especificos usados quando ha prova real
88. Headline (titulo abaixo do criativo) preenchida e complementar (nao repete o texto)
89. Descricao preenchida onde aparece
90. Copy testada em versao curta vs longa
91. Emoji com moderacao e proposito (nao carnaval)
92. Portugues correto (erro de ortografia = credibilidade zero)
93. Congruencia copy -> LP (mesma promessa, mesmos termos)

## S6 — Oferta & Landing Page (18)
94. Oferta clara em 5 segundos (o que, pra quem, por quanto/proximo passo)
95. LP carrega < 3s no 4G (PageSpeed mobile > 60)
96. LP mobile-first (80%+ do trafego Meta e mobile)
97. Headline da LP = promessa do anuncio (message match)
98. 1 CTA principal por LP (nao menu com 12 saidas)
99. Formulario pede o MINIMO (cada campo a mais = -queda de conversao)
100. Prova social na LP (depoimento, numero, logo)
101. Objecoes principais respondidas (FAQ/garantia)
102. Botao de CTA acima da dobra
103. WhatsApp: mensagem pre-preenchida configurada (nao "oi" perdido)
104. Pixel de conversao dispara na acao real (nao no clique do botao)
105. Pagina de obrigado existe (e dispara o evento de conversao)
106. Teste de compra/lead feito de ponta a ponta este mes
107. Velocidade de resposta ao lead < 5 min (lead esfria em minutos)
108. Fluxo pos-lead definido (quem chama, script, follow-up)
109. Oferta competitiva vs concorrentes espionados (/spy)
110. Preco ancorado/justificado na pagina (se venda direta)
111. Urgencia/escassez REAL quando usada (falsa = denuncia + bloqueio)

## S7 — Orcamento & Lances (15)
112. Verba compativel com o CPA-alvo (minimo ~10x CPA por conjunto/semana)
113. CBO vs ABO: escolha consciente por fase (teste=ABO, escala=CBO comum)
114. Orcamento nao esta fragmentado em 15 conjuntos de R$10
115. Fase de aprendizado respeitada (sem editar a cada 12h)
116. ~50 conversoes/semana por conjunto como norte de saida do aprendizado
117. Estrategia de lance definida (menor custo vs limite de custo — de proposito)
118. Limite de custo (se usado) baseado em CPA real, nao chute
119. Escala vertical gradual (ate ~20-30% a cada 2-3 dias, nao dobrar da noite pro dia)
120. Escala horizontal em paralelo (duplicar vencedor pra publico novo)
121. Verba de teste separada da verba de escala (ex: 20/80)
122. Sem conjunto "zumbi" gastando sem conversao ha 7+ dias
123. Distribuicao de verba acompanha o funil (maioria em aquisicao, nao 80% em retargeting)
124. Agendamento de anuncio avaliado (se negocio so atende em horario X)
125. Gasto diario monitorado vs teto mensal (sem susto na fatura)
126. ROAS/CPA alvo documentado e conhecido por quem opera

## S8 — Metricas & Analise (20)
127. CPA/CPL conhecido de cabeca pelo gestor
128. ROAS calculado com custo REAL (produto+trafego+ferramentas, nao so verba)
129. CTR (link) acompanhado — benchmark proprio, alerta se < 1% em feed
130. CPM acompanhado por publico (CPM subindo = leilao/publico saturando)
131. Frequencia acompanhada em toda campanha ativa
132. Taxa de conversao da LP conhecida (visitas -> leads)
133. Custo por etapa do funil mapeado (clique -> lead -> venda)
134. Relatorio semanal existe (nem que seja planilha simples)
135. Colunas do gerenciador customizadas pro negocio (nao default)
136. Breakdown por idade/genero/posicionamento analisado no ultimo mes
137. Breakdown por regiao analisado (cortar regiao que so gasta)
138. Horario/dia de melhor conversao conhecido
139. Comparativo semana vs semana (tendencia, nao foto)
140. Metrica primaria de decisao definida (CPA? ROAS? nao "curtidas")
141. Metricas de vaidade ignoradas nas decisoes (alcance/like nao paga boleto)
142. Janela de comparacao justa (nao comparar 3 dias vs 30 dias)
143. Sazonalidade considerada (Black Friday, datas do nicho)
144. Anotacoes de mudancas mantidas (o que mudou e quando — pra ligar causa e efeito)
145. LTV considerado no CPA-alvo (cliente que recompra banca CPA maior)
146. Dashboards ou export automatico (menos tempo montando, mais analisando)

## S9 — Testes (12)
147. Sempre ha 1 teste ativo (conta parada = conta morrendo)
148. 1 variavel por teste (criativo OU publico OU oferta — nunca 3 juntos)
149. Hipotese escrita ANTES do teste ("acredito que X porque Y")
150. Criterio de corte definido antes (gasto max sem conversao / CTR minimo)
151. Duracao minima respeitada (3-4 dias; nao matar em 12h)
152. Significancia minima (nao declarar vencedor com 2 conversoes)
153. Teste A/B nativo da Meta usado quando faz sentido
154. Resultados de testes documentados (biblioteca de aprendizados)
155. Vencedor incorporado ao padrao (aprendizado vira processo)
156. Perdedor analisado (POR QUE perdeu — hook? publico? oferta?)
157. Roadmap de testes existe (proximos 3 testes ja definidos)
158. Teste de oferta/preco feito nos ultimos 90 dias (maior alavanca, mais ignorada)

## S10 — Escala (10)
159. Criterio objetivo de escala definido (ex: 3 dias abaixo do CPA-alvo)
160. Escala vertical sem resetar aprendizado (aumento gradual)
161. Duplicacao de vencedor pra CBO de escala
162. Novos publicos na fila pra escala horizontal
163. Advantage+ Shopping/Leads testado como campanha de escala
164. Producao de criativo acompanha a escala (verba 2x = fadiga 2x mais rapida)
165. LP aguenta o volume (servidor, atendimento, estoque)
166. Time/processo de atendimento dimensionado pro volume novo
167. Margem recalculada na escala (CPA sobe ao escalar — ainda e lucrativo?)
168. Plano de contingencia se performance cair 30% (o que pausa primeiro)

## S11 — Compliance & Politicas (10)
169. Nenhum anuncio reprovado recorrente (padrao de reprovacao = risco de conta)
170. Politicas da categoria conhecidas (saude, financas, emprego tem regra propria)
171. Sem claims proibidos (antes/depois em saude, garantia de renda, etc.)
172. Pagina do Facebook/IG com feedback score saudavel (> 2)
173. Qualidade da conta monitorada (Account Quality checado mensalmente)
174. Identidade de anunciante configurada quando exigida
175. LGPD: consentimento de dados na LP (checkbox/politica de privacidade)
176. Politica de privacidade linkada na LP
177. Backup de acesso (2+ admins, contato de recuperacao atualizado)
178. Plano B pra bloqueio (BM secundario aquecido, perfil limpo — prevencao licita)

## S12 — Operacao & Rotina (8)
179. Rotina diaria de checagem definida (15 min: gasto, CPA, reprovacao)
180. Rotina semanal de otimizacao (1h: cortes, escalas, novos testes)
181. Rotina mensal de estrategia (revisao de funil, oferta, metas)
182. Checklist de subida de campanha (evita subir com UTM errada/publico errado)
183. Processo de aprovacao de criativo (quem valida antes de subir)
184. Documentacao da conta (senhas, acessos, historico — não so na cabeca de 1 pessoa)
185. Comunicacao com cliente/chefe padronizada (relatorio, frequencia, formato)
186. Auditoria completa (este checklist) agendada trimestralmente
