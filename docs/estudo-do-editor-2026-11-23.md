# Estudo: como o Samuel trabalha no Editor de Impressão

Feito em 23/11/2026, numa conversa do Buscador e Baixador, a pedido do Samuel: "faça o estudo do projeto do editor e como eu estou fazendo as coisas lá [...] só não pode apagar nada nem alterar nada [...] coloque um agente para estudar isso". Um agente só de leitura estudou o Editor (`D:\programas\EditorImpressao`) e as configurações do Claude no PC. Nada foi criado, mudado ou apagado lá.

Para que serve: base para montar um modelo de trabalho para todos os projetos do Samuel. Pedido dele: "faça alguma especie de prompt ou listagem ou claude md que eu possa replicar o modo como eu programo no editor de impressão em todos os meus projetos de programação." **O modelo ainda não foi feito.**

## Resumo em uma página

1. **As regras ficam no CLAUDE.md**, que abre com "Leia primeiro, nesta ordem" (Livro de decisões → Estado atual → Plano). Cada regra tem data, a frase do Samuel e o defeito que a originou.
2. **Livro de decisões:** toda decisão com as palavras exatas dele, o que quer dizer na prática, onde toca, situação (feita / pela metade / não feita), dono e um teste que prova.
3. **Plano:** fases, Lista de bugs, Lista de espera (ideias para depois) e Registro de mudanças. Só ele muda e só ele marca "aprovado". O **Estado atual** é uma caixa curta no topo.
4. **Histórico (handoff)** em "partes", uma por checkpoint, a mais nova em cima, sempre com as mesmas seções.
5. **Checkpoint** com receita fixa de 9 passos; no fim, um agente novo confere se o histórico bate com o que aconteceu.
6. **Abertura de conversa** pelo `/projeto`: recibo do que foi lido, lista numerada por etapas, "(agente pode fazer)".
7. **Memória do projeto** por assunto: índice, ficha por item, linha do tempo, lições, "jeito do Samuel".
8. **Agentes sob uma gerente:** a conversa com ele divide o trabalho e não programa; implementador, verificador, pesquisador, layout; agente não abre agente; quem confere nunca é quem construiu; folha "onde parei" salva a cada passo.
9. **Testes:** o da máquina o Claude decide; o de olho, o Samuel decide. Só "pronto para conferir", nunca "aprovado". Todo conserto ganha teste que falha no código antigo.
10. **Relatórios em 3 formatos** (.md, .html, .pdf), porque ele não abre .md.
11. **Central de decisões:** página onde ele responde; a gerente responde na própria página; resposta antiga nunca se apaga.
12. **Como falar com ele:** 10 regras tiradas de 106 "não entendi" (começar pelo que é e onde fica, sem palavra de dentro, print que prova, curto).
13. **Anti-gambiarra:** uma coisa, uma regra, um lugar só no código; nada dado como feito sem conferir.
14. **Apagar arquivo:** fora do projeto, nada sem perguntar (origem: um agente apagou `D:\d` inteira).

**O que pesou demais (o modelo novo deve evitar):** documentos gigantes (Livro 617 KB, Plano 395 KB, histórico 784 KB); cópias que se desencontram; a mesma regra escrita em cinco lugares; regras empilhadas por data que se contradizem; os agentes do Editor aparecem em todos os projetos (a pasta de agentes do Claude é um atalho para a do Editor); processo pesado.

**Aviso de segurança:** o arquivo `C:\Users\fotog\.claude\settings.json` tem uma senha de acesso (Epidemic Sound) escrita às claras. Nunca copiar esse arquivo para modelo nem para o GitHub.

---

## Estudo completo (texto do agente)

**Dois avisos antes de tudo:**
1. **A cópia que vale nem sempre é a da pasta principal.** O Livro de decisões no ramo `fase-1` (`D:\programas\EditorImpressao\docs\plano\DECISOES.md`) para na D-480 (26/10). A versão atual (até D-829, 617 KB) está no ramo `obra-2026-10-26` e na cópia do Samuel `D:\programas\EditorImpressao-arquivos\plano-24-09-2026\DECISOES.md`. O mesmo vale para `tests/test_decisoes*.py` (64 arquivos), o pacote `regras_dos_agentes/` e `memoria/catalogo-de-erros.md`: só no ramo `obra-2026-10-26`. O workflow do GitHub está só no ramo `claude/list-server-files-gkos8v`.
2. **A pasta de memória do Claude do Editor (`C:\Users\fotog\.claude\projects\d--programas-EditorImpressao\memory\`) estava vazia no dia do estudo.** As memórias de verdade estão em três outras pastas (ver A.12).

### A. Mapa dos mecanismos

**A.1 CLAUDE.md do projeto — genérico na estrutura, específico no conteúdo.** `D:\programas\EditorImpressao\CLAUDE.md` (71 KB, 859 linhas). Abre com "Leia primeiro, nesta ordem": 0 Livro de decisões → 1 Estado atual → 2 Plano ("Ele manda") → 3 o próprio CLAUDE.md ("o que ele disser em contrário ao plano, vale o plano"). Seções: §1 O que é e para quem · §2 Como trabalhar comigo (inclui relatórios em 3 formatos) · §3 Regras técnicas que não se negociam ("cada uma é cicatriz") · §4 Testes (4.1 a 4.10) · §5 Protocolo de mudança de imagem · §6 Fronteira de autonomia · §7 Onde ficam as coisas · §8 Ciclo de uma mudança · §9 O que já se sabe que está errado · §10 Como o projeto trabalha agora (gerente + agentes) · §11 Livro de decisões (13 regras). Padrão de cada regra: título com data e citação literal; depois "O que aconteceu", "Na prática", "Por que existe".

**A.2 Livro de decisões — genérico.** `docs/plano/DECISOES.md` (+ cópia do Samuel). Tabela de 9 colunas: `Nº | Data | Palavras do Samuel | O que quer dizer na prática | Toca em | Prova (comportamento) | Situação | Dono | Fonte`. Situação: construída / pela metade / não construída / a conferir / substituída por D-xxx. No fim: "Sem dono", "Consertos esperando o olho do Samuel", "Contradições", "Perguntas sem resposta". Regras (§11.1–11.7): decisão nova entra na hora; nenhuma sem dono; todo pedido a agente leva as decisões tocadas; cada decisão tem prova em `tests/test_decisoes.py`; quem confere nunca é quem construiu; na dúvida, parar e perguntar; "só o que ele mandou"; contradição → vale a mais recente. Origem (26/10): "Isso tinha sido uma coisa falada expliccitamente [...] isso foi uma grande alucinação".

**A.3 Plano, Estado atual, Registro de mudanças, Lista de bugs, Lista de espera — genérico.** `docs/plano/PLANO-DEFINITIVO.md` (395 KB): §1 regras do plano (uma fase por vez; ideia nova → Lista de espera; "Só o Samuel muda este plano"; `[x]` aprovado / `[~]` melhorar / `[-]` descartado; regra 7: "Toda decisão tomada em qualquer conversa vira documento no projeto. As conversas não enxergam umas às outras"); §4 Fases; §5 Lista de bugs `Data | Bug | Onde | Print`; §6 Lista de espera `Data | Ideia | Quem pediu | Fase sugerida`; §7 Registro de mudanças `Data | O que mudou | Por quê | Aprovado por`. `docs/plano/ESTADO-ATUAL.md`: caixa "Onde o projeto está em <data> (vale sobre tudo abaixo)", 5–10 linhas; caixas antigas embaixo marcadas "já superado". Bug que impede a tarefa: conserta na hora; que não impede: Lista de bugs.

**A.4 Handoff / histórico — genérico.** `historico/Editor de Impressao - resumo para o Claude.md` (784 KB). PARTES negativas da mais nova para a mais antiga, cada uma "(leia isto primeiro)"; PARTE 0–5 = fundo (quem está envolvido, pedidos palavra por palavra); apêndices = especificação. Seções de uma PARTE recente: 0 Para recomeçar · 1 Trabalhos pelo git · 2 Falas do Samuel e destino de cada uma · 3 Prova · 4 Decisões · 5 Perguntas em aberto · 6 Próxima prova · 7 O que mudou no PC · 8 Erros da gerente · 9 Pendências da gerente · 10 Central e testes · 11 Descobertas · 12 Próximo passo. Só se atualiza quando o Samuel pede.

**A.5 /checkpoint — genérico (comando global).** `C:\Users\fotog\.claude\commands\checkpoint.md`. (1) achar o handoff e todos os lugares de memória; hora do último commit "Checkpoint"; (2) juntar fontes: falas via `falas_da_conversa.py --todas --desde <UTC>` com o destino de cada fala; estado pelo git ("se o texto e o git discordarem, vale o git"); ler a Central; (3) separar o que ele disse do que a gerente sugeriu; (4) atualizar o handoff com seções fixas; (5) atualizar memória, Livro, Plano, Estado atual, Central; (6) **agente separado de memória limpa confere o handoff contra falas e git**; (7) testes; (8) git status, commit "Checkpoint", push; (9) resumir e perguntar se falta algo antes de dizer que pode limpar. Origem (07/11): checkpoint "de memória, logo depois de a conversa ser resumida" que esqueceu 7 respostas; "Temos que incrementar então o comando checkpoint para ele não errar".

**A.6 /projeto — genérico.** `C:\Users\fotog\.claude\commands\projeto.md` + registro `D:\programas\projetos-registro.json` (a descrição do comando aponta para `~/.claude/...`, incoerência). Ler registro; perguntar projeto; ler CLAUDE.md inteiro e o "Leia primeiro" (até ~60 KB inteiro; maior, por partes); agentes e `memoria/INDICE.md`; PARTE nova do handoff e Central; `falas_da_conversa.py` desde o último checkpoint ("o git manda sobre o texto"); recibo de leitura; lista numerada por etapas com "(agente pode fazer)"; "teste - N" = explique o item N; marcar não é começar.

**A.7 Memória do projeto (`memoria/`) — genérico na forma.** `INDICE.md` ("Vai trabalhar em… → Leia"); ficha por item (`itens/2.2.md`: Situação · O que vale hoje · Mudou em · Tentado e descartado · Ramos e commits · Testes · De onde veio); `LINHA-DO-TEMPO.md`; `licoes.md` (erro → regra); `geral/jeito-do-samuel.md`, `regras-de-trabalho.md`, `perguntas-abertas.md`; `ramos.md`, `bugs.md`, `mapa-do-codigo.md`, `pedidos.md`; `conferir_memoria.py`. "O plano manda… a memória organiza e aponta, nunca contradiz." Recados de outras janelas em `memoria/recados/`.

**A.8 Agentes — papéis específicos, regras comuns genéricas.** `.claude\agents\implementador.md`, `verificador.md`, `pesquisador.md`, `layout.md`. **`C:\Users\fotog\.claude\agents` é um atalho para a pasta de agentes do Editor**: esses 4 aparecem em todos os projetos do PC. Comum aos 4: sem a ferramenta de abrir agente; "Leia antes de qualquer coisa"; "O que você faz / nunca faz"; "Como entregar"; o mesmo bloco de apagar arquivos colado nos 4; blocos datados no fim ("vale sobre o que estiver diferente acima"). Gerente x agentes: a conversa com o Samuel é a gerente, não escreve código; agentes entregam à gerente; agente não abre agente (no máximo 2). ONDE-PAREI por agente, com commit e push a cada passo; desde a D-792 é também formulário da entrega (F1–F23). Uma cópia (worktree) e um ramo por frente; só a gerente junta (~200 pastas em `.claude\worktrees\`). No ramo obra: pacote `regras_dos_agentes/` (regras por etiqueta, "porteiro", formulário, gancho antes do commit). Papéis só em regra: "quem tenta quebrar" (D-775) e "escritor novo" (D-815). Catálogo dos erros em famílias (D-803).

**A.9 Testes — princípios genéricos, ferramentas específicas.** Máquina x olho (§4.1–4.2); regra de ouro: só "PRONTO PARA CONFERIR", nunca "APROVADO" (origem: "57+ commits… zero itens aprovados por mim", "10 de 10 corretas" com seis erradas). Teste de reversão (§4.7). Provas de decisão em `tests/test_decisoes*.py` ("aparência não conta"). Nunca mudar teste antigo para passar (§11.8). GitHub "Testes no Windows" (suíte em 5 máquinas, botões, prints, porteiro, velocidade). Skill `conferir-testes-visuais`: abrir todas as imagens, nada de veredito por porcentagem.

**A.10 Relatórios em 3 formatos — genérico.** `relatorio.py`, `gravar(texto, destino)` → `.md`, `.html`, `.pdf`. "O Samuel não abre `.md` — o Acrobat recusa."

**A.11 Central de decisões — ideia genérica, montagem específica.** Página do claude.ai com banco (abas Decidir agora, Conferência, Respostas, Quadro dos trabalhos, Etapas, Agentes, Defeitos, Velocidade, Ordens e ideias). Circulação: agente escreve a pergunta no ONDE-PAREI (não grava na Central) → gerente confere a lista do §11.13 e publica, avisa no celular e abre no navegador → ele responde (comentário vale como resposta) → gerente responde na página (`gerente`, `gerenteEm`, `lida`); `reabrir` guarda a antiga em `anteriores` → "Ainda não entendi" conta como respondido enquanto a gerente explica → ao abrir cada conversa, ler `ordens`, `testes`, `ideias`, `config`. Fonte local `docs/plano/central/fonte.json` + `para_a_central.py`. Modelo de print: faixas azul ANTES / laranja jeito antigo / verde jeito novo, as mesmas páginas, alvo circulado em vermelho. Origem (21/10): "tem que ser como uma central de decições, para tornar as coisas mais rapidas e mais faceis".

**A.12 Como falar com o Samuel — genérico (§2 e §11.13).** §2: não recomeçar do zero; uma mudança por vez; planejar antes de codar; português sem jargão, "o número vem depois da frase"; claro e direto, no máximo uma pergunta, de preferência sim/não com a sugestão feita; honesto; não inventar. §11.13 (de 106 "não entendi" e 176 comentários): (1) comece pelo que é e onde fica; (2) nenhuma palavra de dentro; (3) print que prova; (4) caso real, print conferido; (5) caminho e se é defeito ou escolha; (6) "O que você escolhe" e o que muda em cada opção; (7) curto, responde o que ele perguntou; (8) se ele continua no controle, onde e quando aparece; (9) de onde veio e como outros programas fazem; (10) situação de agora, sem repetir pergunta respondida. Depois de "não entendi": mudar o jeito; duas vezes → perguntar qual parte. Memórias do Claude ficam em três pastas, conforme a pasta em que o Claude abre: `C--Users-fotog\memory\` (23 fichas), `d--programas\memory\` (10), `C--WINDOWS-system32\memory\` (14).

**A.13 Anti-gambiarra (§11.12) — genérica.** Uma coisa, uma regra, um lugar só no código. Antes de mexer: causa, função que decide, todos os caminhos que chegam nela, se cada um usa essa função. Entrega: lista "caminho → função" + teste que cobra o mesmo resultado em todos. Ampliada em 18/11 a todo código: uma peça só para falar com o mundo de fora; nada dado como feito sem conferir; lista das falhas antes de escrever; teste com peça de mentira não prova; gerente não aceita "pronto" sem prova; ler a documentação da peça de fora antes de usar. Origem: "Isso me faz parecer que você está fazendo gambiarra no codigo" · "não faça mais nada escodindo ou de mentira".

**A.14 Apagar arquivo — genérica.** Fora do projeto, nada sem perguntar (o agente relata à gerente); dentro, só o que o agente criou naquela tarefa; listar antes; em atalho de pasta, remover só o atalho. Origem: 29/09, um agente apagou `D:\d`.

**A.15 Ganchos (hooks) — genérico e simples.** `C:\Users\fotog\.claude\settings.json`: só avisos "Sua vez" / "Claude precisa de voce" (`notificar.ps1`) e a linha de status. O Editor não tem `settings.json` próprio; o gancho de regra é o `ganchos/pre-commit` do ramo obra. **Esse settings.json tem uma senha de acesso em texto aberto (servidor do Epidemic Sound): não copiar para modelo nenhum.**

### B. Como as peças se ligam

**Ciclo de uma tarefa:** (1) ele pede no chat ou na Central; a gerente procura no Livro; decisão nova entra no Livro e no Registro na hora → (2) organizar não é executar: mostrar a lista e esperar o "sim" → (3) pedido ao agente: ler o arquivo dele, o CLAUDE.md e o índice da memória; decisões tocadas com as palavras dele; "não abra outros agentes"; ramo e cópia próprios → (4) no ONDE-PAREI, antes de mexer: decisões a cumprir, o que já está escolhido e testado, como fica para quem usa, causa e caminhos, o que pode falhar → (5) uma mudança, commit e push a cada passo, teste de reversão, GitHub; pergunta vai à Central na hora → (6) um agente novo tenta quebrar → (7) verificador que não construiu confere com o Livro, abre todas as imagens, relatório em 3 formatos, "PRONTO PARA CONFERIR" → (8) prova à vista ou Central; **ele** marca → (9) suíte no PC e juntar; commit com o defeito por extenso.

**Ciclo de uma conversa:** abrir com `/projeto` (recibo + lista numerada) → trabalhar uma coisa por vez, testando antes da próxima → `/checkpoint` quando ele pede, com agente que confere, commit e push, e ele confirma antes de limpar.

### C. Universal x só do Editor

**Universal:** CLAUDE.md com "Leia primeiro" e ordem de quem manda; regras com data, frase e porquê · Livro de decisões · Plano com Lista de bugs, Lista de espera e Registro; só ele muda; `[x]/[~]/[-]` · Estado atual curto no topo · handoff em partes com seções fixas · `/checkpoint`, `/projeto`, `falas_da_conversa.py`, recibo, lista numerada · memória do projeto · gerente x agentes; agente não abre agente; ONDE-PAREI; quem confere nunca é quem construiu · máquina x olho; "pronto para conferir"; teste de reversão; prova por decisão; não mudar teste antigo · relatório em 3 formatos · §2 e §11.13 (como falar), §11.12 (anti-gambiarra), apagar arquivo, aviso "Sua vez" · "sempre se deve se ver se é a coisa mais simples, ou melhor de se fazer" (D-819).

**Só do Editor:** PySide6, QThread, uma página por vez na memória, nada de IA que desenha pixel, Python 3.14, GTX 1650 · filtros, gabarito de páginas, caminho dividir → endireitar → cortar → filtro, protocolo de imagem, régua `avaliar.py` · Kaique, ScanTailor, atualizador, testes à distância · fronteira de autonomia com nomes dos filtros; Fases 0–7 · workflow do GitHub com velocidade e prints · conteúdo da Central; os 4 papéis de agente com `core/` e `ui/`.

### D. Pontos de atrito (para o modelo novo evitar)

1. Documentos gigantes (Livro 617 KB, Plano 395 KB, handoff 784 KB, um ONDE-PAREI de 163 KB); linhas de tabela de 3 a 6,6 mil caracteres.
2. Cópias que divergem (Livro no `fase-1` em D-480 x cópia do Samuel e ramo obra em D-829), contra a regra "as duas nunca ficam diferentes".
3. A mesma regra em vários lugares (CLAUDE.md, os 4 agentes, memória, memórias do Claude, Livro) — o que a própria regra anti-gambiarra condena.
4. Regras empilhadas por data ("vale sobre o que estiver diferente acima"): o texto de cima fica velho; o Livro já registra contradições ("uma fase por vez" x D-014; "layout só com plano" x D-436).
5. Contradições de ritmo: "ir até o fim" x "organizar não é executar" x "planejar devagar"; "uma coisa e testar" x "obra até o final sem pausas"; limites de agentes diferentes em lugares diferentes.
6. Testes "escondido" x "à vista" mudaram várias vezes.
7. Memória do Claude espalhada em três pastas.
8. Agentes do Editor globais por causa do atalho `C:\Users\fotog\.claude\agents`.
9. Recibo de leitura que não cabe (arquivos grandes demais para "inteiro") — dedução do agente.
10. Lixo acumulado: ~200 cópias de trabalho, cópias temporárias, um ONDE-PAREI velho na raiz.
11. Peso do processo (4 voltas para 4 consertos, formulário F1–F23, porteiro, quem tenta quebrar). Falas: "não quero passar a mesma coisa que passamos nos últimos 6 dias" (21/11); "porque a regra não funcionou?" · "mas isso não estpa nas regras?" (22/11).
12. Pequenas inconsistências: descrição do `/projeto` com o registro no lugar errado; `montar_provas_exemplo.py` fora da pasta citada; links fixos da Central e do GitHub repetidos em vários arquivos.

**Sobre o Buscador e Baixador:** o CLAUDE.md dele tem 22 KB e já traz protocolo de decisões (2–3 opções + recomendação + esperar), plan mode no começo de fase, trecho sobre o `/checkpoint` ("só sugira") e commit/push. O HANDOFF.md tem 99 KB, checkpoints por data no topo. Não há `.claude\` nem Livro de decisões.

### E. O que o agente não leu, ou leu só em parte

DECISOES, PLANO e handoff: só a lista de seções, o começo e amostras. memoria/: INDICE, recados e uma ficha inteiros; o resto só títulos. Agentes: implementador e verificador inteiros; pesquisador e layout até ~80 linhas. Ramo obra: só o topo de `regras_dos_agentes/`, títulos do catálogo de erros, começo de `test_decisoes.py`. Workflow do GitHub: 80 linhas. ESTADO-ATUAL: 30 linhas. **A página da Central não foi lida** (fica no claude.ai). Conversas: nenhuma inteira; falas de 6 conversas (26/10 a 22/11) e busca por palavras-chave; setembro não. Não existem: `C:\Users\fotog\.claude\CLAUDE.md` global, skills globais `projeto`/`checkpoint` (são comandos em `commands\`), `.github\` na pasta principal.

---

## Anexo: anotações da conversa de 23/11/2026 (Buscador e Baixador)

Registro do que o Samuel disse nesta conversa, para não se perder. Não é plano.

- Gallica, lista completa (934.581): "fica anotado para gerar essa lista depois".
- Tela do app: "eu não gostei do layout, tem que ser descutido ainda, e nem gostei que ele abre em html, isso tem que ser descutido."
- Gallica "Outros": "Isso vai ser descutido ainda". Planilha final da Gallica: "Agora não."
- Registro das decisões tomadas em nome dele no motor de tarefas (`.superpowers/sdd/`): "Não apaga".
- Testes no PC (login QR do Telegram no app, acertar relógio, mapeamento real): "esse é o passo mais importante".
- Regra dos sites (escolheu a opção **A**): site que permite robôs continua liberado; site que proíbe só entra com autorização escrita do dono. O disfarce contra conferência anti-robô continua proibido. Código ainda não mudado.
- Pediu o modelo para todos os projetos (frase no topo deste arquivo).

Em aberto, esperando ele: o relatório de pesquisa e os PDFs do livro das Profecias (sugestão: levar o relatório e o `Profecias_Volume1_PROTOTIPO.pdf` ao projeto do livro; os outros 3 já são cópias idênticas lá); peça genérica para sites (portas padrão OAI-PMH/SRU/IIIF + leitor genérico); opções de IA no Catalogar (A sem IA · B IA pequena de texto · C IA que lê imagem · D Claude por lote; sugestão A + D, testar B em 50 livros); Biblioteca Digital (quais pastas e o que já avançou); juntar o ramo de trabalho na versão principal.
